# Glassify — Liquid Glass Music Player (Windows y Android)

**Glassify** es una alternativa moderna, ligera y gratuita a Spotify impulsada por **YouTube Music / YouTube Premium**, disenada con estetica **Liquid Glass** (con boton rapido para activar o desactivar el modo cristal al instante), **sincronizacion en tiempo real entre movil y PC (Wi-Fi y Nube)**, **reconocimiento oficial como reproductor multimedia del sistema**, **audio limpio sin ruidos ambientales** y **Escudo Glassify** de seguridad y privacidad.

Creada originalmente por **lissandroemanuelgonzales** (2026 — Todos los derechos reservados).

---

## Descargas oficiales (v2.7.1)

Puedes descargar los archivos directamente desde este repositorio o desde **[Releases](https://github.com/convidad/Glassify-Music/releases/latest)**:

| Archivo | Plataforma | Tamano | Descripcion |
|---|---|---|---|
| **[`glassify.exe`](./glassify.exe)** | **Windows 10 / 11 (64-bit)** | ~11.23 MB | Aplicacion nativa en Rust (`v2.7.1`, Symphonia + WASAPI). Incluye motor de audio re-optimizado sin asignaciones repetidas de buffer por paquete ni copias en cache RAM (`ArcMediaSource`), arranque streaming de 128 KB con bloques de 512 KB, crossfade S-curve suavizado por muestra sin cortes, eliminacion completa del Modo DJ y de los ruidos de fondo ambientales, vista dedicada de **Letra en Pantalla Completa**, botones del reproductor reorganizados, EQ parametrico de 7 bandas + AutoEQ, Modo Sing karaoke, Efectos Creativos DSP, Playlists Inteligentes, boveda **Windows DPAPI**, **Wi-Fi Directo HMAC + PIN**, perfiles de musicos y Discord Rich Presence. Firma Authenticode valida hasta 2051. |
| **[`Glassify.apk`](./Glassify.apk)** | **Android 8.0+ (API 26+)** | ~229 KB | Aplicacion movil firmada (v2/v3 valida hasta 2054, `versionCode 271`, `versionName 2.7.1`). Incluye **gestos de sistema y gestos internos para volver atras** (`OnBackInvokedDispatcher.PRIORITY_OVERLAY`, intercepcion previa en `dispatchKeyEvent(KEYCODE_BACK)` + `onBackPressed`, historial en paginas de Artista y Playlists, y deslizamiento lateral derecho dentro de la pantalla para regresar sin cerrar la app), deslizamiento inferior en modales y reproductor para minimizar o volver desde Letra/Video en pantalla completa a modo Audio, selector superior **Audio / Letra / Video**, crossfade S-curve corregido (`GlassifyAudioMixer`), descarga anticipada escalonada de un unico hilo, eliminacion del Modo DJ y de los ruidos de fondo ambientales, EQ de 7 bandas + AutoEQ, Modo Sing, Efectos Creativos, Playlists Inteligentes, Widget de pantalla de inicio y boveda **Android Keystore AES-256-GCM**. |

---

## Novedades de Glassify v2.7.1

- **Gestos nativos e internos para volver atras corregidos (Android):**
  - En **Android 13+** se registra `OnBackInvokedCallback` con prioridad `OnBackInvokedDispatcher.PRIORITY_OVERLAY` (desde `onCreate` y `onResume`), y se intercepta `KEYCODE_BACK` en `dispatchKeyEvent` antes de que `WebView` consuma o cierre la ventana.
  - `handleBackGesture()` consulta siempre el estado real en vivo de la interfaz WebView mediante `window.__handleAndroidBack()`, con proteccion antirrebote de `160 ms`, enviando la app a segundo plano (`moveTaskToBack`) unicamente en la pantalla raiz `Inicio` sin modales ni reproductor abiertos.
  - Se conecta `pushTabToHistory` y `syncBackRootState` al abrir perfiles de artista (`openArtistPage`), abrir o eliminar listas (`openPlaylist`, `deletePlaylist`) y al renderizar cada vista (`setTab` y `render`), evitando perder el historial de navegacion.
  - Se anade gesto tactil interno de deslizamiento hacia la derecha dentro de `#content` (`setupInAppBackGestures`) para volver a la pantalla anterior respetando las barras horizontales de filtros (`.moods`) y los controles deslizantes, mas deslizamiento inferior/lateral para cerrar los modales de menu de pista y cola (`ctxModalSheet`, `sheetQueueContent`) y salir de Letra/Video en pantalla completa hacia la vista Audio.
- **Alineacion de version Windows y Android (`v2.7.1`):**
  - Windows recompilado y verificado en `v2.7.1` (`20/20` pruebas de cargo en verde) conservando todas las mejoras de audio y diseno introducidas en `v2.7.0` (crossfade S-curve por muestra sin saltos, pre-carga escalonada, eliminacion de Modo DJ y ruidos ambientales, botones reorganizados y Letra en Pantalla Completa).

---

## Mejoras incluidas desde v2.7.0

- **Crossfade y Sweet Fades corregidos:**
  - En **Windows** (`audio.rs`) se aplica una curva S-curve equal-power interpolada muestra a muestra dentro de `SymphoniaSource::next()`, evitando saltos de volumen por bloques, con promocion automatica de la siguiente pista si la actual termina antes de finalizar el fundido.
  - En **Android** (`GlassifyAudioMixer.java` y `MusicService.java`) se corrige la promocion anticipada al finalizar la pista actual durante un crossfade, el manejo de `seek`, `pause` y foco de audio (`AudioFocus`) en el mezclador PCM, y se elimina el arranque tenue involuntario del inicio en modo `MediaPlayer`.
- **Re-optimizacion de velocidad y fluidez en reproduccion:**
  - Pre-carga escalonada que prioriza el ancho de banda para el arranque de la cancion actual y pre-descarga unicamente la pista siguiente tras `1.5 s` sin competir en hilos paralelos.
  - Bloques de streaming HTTP ampliados (`128 KB` iniciales + `512 KB` por tramo), lectura de cache RAM sin clonar arreglos completos (`ArcMediaSource`), reutilizacion de `SampleBuffer` en Rust y tiempos de espera ajustados en `MediaCodec` (`1500 us`) en Android.
- **Limpieza del reproductor: sin Modo DJ y sin ruidos de fondo:**
  - Se retiran todas las tarjetas, controles y motores del Modo DJ y del generador de ruidos de fondo ambientales, dejando la interfaz limpia y liberando hilos y recursos de audio.
- **Rediseno de botones y Letra en Pantalla Completa:**
  - Cabecera en Android con selector `Audio | Letra | Video`, fila simetrica de controles, cuadricula de acciones + cajon `Mas` y vista **Letra en Pantalla Completa** en ambas plataformas.

---

## Verificacion de integridad (SHA-256 — v2.7.1)

- **`glassify.exe`:** `CFAD349372492820DD81614D0FB5E8A8717E93443FB39033FEF01A1F67151B81`
- **`Glassify.apk`:** `817A709302533FB935FB16E577B73DF9648C198906814B6D14671BC9AE3A878B`
- **`Glassify-Windows-2051.cer`:** `F1DEEFD7E8843C2B8AE6C8FA4F7C10BE3192DF9C14DB3E24FCD6B5DD1C99CDA0`

---

## Autoria

- **Autor original:** `lissandroemanuelgonzales`
- **Derechos:** Todos los derechos reservados 2026 `lissandroemanuelgonzales`
