# Glassify — Liquid Glass Music Player (Windows y Android)

**Glassify** es una alternativa moderna, ligera y gratuita a Spotify impulsada por **YouTube Music / YouTube Premium**, disenada con estetica **Liquid Glass** (con boton rapido para activar o desactivar el modo cristal al instante), **salas colaborativas Escuchar Juntos**, **sincronizacion en tiempo real entre movil y PC (Wi-Fi Directo y Nube)**, **reproduccion continua ininterrumpida** y **Escudo Glassify** de seguridad y privacidad.

Creada originalmente por **lissandroemanuelgonzales** (2026 — Todos los derechos reservados).

---

## Descargas oficiales (v2.8.2)

Puedes descargar los archivos directamente desde este repositorio o desde **[Releases](https://github.com/convidad/Glassify-Music/releases/latest)**:

| Archivo | Plataforma | Tamano | Descripcion |
|---|---|---|---|
| **[`glassify.exe`](./glassify.exe)** | **Windows 10 / 11 (64-bit)** | ~11.99 MB (`12571576` bytes) | Aplicacion nativa en Rust (`v2.8.2`, Symphonia + WASAPI). Incluye **reproduccion continua blindada** con recarga proactiva de radio durante Crossfade y Sweet Fades, aceptacion de lotes de radio aunque cambie la pista activa, invalidacion automatica de URLs caducadas con reintento fresco y reintentos con backoff ante microcortes de red, iconos vectoriales `resvg` supermuestreados `2x` centrados en HiDPI, y **Escuchar Juntos** (`GLRM1:` Base64). Firma Authenticode valida hasta 2051. |
| **[`Glassify.apk`](./Glassify.apk)** | **Android 8.0+ (API 26+)** | ~245.4 KB (`251310` bytes) | Aplicacion movil firmada (v2/v3 valida hasta 2054, `versionCode 282`, `versionName 2.8.2`). Incluye `PARTIAL_WAKE_LOCK` y `WifiLock` persistentes en `GlassifyAudioMixer`, **recarga nativa de radio infinita en segundo plano con pantalla apagada**, recuperacion nativa ante URLs expiradas sin depender de WebView, recarga de cola en Crossfade, controles Bluetooth/pantalla de bloqueo reparados en `pcmMixer` y **Escuchar Juntos** reparado. |

---

## Novedades de Glassify v2.8.2

- **Reproduccion continua ininterrumpida (Windows y Android):**
  - **Recarga de cola en Crossfade y Sweet Fades:** Al encadenar canciones con Crossfade o Sweet Fades (tanto en Rust `take_transition_finished` como en Android `handleNextTrackPromoted` y `__onNativeTrackSwitched`), la aplicacion pre-carga la siguiente pista y solicita automaticamente 20 canciones similares cuando quedan 4 o menos en la cola, evitando que la lista se agote o vuelva a la pista 0 cuando el bucle esta apagado.
  - **Conservacion de lotes de radio en vuelo:** `SmartRadioReady` y `__onSmartRadioReady` ya no descartan las 20 canciones recibidas si la reproduccion avanza a la siguiente pista mientras llegaba la respuesta de red, e incorporan busqueda de respaldo automatica.
  - **Pantalla apagada en Android (`WakeLock` + `WifiLock` + Radio Java nativa):** `MusicService` mantiene `PARTIAL_WAKE_LOCK` y `WifiLock` de baja latencia mientras `GlassifyAudioMixer` o `MediaPlayer` estan reproduciendo, rellena la cola directamente desde Java (`maybeRefillQueueNatively` / `RDAMVM`) aunque WebView este suspendido por ahorro de bateria, y corrige `ACTION_TOGGLE` en pantalla de bloqueo y auriculares Bluetooth cuando suena `pcmMixer`.
  - **Auto-reparacion de URLs caducadas y microcortes:** Si una URL en cache expira tras sesiones largas, se invalida al instante (`invalidate_stream_url` / `resolveFresh`) y se resuelve una URL nueva antes de saltar de pista; ademas, los bloques de `512 KB` a mitad de cancion reintentan hasta 4 veces con espera progresiva.

---

## Verificacion de integridad (SHA-256 — v2.8.2)

- **`glassify.exe`:** `C2E695EDC96E43B8E5544A60D28524A1ABCF400738E5F38ABB7171A38F57F673`
- **`Glassify.apk`:** `1A9A40BF336F364FD7A593F4F8201EEEF3FC5253A512A76D46D7267E49DBD692`
- **`Glassify-Windows-2051.cer`:** `F1DEEFD7E8843C2B8AE6C8FA4F7C10BE3192DF9C14DB3E24FCD6B5DD1C99CDA0`

---

## Autoria

- **Autor original:** `lissandroemanuelgonzales`
- **Derechos:** Todos los derechos reservados 2026 `lissandroemanuelgonzales`
