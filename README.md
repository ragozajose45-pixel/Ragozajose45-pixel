private lateinit var webView: WebView
private var fileUploadCallback: ValueCallback<Array<Uri>>? = null

// Selector nativo de archivos para cargar MP3 / WAV desde el teléfono en Deck A o B
private val fileChooserLauncher = registerForActivityResult(
    ActivityResultContracts.StartActivityForResult()
) { result ->
    val uris = WebChromeClient.FileChooserParams.parseResult(result.resultCode, result.data)
    fileUploadCallback?.onReceiveValue(uris)
    fileUploadCallback = null
}

@SuppressLint("SetJavaScriptEnabled")
override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)

    // Barra de estado oscura a juego con el tema de Master Mixer
    window.statusBarColor = Color.parseColor("#0D110F")
    window.navigationBarColor = Color.parseColor("#0D110F")

    webView = WebView(this)
    webView.setBackgroundColor(Color.parseColor("#0D110F"))
    setContentView(webView)

    webView.settings.apply {
        javaScriptEnabled = true
        domStorageEnabled = true
        databaseEnabled = true
        allowFileAccess = true
        allowContentAccess = true
        mediaPlaybackRequiresUserGesture = false // Permite que los pads y decks suenen sin bloqueo
        mixedContentMode = WebSettings.MIXED_CONTENT_ALWAYS_ALLOW
        useWideViewPort = true
        loadWithOverviewMode = true
    }

    webView.webViewClient = object : WebViewClient() {
        override fun shouldOverrideUrlLoading(view: WebView?, request: WebResourceRequest?): Boolean {
            val url = request?.url?.toString() ?: return false
            // Abre enlaces externos (YouTube / Spotify app) fuera del WebView si el usuario pulsa "Buscar en YouTube/Spotify"
            if (url.startsWith("https://www.youtube.com") || url.startsWith("https://open.spotify.com")) {
                try {
                    startActivity(Intent(Intent.ACTION_VIEW, Uri.parse(url)))
                    return true
                } catch (_: Exception) { }
            }
            return false
        }
    }

    webView.webChromeClient = object : WebChromeClient() {
        override fun onShowFileChooser(
            webView: WebView?,
            filePathCallback: ValueCallback<Array<Uri>>?,
            fileChooserParams: FileChooserParams?
        ): Boolean {
            fileUploadCallback?.onReceiveValue(null)
            fileUploadCallback = filePathCallback

            val intent = Intent(Intent.ACTION_GET_CONTENT).apply {
                addCategory(Intent.CATEGORY_OPENABLE)
                type = "audio/*"
            }
            fileChooserLauncher.launch(Intent.createChooser(intent, "Selecciona un archivo de audio"))
            return true
        }
    }

    // Manejo del botón Atrás de Android dentro de la app
    onBackPressedDispatcher.addCallback(this, object : OnBackPressedCallback(true) {
        override fun handleOnBackPressed() {
            if (webView.canGoBack()) {
                webView.goBack()
            } else {
                finish()
            }
        }
    })

    // <-- PEGA AQUÍ TU ENLACE COMPLETO DE MUSE (o "file:///android_asset/index.html")
    webView.loadUrl("https://muse.ai/s/master-mixer-xtxi6")
}

override fun onDestroy() {
    webView.destroy()
    super.onDestroy()
}private lateinit var webView: WebView
private var fileUploadCallback: ValueCallback<Array<Uri>>? = null

// Selector nativo de archivos para cargar MP3 / WAV desde el teléfono en Deck A o B
private val fileChooserLauncher = registerForActivityResult(
    ActivityResultContracts.StartActivityForResult()
) { result ->
    val uris = WebChromeClient.FileChooserParams.parseResult(result.resultCode, result.data)
    fileUploadCallback?.onReceiveValue(uris)
    fileUploadCallback = null
}

