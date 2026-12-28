# Glassify — Liquid Glass Music Player (Windows y Android)

**Glassify** es una alternativa moderna, ligera y gratuita a Spotify impulsada por **YouTube Music / YouTube Premium**, disenada con estetica **Liquid Glass** (con boton rapido para activar o desactivar el modo cristal al instante), **salas colaborativas Escuchar Juntos**, **sincronizacion en tiempo real entre movil y PC (Wi-Fi Directo y Nube)**, **reconocimiento oficial como reproductor multimedia del sistema** y **Escudo Glassify** de seguridad y privacidad.

Creada originalmente por **lissandroemanuelgonzales** (2026 — Todos los derechos reservados).

---

## Descargas oficiales (v2.8.0)

Puedes descargar los archivos directamente desde este repositorio o desde **[Releases](https://github.com/convidad/Glassify-Music/releases/latest)**:

| Archivo | Plataforma | Tamano | Descripcion |
|---|---|---|---|
| **[`glassify.exe`](./glassify.exe)** | **Windows 10 / 11 (64-bit)** | ~12.34 MB (`12943800` bytes) | Aplicacion nativa en Rust (`v2.8.0`, Symphonia + WASAPI). Incluye iconos vectoriales SVG personalizados en toda la interfaz, animaciones de transicion a 60 FPS, ecualizador animado en fila activa, apartado dedicado **Escuchar Juntos** donde todos los participantes pueden buscar, anadir, reproducir y quitar canciones de la cola compartida, y correccion completa de **Glassify Connect** (`Escuchar aqui`, `Enviar al movil`, Wi-Fi LAN con `trust_mac`, tolerancia de reloj de 120 s y deduplicacion por ID de comando). Firma Authenticode valida hasta 2051. |
| **[`Glassify.apk`](./Glassify.apk)** | **Android 8.0+ (API 26+)** | ~241.4 KB (`247214` bytes) | Aplicacion movil firmada (v2/v3 valida hasta 2054, `versionCode 280`, `versionName 2.8.0`). Incluye iconos vectoriales nativos (`VectorDrawable` en notificaciones y widget) y SVG en toda la interfaz WebView, animaciones GPU de orbes y reproductor de resorte, ecualizador animado en pistas activas, seccion dedicada **Escuchar Juntos** con busqueda integrada y cola compartida editable por todos los participantes, y correccion completa de **Glassify Connect** (`Escuchar aqui` con posicion real en `MediaPlayer`, `GlassifyAudioMixer` y HTML5, `MulticastLock` Wi-Fi y controles en vivo para ambos motores). |

---

## Novedades de Glassify v2.8.0

- **Iconos vectoriales y animaciones fluidas (Windows y Android):**
  - En **Windows** (`src/icons.rs`, `src/canvas_fx.rs`, `src/theme.rs`, `src/main.rs`) se reemplazan los glifos de `Segoe MDL2 Assets` por iconos vectoriales SVG propios cacheados en memoria, anadiendo transiciones suaves por pestana (`tab_anim_t`) y barras de ecualizador vivas en las filas en reproduccion.
  - En **Android** (`res/drawable/`, `widget_glassify.xml`, `MusicService.java`, `assets/index.html`) se incorporan `VectorDrawable` nativos para controles multimedia, animacion de resorte al abrir/cerrar el reproductor, orbes ambientales animados por GPU y reemplazo de insignias de texto por iconos vectoriales en Biblioteca, menus contextuales y cola.
- **Apartado dedicado Escuchar Juntos colaborativo (`Listen Together 2.0`):**
  - Nueva vista dedicada accesible desde la barra superior, Inicio, Biblioteca, Configuraciones y menu contextual (`Anadir a la sala`).
  - Tanto el anfitrion como los invitados pueden buscar canciones dentro de la sala, anadir pistas, seleccionar cualquiera para reproducirla en vivo o quitar canciones de la cola compartida con fusion segura por tombstones (`removed_uids`) y lista de participantes en linea.
- **Correccion completa de Escuchar aqui y Glassify Connect (Wi-Fi Directo y Nube):**
  - **Posicion exacta en streaming (`Escuchar aqui` / toma de control):** Windows (`src/audio.rs`, `deferred_seek_secs`) y Android (`MusicService.java` + `MainActivity.prepareTakeoverFromPc`) aplican el salto al segundo exacto aunque la pista en streaming aun este descargando o tenga duracion inicial cero, manteniendo la continuacion de radio inteligente.
  - **Emparejamiento Wi-Fi Directo y comandos remotos:** `WifiManager.MulticastLock` en Android evita que el sistema descarte paquetes UDP LAN; los dispositivos aprobados con `Confiar` se verifican con `trust_mac` incluso si el PIN inicial no coincide; el banner global de solicitud Wi-Fi aparece en cualquier pestana; y `Play/Pause/Ant/Sig/Sync/PlayTrack` controlan tanto `GlassifyAudioMixer` como `MediaPlayer`.

---

## Verificacion de integridad (SHA-256 — v2.8.0)

- **`glassify.exe`:** `0B0436DAB473FCF2524A846C18F9CD80BDEC0848617031D04ADC8F257EC1CF03`
- **`Glassify.apk`:** `C99A4F08B4E4238678B3FF071C1E7A8329C6974C80DEA9628646AC3048047AB7`
- **`Glassify-Windows-2051.cer`:** `F1DEEFD7E8843C2B8AE6C8FA4F7C10BE3192DF9C14DB3E24FCD6B5DD1C99CDA0`

---

## Autoria

- **Autor original:** `lissandroemanuelgonzales`
- **Derechos:** Todos los derechos reservados 2026 `lissandroemanuelgonzales`
