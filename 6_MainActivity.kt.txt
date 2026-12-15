package com.example.sciencefeed

import android.content.Context
import android.content.SharedPreferences
import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.BackHandler
import androidx.activity.compose.setContent
import androidx.compose.foundation.BorderStroke
import androidx.compose.foundation.border
import androidx.compose.foundation.clickable
import androidx.compose.foundation.horizontalScroll
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.foundation.lazy.rememberLazyListState
import androidx.compose.foundation.rememberScrollState
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.layout.ContentScale
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.platform.LocalUriHandler
import androidx.compose.ui.text.font.FontFamily
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.text.style.TextOverflow
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
import coil.compose.AsyncImage
import com.google.mediapipe.tasks.genai.llminference.LlmInference
import kotlinx.coroutines.sync.Mutex
import kotlinx.coroutines.sync.withLock
import java.io.File
import java.io.FileOutputStream
import java.io.IOException
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.launch
import kotlinx.coroutines.withContext
import org.json.JSONObject
import java.net.HttpURLConnection
import java.net.URL
import java.net.URLEncoder

val Ink = Color(0xFF1A1A1A)
val Paper = Color(0xFFF6F6F3)
val Rule = Color(0xFFD9D9D3)
val Navy = Color(0xFF1F2A44)
val Muted = Color(0xFF5E5E58)

data class Article(val id: Long, val title: String, val text: String, val image: String?, val topic: String)
data class Cat(val color: Color, val queries: List<String>)
data class Blk(val level: Int, val text: String)

val CATS = linkedMapOf(
    "Философия" to Cat(Color(0xFF5B3F8C), listOf("философия", "этика философия", "стоицизм", "экзистенциализм")),
    "Математика" to Cat(Color(0xFF1B5FA8), listOf("математика", "теория чисел", "математическая логика", "теория вероятностей")),
    "Эмоции" to Cat(Color(0xFF9A6200), listOf("эмоции", "психология эмоции", "когнитивные искажения", "эмоциональный интеллект")),
    "Физика" to Cat(Color(0xFF00695C), listOf("физика", "квантовая механика", "теория относительности", "термодинамика")),
    "Биология" to Cat(Color(0xFF2E6B31), listOf("биология", "эволюция", "генетика", "микробиология")),
    "Медицина" to Cat(Color(0xFFB3261E), listOf("медицина", "физиология человека", "иммунология", "фармакология")),
    "Космос" to Cat(Color(0xFF2F3B8C), listOf("астрономия", "космос", "экзопланеты", "чёрные дыры")),
    "Экономика" to Cat(Color(0xFF5D4037), listOf("экономика", "поведенческая экономика", "финансы")),
    "Мозг" to Cat(Color(0xFF9C1A4F), listOf("нейронаука", "память психология", "сон мозг", "когнитивная психология")),
    "Химия" to Cat(Color(0xFF7B1FA2), listOf("химия", "органическая химия", "химические элементы")),
    "История науки" to Cat(Color(0xFF455A64), listOf("история науки", "великие учёные", "научные открытия")),
    "Языки" to Cat(Color(0xFFB45309), listOf("лингвистика", "языки мира", "этимология"))
)

private fun get(url: String): String {
    val c = URL(url).openConnection() as HttpURLConnection
    c.setRequestProperty("User-Agent", "ScienceFeed/1.0 (Android learning app)")
    c.connectTimeout = 10000
    c.readTimeout = 15000
    return c.inputStream.bufferedReader().use { it.readText() }
}

suspend fun fetchPage(query: String, offset: Int): List<Article> = withContext(Dispatchers.IO) {
    val body = get("https://ru.wikipedia.org/w/api.php?action=query&format=json&generator=search" +
        "&gsrsearch=${URLEncoder.encode(query, "UTF-8")}&gsrlimit=10&gsroffset=$offset" +
        "&prop=extracts%7Cpageimages&exintro=1&explaintext=1&exsentences=4" +
        "&piprop=thumbnail&pithumbsize=700")
    val pages = JSONObject(body).optJSONObject("query")?.optJSONObject("pages")
        ?: return@withContext emptyList()
    pages.keys().asSequence().map { pages.getJSONObject(it) }
        .sortedBy { it.optInt("index") }
        .mapNotNull { p ->
            val t = p.optString("extract").trim()
            if (t.length < 80) null
            else Article(p.getLong("pageid"), p.getString("title"), t,
                p.optJSONObject("thumbnail")?.optString("source"), query)
        }.toList()
}

