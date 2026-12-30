# Glassify — Liquid Glass Music Player (Windows y Android)

**Glassify** es una alternativa moderna, ligera y gratuita a Spotify impulsada por **YouTube Music / YouTube Premium**, disenada con estetica **Liquid Glass** (con boton rapido para activar o desactivar el modo cristal al instante), **salas colaborativas Escuchar Juntos**, **sincronizacion en espejo sin bucles entre movil y PC (Wi-Fi Directo y Nube)**, **reproduccion continua ininterrumpida** y **Escudo Glassify** de seguridad y privacidad.

Creada originalmente por **lissandroemanuelgonzales** (2026 — Todos los derechos reservados).

---

## Descargas oficiales (v2.8.5)

Puedes descargar los archivos directamente desde este repositorio o desde **[Releases](https://github.com/convidad/Glassify-Music/releases/latest)**:

| Archivo | Plataforma | Tamano | Descripcion |
|---|---|---|---|
| **[`glassify.exe`](./glassify.exe)** | **Windows 10 / 11 (64-bit)** | ~11.99 MB (`12576184` bytes) | Aplicacion nativa en Rust (`v2.8.5`, Symphonia + WASAPI). Incluye **recuperacion automatica de stream en el segundo exacto sin saltos falsos**, **renovacion automatica de URL al vuelo ante cortes o caducidad**, **reinicio automatico del dispositivo de audio WASAPI al cambiar auriculares/Bluetooth**, reproduccion continua blindada con poda inteligente de cola, reloj de Lamport anti-bucles y firma Authenticode valida hasta 2051. |
| **[`Glassify.apk`](./Glassify.apk)** | **Android 8.0+ (API 26+)** | ~249.4 KB (`255406` bytes) | Aplicacion movil firmada (v2/v3 valida hasta 2054, `versionCode 285`, `versionName 2.8.5`). Incluye **mezclador PCM blindado sin saltos prematuros**, **recuperacion en el segundo exacto ante cortes de red**, **reconstruccion automatica de `AudioTrack` al cambiar ruta Bluetooth**, sincronizacion 1:1 de cola infinita sin limite de 50/120 pistas, eliminacion de dobles saltos entre WebView y `MusicService`, `WakeLock`/`WifiLock` persistentes y reloj de Lamport anti-bucles. |

---

## Novedades de Glassify v2.8.5

- **Eliminados los saltos automaticos de cancion (Windows y Android):**
  - **Renovacion automatica de URL en medio de la pista:** Si YouTube CDN caduca una URL (`403`/`410`) o falla un bloque progresivo, tanto Windows como Android renuevan la URL al vuelo hasta 2 veces y siguen descargando desde el mismo byte.
  - **Recuperacion en el segundo exacto sin saltar pista:** Si un stream sufre un corte prematuro, Windows (`stream_recovery_secs`) y Android (`onDeckAStalled`) reanudan la **misma cancion en el segundo exacto** en vez de saltarla como si hubiera terminado.
  - **Mezclador PCM Android sin falsos finales:** `GlassifyAudioMixer` distingue el final real (`outputEos`) de una pausa temporal del codec o la red (especialmente con pantalla apagada), evitando saltos falsos a mitad de pista.
  - **Cero dobles saltos en Android:** `MusicService.setTrackMeta` cancela de inmediato `autoAdvanceWatchdog` al cambiar de pista desde WebView y el watchdog de carga reintenta primero con una fuente fresca antes de saltar.
- **Reproductor continuo blindado contra paradas y bloqueos (Windows y Android):**
  - **Cambio de auriculares/Bluetooth sin congelar audio:** Windows recrea automaticamente `OutputStream` si `Sink::try_new` falla, y Android reconstruye `AudioTrack` ante errores de ruta de audio manteniendo el hilo mezclador siempre vivo.
  - **Foco de audio diferido reparado en Android:** Cuando `requestAudioFocus` devuelve `AUDIOFOCUS_REQUEST_DELAYED`, `MusicService` ya no cierra `PcmDeck`; lo deja pausado y listo para reanudar automaticamente al recuperar el foco.
  - **Cola infinita sin topes ni desincronizacion:** Poda inteligente del historial ya reproducido en Windows y Android (corrigiendo el limite de 50 pistas en `syncQueue` y el tope de 120 en radio nativa) y manejo seguro de semillas locales (`local:`).
  - **Watchdog de carga y recuperacion ante errores:** En Windows, `loading_started_at` permanece activo hasta que el audio realmente comienza a sonar y los errores de decodificacion activan recuperacion automatica en modo continuo.
- **Calculo de posicion exacto con velocidad variable (Windows y Android):**
  - Tanto `AudioEngine` en Windows como `PcmDeck` en Android escalan el tiempo transcurrido segun la velocidad de reproduccion (`0.5x` - `2.0x`), evitando crossfades o cierres desfasados.

---

## Verificacion de integridad (SHA-256 — v2.8.5)

- **`glassify.exe`:** `27C8275ACE5BD7CE0F10976C03C6EC946204ACDE8166AA72141765F8E13585C8`
- **`Glassify.apk`:** `DD32BBF3F184EA21AA665114206FCE77F0408906B03DFC95129DB0CA49F24857`
- **`Glassify-Windows-2051.cer`:** `F1DEEFD7E8843C2B8AE6C8FA4F7C10BE3192DF9C14DB3E24FCD6B5DD1C99CDA0`

---

## Autoria

- **Autor original:** `lissandroemanuelgonzales`
- **Derechos:** Todos los derechos reservados 2026 `lissandroemanuelgonzales`
