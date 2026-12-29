# Glassify — Liquid Glass Music Player (Windows y Android)

**Glassify** es una alternativa moderna, ligera y gratuita a Spotify impulsada por **YouTube Music / YouTube Premium**, disenada con estetica **Liquid Glass** (con boton rapido para activar o desactivar el modo cristal al instante), **salas colaborativas Escuchar Juntos**, **sincronizacion en espejo sin bucles entre movil y PC (Wi-Fi Directo y Nube)**, **reproduccion continua ininterrumpida** y **Escudo Glassify** de seguridad y privacidad.

Creada originalmente por **lissandroemanuelgonzales** (2026 — Todos los derechos reservados).

---

## Descargas oficiales (v2.8.4)

Puedes descargar los archivos directamente desde este repositorio o desde **[Releases](https://github.com/convidad/Glassify-Music/releases/latest)**:

| Archivo | Plataforma | Tamano | Descripcion |
|---|---|---|---|
| **[`glassify.exe`](./glassify.exe)** | **Windows 10 / 11 (64-bit)** | ~11.98 MB (`12564920` bytes) | Aplicacion nativa en Rust (`v2.8.4`, Symphonia + WASAPI). Incluye **sincronizacion Espejo en vivo con reloj de Lamport anti-bucles**, **salas Escuchar Juntos blindadas contra microcortes**, **motor de audio acelerado con prioridad directa a Google CDN** y renderizado CPU `tiny-skia` optimizado, reproduccion continua ininterrumpida, iconos vectoriales `resvg` centrados en HiDPI y firma Authenticode valida hasta 2051. |
| **[`Glassify.apk`](./Glassify.apk)** | **Android 8.0+ (API 26+)** | ~249.4 KB (`255406` bytes) | Aplicacion movil firmada (v2/v3 valida hasta 2054, `versionCode 284`, `versionName 2.8.4`). Incluye **reloj de Lamport anti-bucles para Espejo en vivo**, **salas Escuchar Juntos serializadas con sincronizacion de pausa y posicion**, **resolucion directa de audio Google CDN sin proxies lentos**, reutilizacion de bloque progresivo `96 KB` para inicio rapido, `WakeLock`/`WifiLock` persistentes y radio infinita nativa con pantalla apagada. |

---

## Novedades de Glassify v2.8.4

- **Sincronizacion Espejo en vivo estable y sin bucles (Windows y Android):**
  - **Reloj logico de Lamport y desempate determinista:** Se elimina el ping-pong entre canciones y las vueltas atras causadas por paquetes UDP desordenados o respuestas antiguas de la nube.
  - **Cero ecos en Android:** `pause`, `resume` y `seek` aplicados desde Espejo usan rutas internas (`resumeInternal(false)`, `seekToInternal(..., false)`) que nunca rebotan la orden hacia el PC.
  - **Sin reinicios durante el buffering:** Android fija la pista remota y adopta el reloj antes de iniciar la descarga para evitar reinicios repetidos mientras carga.
  - **Sin colisiones en Crossfade ni saltos constantes:** El dispositivo seguidor en Espejo no secuestra la secuencia al cambiar de pista, y la correccion de desfase solo actua si supera 6 segundos con enfriamiento de 8 segundos.
- **Salas colaborativas Escuchar Juntos reparadas (Windows y Android):**
  - **Proteccion contra borrado por cortes de red:** Ni Windows ni Android sobreescriben la cola compartida de la sala si una lectura temporal a la nube falla o tarda demasiado; ademas, unirse a un codigo inexistente muestra aviso claro en lugar de crear una sala vacia fantasma.
  - **Operaciones serializadas y sin carreras:** Cliente HTTP con pool persistente en Windows, bloqueo `roomMutationLock` en Android y bandera `room_op_inflight` en ambos para evitar solapamientos cada 3 segundos.
  - **Sincronizacion real de tiempo y pausa:** Al entrar o cambiar de pista en una sala, Windows programa `pending_seek_secs` para saltar al segundo exacto tras cargar el audio, y tanto PC como Android sincronizan pausa/reproduccion y desfases mayores a 6 segundos.
- **Reproductor mas rapido (Windows y Android):**
  - **Prioridad directa a Google CDN:** La carrera primaria de resolucion de audio usa exclusivamente clientes directos de InnerTube (`VISIONOS`, `IOS`, `ANDROID`), evitando que servidores proxy lentos de Piped o Invidious ganen la carrera y ralenticen la carga.
  - **Inicio progresivo mas ligero:** Primer bloque reducido de `128 KB` a `96 KB` con timeouts ajustados; en Android se reutiliza el flujo progresivo ya descargado si hace fallback de `PcmDeck` a `MediaPlayer`.
  - **Menor carga de CPU y red en Windows:** Frecuencia de repintado `tiny-skia` optimizada (`33 ms` en Reproductor, `66 ms` en listas) y precarga completa de la siguiente pista diferida a `4.5 s` (pre-calentando solo la URL ligera a `1.5 s`) para dar 100% de ancho de banda a la cancion actual.
- **Reproduccion continua blindada (incluido desde v2.8.2):**
  - Recarga automatica de radio durante Crossfade/Sweet Fades, `WakeLock`/`WifiLock` y radio nativa en Java con pantalla apagada, recuperacion ante URLs caducadas y reparacion de `MediaSession.Callback.onPlay()` con `pcmMixer`.

---

## Verificacion de integridad (SHA-256 — v2.8.4)

- **`glassify.exe`:** `2AAD81B34AA15A29D8C85CC491BBA07528C80A444A9D5710CFD3F0849EB15CF3`
- **`Glassify.apk`:** `E65B32562EAF1F510B7F171625DEBD8A0B8B70E2ECD1C0B9773D49BE64F5246B`
- **`Glassify-Windows-2051.cer`:** `F1DEEFD7E8843C2B8AE6C8FA4F7C10BE3192DF9C14DB3E24FCD6B5DD1C99CDA0`

---

## Autoria

- **Autor original:** `lissandroemanuelgonzales`
- **Derechos:** Todos los derechos reservados 2026 `lissandroemanuelgonzales`