// Полный текст статьи для чтения внутри приложения
suspend fun fetchFull(id: Long): List<Blk> = withContext(Dispatchers.IO) {
    val body = get("https://ru.wikipedia.org/w/api.php?action=query&format=json" +
        "&prop=extracts&explaintext=1&pageids=$id")
    val raw = JSONObject(body).getJSONObject("query").getJSONObject("pages")
        .getJSONObject(id.toString()).optString("extract")
    val stop = setOf("Примечания", "Литература", "Ссылки", "См. также", "Источники", "Комментарии")
    val head = Regex("^(=+)\\s*(.*?)\\s*=+$")
    val out = mutableListOf<Blk>()
    var skip = false
    for (line in raw.lines()) {
        val l = line.trim()
        if (l.isEmpty()) continue
        val m = head.find(l)
        if (m != null) {
            val t = m.groupValues[2]
            skip = t in stop
            if (!skip) out.add(Blk(m.groupValues[1].length, t))
        } else if (!skip) out.add(Blk(0, l))
    }
    out
}


data class ModelInfo(val title: String, val desc: String, val file: String, val url: String, val mb: Int)

val MODELS = listOf(
    ModelInfo("Лёгкая · Qwen 0.5B", "≈550 МБ. Быстрая, но по-русски слабее и чаще ошибается.",
        "qwen05.task",
        "https://huggingface.co/litert-community/Qwen2.5-0.5B-Instruct/resolve/main/Qwen2.5-0.5B-Instruct_multi-prefill-seq_q8_ekv1280.task", 550),
    ModelInfo("Лучше · Qwen 1.5B", "≈1,6 ГБ, нужно от 4 ГБ памяти. Заметно лучше пересказывает. Рекомендую.",
        "qwen15.task",
        "https://huggingface.co/litert-community/Qwen2.5-1.5B-Instruct/resolve/main/Qwen2.5-1.5B-Instruct_multi-prefill-seq_q8_ekv1280.task", 1550)
)

object Ai {
    private var llm: LlmInference? = null
    private var loaded: String? = null
    private val lock = Mutex()

    suspend fun download(ctx: Context, m: ModelInfo, onProgress: (Float) -> Unit) = withContext(Dispatchers.IO) {
        val dst = File(ctx.filesDir, m.file)
        if (dst.exists()) return@withContext
        if (ctx.filesDir.usableSpace < (m.mb + 200L) * 1024 * 1024) throw IOException("мало места на телефоне")
        val part = File(ctx.filesDir, m.file + ".part")
        val have = if (part.exists()) part.length() else 0L
        val c = URL(m.url).openConnection() as HttpURLConnection
        c.setRequestProperty("User-Agent", "ScienceFeed/1.0")
        if (have > 0) c.setRequestProperty("Range", "bytes=$have-")
        c.connectTimeout = 15000
        c.readTimeout = 30000
        val code = c.responseCode
        if (code != 200 && code != 206) throw IOException("сервер ответил $code")
        val append = code == 206
        var done = if (append) have else 0L
        val total = done + c.contentLengthLong
        c.inputStream.use { input ->
            FileOutputStream(part, append).use { out ->
                val buf = ByteArray(64 * 1024)
                var last = done
                while (true) {
                    val n = input.read(buf)
                    if (n < 0) break
                    out.write(buf, 0, n)
                    done += n
                    if (total > 0 && done - last > 512 * 1024) { onProgress(done.toFloat() / total); last = done }
                }
            }
        }
        if (!part.renameTo(dst)) throw IOException("не удалось сохранить файл")
    }

    suspend fun ask(ctx: Context, m: ModelInfo, prompt: String): String = lock.withLock {
        withContext(Dispatchers.Default) {
            if (loaded != m.file || llm == null) {
                llm?.close(); llm = null
                val opts = LlmInference.LlmInferenceOptions.builder()
                    .setModelPath(File(ctx.filesDir, m.file).absolutePath)
                    .setMaxTokens(1280)
                    .build()
                llm = LlmInference.createFromOptions(ctx.applicationContext, opts)
                loaded = m.file
            }
            llm!!.generateResponse(prompt)
        }
    }

    fun unload() { llm?.close(); llm = null; loaded = null }
}