@SuppressLint("SetJavaScriptEnabled")
override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)

    // Barra de estado oscura a juego con el tema de Master Mixer
    window.statusBarColor = Color.parseColor("#0D110F")
    window.navigationBarColor = Color.parseColor("#0D110F")

    webView = WebView(this)
    webView.setBackgroundColor(Color.parseColor("#0D110F"))
    setContentView(webView)

    webView.settings.apply {
        javaScriptEnabled = true
        domStorageEnabled = true
        databaseEnabled = true
        allowFileAccess = true
        allowContentAccess = true
        mediaPlaybackRequiresUserGesture = false // Permite que los pads y decks suenen sin bloqueo
        mixedContentMode = WebSettings.MIXED_CONTENT_ALWAYS_ALLOW
        useWideViewPort = true
        loadWithOverviewMode = true
    }

    webView.webViewClient = object : WebViewClient() {
        override fun shouldOverrideUrlLoading(view: WebView?, request: WebResourceRequest?): Boolean {
            val url = request?.url?.toString() ?: return false
            // Abre enlaces externos (YouTube / Spotify app) fuera del WebView si el usuario pulsa "Buscar en YouTube/Spotify"
            if (url.startsWith("https://www.youtube.com") || url.startsWith("https://open.spotify.com")) {
                try {
                    startActivity(Intent(Intent.ACTION_VIEW, Uri.parse(url)))
                    return true
                } catch (_: Exception) { }
            }
            return false
        }
    }

    webView.webChromeClient = object : WebChromeClient() {
        override fun onShowFileChooser(
            webView: WebView?,
            filePathCallback: ValueCallback<Array<Uri>>?,
            fileChooserParams: FileChooserParams?
        ): Boolean {
            fileUploadCallback?.onReceiveValue(null)
            fileUploadCallback = filePathCallback

            val intent = Intent(Intent.ACTION_GET_CONTENT).apply {
                addCategory(Intent.CATEGORY_OPENABLE)
                type = "audio/*"
            }
            fileChooserLauncher.launch(Intent.createChooser(intent, "Selecciona un archivo de audio"))
            return true
        }
    }

    // Manejo del botón Atrás de Android dentro de la app
    onBackPressedDispatcher.addCallback(this, object : OnBackPressedCallback(true) {
        override fun handleOnBackPressed() {
            if (webView.canGoBack()) {
                webView.goBack()
            } else {
                finish()
            }
        }
    })

    // <-- PEGA AQUÍ TU ENLACE COMPLETO DE MUSE (o "file:///android_asset/index.html")
    webView.loadUrl("https://muse.ai/s/master-mixer-xtxi6")
}

override fun onDestroy() {
    webView.destroy()
    super.onDestroy()
}# Hola, soy Miguel Angel Raygoza Vidales

Constructor independiente y fundador de **Raygoo Studio / Rays Studio**, en Querétaro, México.

Construyo mis propias herramientas y productos — software de audio, visores en 3D y páginas web — sin depender de una sola plataforma. Todo lo hago desde Android.

## Sobre mí

- Desarrollo y publico mis proyectos bajo el nombre de **Raygoo Studio**
- Mi meta con Rays Studio es vivir de mis propios productos digitales
- Trabajo directo, con las manos en el proyecto: yo pruebo, yo ajusto, yo publico
- Me interesa lo verificable: datos con fuente, cifras revisadas y herramientas que sí funcionan en el teléfono

## Proyectos destacados

### Audio y música

- **LA MARCA M DSP Workstation — Rays Studio (edición web)** — mi estación de trabajo de DSP para producción sierreña y digital, a la venta en Gumroad

- **Master Mixer** — mezclador gratuito con pads en vivo, tornamesas y decks que cargan canciones desde enlace o desde tus propios archivos

- **Corrido Studio** — estudio para crear letras de corridos y otros géneros con IA, guardarlas en tu biblioteca y abrirlas en el Studio

- **Estudio Completo Rays Studio** — arreglo, canales, buses y cadena maestra en una sola vista de trabajo

- **Notation ↔ DAW Studio Trainer** — partitura y piano roll sincronizados para entrenar lectura y producción, con presets y transposición

- **Tienda Rays Studio** — mi tienda con los productos de Rays Studio, en vivo en raygoos.com

### Visores, mapas y herramientas

- **Visor El Cerrito 3D** — visor de arqueoastronomía de El Cerrito, Querétaro, con el eje verificado del sitio y referencias solares y de horizonte

- **ARMAPVISOR SATELLITE** — visor satelital tipo HUD de Querétaro con puntos de interés y cambio de sensor: óptico, NVG, FLIR y radar

- **RAYGOZA Search** — mi propio buscador, pensado para no depender del buscador de siempre

- **Traductor en Vivo** — traducción en vivo con IA, con español de México como idioma por defecto

- **Tijuana** — página interactiva de Tijuana con fotos, historia y la asistente de voz «Doña Mary», para preguntar y escuchar las respuestas

- **mssp-bajio** — proyecto de servicios de seguridad en la nube para el corredor Querétaro / Bajío

## Audio y DSP: cómo trabajo

- Sesiones a 48 kHz / 24 bits
- Bus sierreño: requinto y acordeón, cada uno con su corte y su EQ
- Bus digital: sintetizador y caja de ritmos con sub, con procesamiento de transitorios
- Cadena maestra: EQ de fase lineal, saturación, realce estéreo M/S y limitador true peak a −0.3 dBFS, con meta de −8 LUFS

## Sitios y dominios

- raygoos.com — sitio principal y tienda de Rays Studio
- raygo.site
- raygo.lat
- raygoza.app — en vivo con Cloudflare
- raygoza.store

## Herramientas que uso

- HTML, CSS y JavaScript para mis páginas y visores
- Python desde Android, con Termux y Pydroid 3
- Cloudflare y Netlify para publicar mis sitios
- Gumroad para vender mis productos digitales

## Contacto

A través de mis sitios: raygoos.com y raygoza.app.

---

© 2026 Miguel Angel Raygoza Vidales - Raygoo Studio. All rights reserved.
