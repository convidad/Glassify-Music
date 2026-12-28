# Glassify — Liquid Glass Music Player (Windows y Android)

**Glassify** es una alternativa moderna, ligera y gratuita a Spotify impulsada por **YouTube Music / YouTube Premium**, disenada con estetica **Liquid Glass** (con boton rapido para activar o desactivar el modo cristal al instante), **sincronizacion en tiempo real entre movil y PC (Wi-Fi y Nube)**, **reconocimiento oficial como reproductor multimedia del sistema**, **audio limpio sin ruidos ambientales** y **Escudo Glassify** de seguridad y privacidad.

Creada originalmente por **lissandroemanuelgonzales** (2026 — Todos los derechos reservados).

---

## Descargas oficiales (v2.7.0)

Puedes descargar los archivos directamente desde este repositorio o desde **[Releases](https://github.com/convidad/Glassify-Music/releases/latest)**:

| Archivo | Plataforma | Tamano | Descripcion |
|---|---|---|---|
| **[`glassify.exe`](./glassify.exe)** | **Windows 10 / 11 (64-bit)** | ~11.2 MB | Aplicacion nativa en Rust (Symphonia + WASAPI). Incluye motor de audio re-optimizado sin asignaciones repetidas de buffer por paquete ni copias en cache RAM, arranque streaming de 128 KB con bloques de 512 KB, crossfade S-curve suavizado por muestra sin cortes, eliminacion completa del Modo DJ y de los ruidos de fondo ambientales, vista dedicada de **Letra en Pantalla Completa**, botones del reproductor reorganizados, EQ parametrico de 7 bandas + AutoEQ, Modo Sing karaoke, Efectos Creativos DSP, Playlists Inteligentes, boveda **Windows DPAPI**, **Wi-Fi Directo HMAC + PIN**, perfiles de musicos y Discord Rich Presence. Firma Authenticode valida hasta 2051. |
| **[`Glassify.apk`](./Glassify.apk)** | **Android 8.0+ (API 26+)** | ~225 KB | Aplicacion movil firmada (v2/v3 valida hasta 2054, `versionCode 270`). Incluye **gestos nativos de Android para ir atras** (`enableOnBackInvokedCallback` / `OnBackInvokedDispatcher` en Android 13+ y `onBackPressed`) + deslizamiento inferior para minimizar el reproductor, lateral seguro en bordes para cambiar de pista y superior en el mini-reproductor; selector superior segmentado **Audio / Letra / Video** con **Letra en Pantalla Completa** centrada y auto-scroll, botones reorganizados en barra simetrica y cajon de extras, crossfade S-curve corregido y re-optimizado (`GlassifyAudioMixer`), descarga anticipada escalonada de un unico hilo para evitar saturacion de red, eliminacion del Modo DJ y de los ruidos de fondo ambientales, EQ de 7 bandas + AutoEQ, Modo Sing, Efectos Creativos, Playlists Inteligentes, Widget de pantalla de inicio y boveda **Android Keystore AES-256-GCM**. |

---

## Novedades de Glassify v2.7.0

- **Crossfade y Sweet Fades corregidos:**
  - En **Windows** (`audio.rs`) se aplica una curva S-curve equal-power interpolada muestra a muestra dentro de `SymphoniaSource::next()`, evitando saltos de volumen por bloques, con promocion automatica de la siguiente pista si la actual termina antes de finalizar el fundido.
  - En **Android** (`GlassifyAudioMixer.java` y `MusicService.java`) se corrige la promocion anticipada al finalizar la pista actual durante un crossfade, el manejo de `seek`, `pause` y foco de audio (`AudioFocus`) en el mezclador PCM, y se elimina el arranque tenue involuntario del inicio en modo `MediaPlayer`.
- **Re-optimizacion de velocidad y fluidez en reproduccion:**
  - Pre-carga escalonada que prioriza el 100% del ancho de banda para el arranque instantaneo de la cancion actual y pre-descarga unicamente la pista siguiente despues de 1.5 s sin competir en hilos paralelos.
  - Bloques de streaming HTTP ampliados (`128 KB` iniciales + `512 KB` por tramo), lectura de cache RAM sin clonar arreglos completos (`ArcMediaSource`), reutilizacion de `SampleBuffer` en Rust y tiempos de espera ajustados en `MediaCodec` (`1500 us`) en Android.
- **Limpieza del reproductor: sin Modo DJ y sin ruidos de fondo:**
  - Se retiran todas las tarjetas, controles y motores del Modo DJ (`Mesa DJ`, `AutoMix DJ`, `Empate DJ`, `Deck B`, filtro sweep DJ) y del generador de ruidos de fondo ambientales (`Lluvia`, `Vinilo`, `Olas`, `Concentracion`), dejando la interfaz limpia y liberando hilos y recursos de audio.
- **Rediseno de botones y Letra en Pantalla Completa:**
  - **Android:** Cabecera del reproductor con selector `Audio | Letra | Video`, fila principal simetrica de cinco controles de transporte, cuadricula ordenada de cuatro botones de accion + cajon desplegable `Mas` para utilidades, y vista **Letra en Pantalla Completa** con mini-cabecera fija y letras grandes centradas.
  - **Windows:** Controles del panel `Ahora Suena` reorganizados en dos filas equilibradas y nuevo modo **Letra en Pantalla Completa** dedicado al seguimiento karaoke ampliado.
- **Gestos nativos del telefono activados (Android):**
  - Integracion de `OnBackInvokedDispatcher` (`android:enableOnBackInvokedCallback="true"`) y `onBackPressed` conectados con el historial interno de navegacion WebView para cerrar modales, salir de Video/Letra fullscreen, minimizar el reproductor y retroceder entre vistas de Biblioteca, Búsqueda o Artista sin cortar la musica al salir.
  - Gestos tactiles con margen lateral de proteccion de 28 px para respetar el gesto de borde del sistema, deslizamiento hacia abajo para minimizar el reproductor, hacia arriba en el mini-dock para abrirlo y lateral para cambiar de pista.

---

## Verificacion de integridad (SHA-256 — v2.7.0)

- **`glassify.exe`:** `79CCC81C87835BD2B00311E117CA21F4F523D5BAE91F6B2673E7ED67FAB43980`
- **`Glassify.apk`:** `3F8C2C762277D6C5BE567A6416DCF87C60F5078DEB5D78D100DB19F5607A8948`
- **`Glassify-Windows-2051.cer`:** `F1DEEFD7E8843C2B8AE6C8FA4F7C10BE3192DF9C14DB3E24FCD6B5DD1C99CDA0`

---

## Autoria

- **Autor original:** `lissandroemanuelgonzales`
- **Derechos:** Todos los derechos reservados 2026 `lissandroemanuelgonzales`