// Отсев лишнего: списки, страницы значений, слишком короткие заглушки
fun isNoise(a: Article): Boolean {
    val t = a.title.lowercase()
    val x = a.text.lowercase()
    return a.text.length < 150 || t.startsWith("список ") || t.startsWith("категория:") ||
        t.startsWith("хронология") || t.contains("(значения)") || x.contains("может означать")
}

fun loadSaved(p: SharedPreferences): List<Article> =
    (p.getStringSet("saved", emptySet()) ?: emptySet()).mapNotNull {
        runCatching {
            val o = JSONObject(it)
            Article(o.getLong("id"), o.getString("t"), o.getString("x"),
                o.optString("i").ifEmpty { null }, o.optString("c"))
        }.getOrNull()
    }

fun storeSaved(p: SharedPreferences, l: List<Article>) {
    p.edit().putStringSet("saved", l.map {
        JSONObject().put("id", it.id).put("t", it.title).put("x", it.text)
            .put("i", it.image ?: "").put("c", it.topic).toString()
    }.toSet()).apply()
}

class MainActivity : ComponentActivity() {
    override fun onDestroy() { Ai.unload(); super.onDestroy() }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MaterialTheme(colorScheme = lightColorScheme(
                primary = Navy, onPrimary = Color.White,
                background = Paper, surface = Paper,
                onBackground = Ink, onSurface = Ink)) { App() }
        }
    }
}

@Composable
fun Label(cat: String) {
    Text(cat.uppercase(), color = CATS[cat]?.color ?: Navy, fontSize = 11.sp,
        letterSpacing = 1.2.sp, fontWeight = FontWeight.SemiBold)
}


@Composable
fun AiDialog(ready: List<Boolean>, selected: Int, progress: Float?, error: String?,
             onSelect: (Int) -> Unit, onDownload: (Int) -> Unit, onDelete: (Int) -> Unit, onClose: () -> Unit) {
    AlertDialog(
        onDismissRequest = onClose,
        confirmButton = { TextButton(onClick = onClose) { Text("Закрыть") } },
        title = { Text("ИИ на телефоне", fontFamily = FontFamily.Serif, fontWeight = FontWeight.Bold) },
        text = {
            Column(verticalArrangement = Arrangement.spacedBy(12.dp)) {
                Text("Модель работает офлайн и ничего не отправляет в интернет. Скачивается один раз: включите Wi-Fi и держите приложение открытым.",
                    fontSize = 13.sp, color = Muted)
                if (progress != null) {
                    LinearProgressIndicator(progress = { progress }, modifier = Modifier.fillMaxWidth(), color = Navy)
                    Text("Загрузка: ${(progress * 100).toInt()} %", fontSize = 13.sp, color = Muted)
                }
                if (error != null) Text(error, fontSize = 13.sp, color = Color(0xFFB3261E))
                MODELS.forEachIndexed { i, m ->
                    Column {
                        Text(m.title, fontWeight = FontWeight.SemiBold)
                        Text(m.desc, fontSize = 13.sp, color = Muted)
                        Row {
                            if (ready[i]) {
                                if (selected == i) Text("Выбрана", color = Navy, modifier = Modifier.padding(12.dp))
                                else TextButton(onClick = { onSelect(i) }) { Text("Выбрать") }
                                TextButton(onClick = { onDelete(i) }, enabled = progress == null) { Text("Удалить") }
                            } else {
                                TextButton(onClick = { onDownload(i) }, enabled = progress == null) { Text("Скачать") }
                            }
                        }
                    }
                }
            }
        }
    )
}

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun Reader(a: Article, isSaved: Boolean, onSave: () -> Unit, onBack: () -> Unit,
           aiReady: Boolean, ask: suspend (String) -> String, onNeedAi: () -> Unit) {
    val uri = LocalUriHandler.current
    var blocks by remember(a.id) { mutableStateOf<List<Blk>?>(null) }
    var failed by remember(a.id) { mutableStateOf(false) }
    var summary by remember(a.id) { mutableStateOf<String?>(null) }
    var busy by remember(a.id) { mutableStateOf(false) }
    val scope = rememberCoroutineScope()
    fun summarize() {
        if (!aiReady) { onNeedAi(); return }
        val src = (blocks ?: emptyList()).filter { it.level == 0 }.joinToString("\n") { it.text }
            .ifBlank { a.text }.take(1500)
        val prompt = "Ты помощник для обучения. Перескажи текст на русском языке тремя короткими пунктами. " +
            "Используй только факты из текста, ничего не выдумывай.\n\nТекст:\n$src\n\nКраткое изложение:"
        scope.launch {
            busy = true
            summary = try { ask(prompt).trim() } catch (e: Exception) { "Не удалось: ${e.message}" } finally { busy = false }
        }
    }
    LaunchedEffect(a.id) {
        try { blocks = fetchFull(a.id) } catch (e: Exception) { failed = true }
    }
    Scaffold(topBar = {
        TopAppBar(
            title = {},
            navigationIcon = { TextButton(onClick = onBack) { Text("← Назад") } },
            actions = { TextButton(onClick = onSave) { Text(if (isSaved) "Сохранено" else "Сохранить") } },
            colors = TopAppBarDefaults.topAppBarColors(containerColor = Paper)
        )
    }) { pad ->
        LazyColumn(Modifier.padding(pad), contentPadding = PaddingValues(horizontal = 20.dp, vertical = 8.dp)) {
            item {
                if (a.image != null) {
                    AsyncImage(model = a.image, contentDescription = null,
                        modifier = Modifier.fillMaxWidth().height(220.dp).clip(RoundedCornerShape(4.dp)),
                        contentScale = ContentScale.Crop)
                    Spacer(Modifier.height(16.dp))
                }
                Label(a.topic)
                Spacer(Modifier.height(6.dp))
                Text(a.title, fontFamily = FontFamily.Serif, fontWeight = FontWeight.Bold,
                    fontSize = 28.sp, lineHeight = 34.sp, color = Ink)
                Spacer(Modifier.height(14.dp))
                HorizontalDivider(color = Rule)
                Spacer(Modifier.height(10.dp))
                val sm = summary
                if (sm != null || busy) {
                    Column(Modifier.fillMaxWidth().border(1.dp, Rule, RoundedCornerShape(4.dp)).padding(14.dp)) {
                        Text("КРАТКО · ИИ, ВОЗМОЖНЫ НЕТОЧНОСТИ", fontSize = 11.sp, letterSpacing = 1.sp,
                            color = Muted, fontWeight = FontWeight.SemiBold)
                        Spacer(Modifier.height(6.dp))
                        if (busy) Row(verticalAlignment = Alignment.CenterVertically) {
                            CircularProgressIndicator(modifier = Modifier.size(18.dp), strokeWidth = 2.dp, color = Navy)
                            Spacer(Modifier.width(10.dp))
                            Text("Читаю статью…", color = Muted)
                        } else Text(sm ?: "", fontSize = 15.sp, lineHeight = 23.sp, color = Ink)
                    }
                } else TextButton(onClick = { summarize() }) { Text("Кратко с ИИ") }
                Spacer(Modifier.height(10.dp))
            }
            val list = blocks
            if (list == null) {
                item {
                    Box(Modifier.fillMaxWidth().padding(24.dp), contentAlignment = Alignment.Center) {
                        if (failed) Text("Не удалось загрузить статью. Проверьте соединение.", color = Muted)
                        else CircularProgressIndicator(color = Navy)
                    }
                }
            } else {
                items(list) { b ->
                    when (b.level) {
                        0 -> Text(b.text, fontSize = 17.sp, lineHeight = 26.sp, color = Ink,
                            modifier = Modifier.padding(bottom = 12.dp))
                        2 -> Text(b.text, fontFamily = FontFamily.Serif, fontWeight = FontWeight.Bold,
                            fontSize = 21.sp, color = Ink, modifier = Modifier.padding(top = 18.dp, bottom = 8.dp))
                        else -> Text(b.text, fontFamily = FontFamily.Serif, fontWeight = FontWeight.SemiBold,
                            fontSize = 18.sp, color = Ink, modifier = Modifier.padding(top = 12.dp, bottom = 6.dp))
                    }
                }
                item {
                    Spacer(Modifier.height(12.dp))
                    HorizontalDivider(color = Rule)
                    Text("Источник: Википедия", color = Muted, fontSize = 13.sp,
                        modifier = Modifier.padding(vertical = 14.dp).clickable {
                            uri.openUri("https://ru.wikipedia.org/?curid=${a.id}")
                        })
                }
            }
        }
    }
}

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun App() {
    val ctx = LocalContext.current
    val prefs = remember { ctx.getSharedPreferences("sf", Context.MODE_PRIVATE) }
    val scope = rememberCoroutineScope()
    var topic by remember { mutableStateOf("Всё") }
    var onlySaved by remember { mutableStateOf(false) }
    var saved by remember { mutableStateOf(loadSaved(prefs)) }
    var open by remember { mutableStateOf<Article?>(null) }
    val items = remember { mutableStateListOf<Article>() }
    val offsets = remember { mutableMapOf<String, Int>() }
    var loading by remember { mutableStateOf(false) }
    var error by remember { mutableStateOf<String?>(null) }
    val listState = rememberLazyListState()

    var tick by remember { mutableIntStateOf(0) }
    val ready = remember(tick) { MODELS.map { File(ctx.filesDir, it.file).exists() } }
    var selected by remember { mutableIntStateOf(prefs.getInt("ai", 1)) }
    val active = if (ready[selected]) selected else ready.indexOfFirst { it }
    val aiReady = active >= 0
    var showAi by remember { mutableStateOf(false) }
    var progress by remember { mutableStateOf<Float?>(null) }
    var aiError by remember { mutableStateOf<String?>(null) }
    var advice by remember { mutableStateOf<String?>(null) }
    var adviceBusy by remember { mutableStateOf(false) }
    val askFn: suspend (String) -> String = { p -> Ai.ask(ctx, MODELS[active], p) }

    BackHandler(enabled = open != null) { open = null }

    fun download(i: Int) {
        if (progress != null) return
        aiError = null
        progress = 0f
        scope.launch {
            try {
                Ai.download(ctx, MODELS[i]) { progress = it }
                selected = i
                prefs.edit().putInt("ai", i).apply()
            } catch (e: Exception) {
                aiError = "Ошибка загрузки: ${e.message}. Нажмите «Скачать» ещё раз, загрузка продолжится."
            } finally { progress = null; tick++ }
        }
    }

    fun getAdvice() {
        if (!aiReady) { showAi = true; return }
        val titles = (if (saved.isNotEmpty()) saved.map { it.title } else items.map { it.title }).takeLast(8)
        if (titles.isEmpty()) return
        val prompt = "Ты помощник по саморазвитию. Пользователю интересны статьи: ${titles.joinToString("; ")}. " +
            "Предложи 3 темы, которые стоит прочитать дальше, и в одну строку объясни, зачем каждая. " +
            "Отвечай по-русски, коротко, списком."
        advice = ""
        adviceBusy = true
        scope.launch {
            advice = try { askFn(prompt).trim() } catch (e: Exception) { "Не удалось: ${e.message}" } finally { adviceBusy = false }
        }
    }

    fun toggleSave(a: Article) {
        saved = if (saved.any { it.id == a.id }) saved.filter { it.id != a.id } else saved + a
        storeSaved(prefs, saved)
    }

    fun load(reset: Boolean) {
        if (loading && !reset) return
        scope.launch {
            loading = true
            error = null
            try {
                if (reset) { items.clear(); offsets.clear() }
                val cat = if (topic == "Всё") CATS.keys.random() else topic
                val q = CATS[cat]!!.queries.random()
                val off = offsets[q] ?: 0
                val page = fetchPage(q, off)
                offsets[q] = off + 10
                val have = items.map { it.id }.toSet()
                items.addAll(page.filter { it.id !in have && !isNoise(it) }.map { it.copy(topic = cat) })
            } catch (e: Exception) {
                error = "Нет соединения. Нажмите «Обновить»."
            } finally {
                loading = false
            }
        }
    }

    LaunchedEffect(topic) { load(true) }
    LaunchedEffect(listState, onlySaved) {
        snapshotFlow { listState.layoutInfo.visibleItemsInfo.lastOrNull()?.index ?: 0 }
            .collect { last -> if (!onlySaved && items.isNotEmpty() && last >= items.size - 3) load(false) }
    }

    val cur = open
    if (cur != null) {
        Reader(cur, saved.any { it.id == cur.id }, { toggleSave(cur) }, { open = null },
            aiReady, askFn) { showAi = true }
    } else {
        Scaffold(topBar = {
            TopAppBar(
                title = { Text("Наука", fontFamily = FontFamily.Serif, fontWeight = FontWeight.Bold) },
                actions = {
                    TextButton(onClick = { getAdvice() }) { Text("Совет") }
                    TextButton(onClick = { showAi = true }) { Text("ИИ") }
                    TextButton(onClick = { load(true) }) { Text("Обновить") }
                },
                colors = TopAppBarDefaults.topAppBarColors(containerColor = Paper)
            )
        }) { pad ->
            Column(Modifier.padding(pad)) {
                val chipColors = FilterChipDefaults.filterChipColors(
                    selectedContainerColor = Navy, selectedLabelColor = Color.White)
                Row(Modifier.horizontalScroll(rememberScrollState()).padding(horizontal = 12.dp),
                    horizontalArrangement = Arrangement.spacedBy(8.dp)) {
                    FilterChip(selected = onlySaved, onClick = { onlySaved = !onlySaved },
                        shape = RoundedCornerShape(4.dp), colors = chipColors,
                        label = { Text("Избранное", fontSize = 13.sp) })
                    (listOf("Всё") + CATS.keys).forEach { t ->
                        FilterChip(selected = !onlySaved && t == topic,
                            onClick = { onlySaved = false; topic = t },
                            shape = RoundedCornerShape(4.dp), colors = chipColors,
                            label = { Text(t, fontSize = 13.sp) })
                    }
                }
                val shown = if (onlySaved) saved else items.toList()
                LazyColumn(state = listState, contentPadding = PaddingValues(12.dp),
                    verticalArrangement = Arrangement.spacedBy(12.dp)) {
                    items(shown, key = { it.id }) { a ->
                        val isSaved = saved.any { it.id == a.id }
                        Card(onClick = { open = a }, modifier = Modifier.fillMaxWidth(),
                            shape = RoundedCornerShape(4.dp),
                            colors = CardDefaults.cardColors(containerColor = Color.White),
                            border = BorderStroke(1.dp, Rule)) {
                            if (a.image != null) AsyncImage(
                                model = a.image, contentDescription = null,
                                modifier = Modifier.fillMaxWidth().height(160.dp),
                                contentScale = ContentScale.Crop)
                            Column(Modifier.padding(16.dp)) {
                                Label(a.topic)
                                Spacer(Modifier.height(6.dp))
                                Text(a.title, fontFamily = FontFamily.Serif, fontWeight = FontWeight.Bold,
                                    fontSize = 20.sp, color = Ink)
                                Spacer(Modifier.height(6.dp))
                                Text(a.text, fontSize = 14.sp, lineHeight = 21.sp, color = Muted,
                                    maxLines = 4, overflow = TextOverflow.Ellipsis)
                                Row(verticalAlignment = Alignment.CenterVertically) {
                                    TextButton(onClick = { open = a }) { Text("Читать") }
                                    TextButton(onClick = { toggleSave(a) }) {
                                        Text(if (isSaved) "Сохранено" else "Сохранить")
                                    }
                                }
                            }
                        }
                    }
                    item {
                        Box(Modifier.fillMaxWidth().padding(16.dp), contentAlignment = Alignment.Center) {
                            if (loading && !onlySaved) CircularProgressIndicator(color = Navy)
                            else if (error != null && !onlySaved) Text(error!!, color = Muted)
                            else if (onlySaved && saved.isEmpty()) Text("Пока ничего не сохранено", color = Muted)
                        }
                    }
                }
            }
        }
    }

    if (showAi) AiDialog(ready, active.coerceAtLeast(0), progress, aiError,
        onSelect = { selected = it; prefs.edit().putInt("ai", it).apply() },
        onDownload = { download(it) },
        onDelete = { i -> Ai.unload(); File(ctx.filesDir, MODELS[i].file).delete(); tick++ },
        onClose = { showAi = false })
    if (advice != null) AlertDialog(
        onDismissRequest = { if (!adviceBusy) advice = null },
        confirmButton = { TextButton(onClick = { advice = null }, enabled = !adviceBusy) { Text("Закрыть") } },
        title = { Text("Что почитать дальше", fontFamily = FontFamily.Serif, fontWeight = FontWeight.Bold) },
        text = {
            if (adviceBusy) Row(verticalAlignment = Alignment.CenterVertically) {
                CircularProgressIndicator(modifier = Modifier.size(20.dp), strokeWidth = 2.dp, color = Navy)
                Spacer(Modifier.width(12.dp)); Text("Думаю…", color = Muted)
            } else Text(advice ?: "", fontSize = 15.sp, lineHeight = 22.sp)
        })
}
