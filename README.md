# Glassify — Liquid Glass Music Player (Windows y Android)

**Glassify** es una alternativa moderna, ligera y gratuita a Spotify impulsada por **YouTube Music / YouTube Premium**, diseñada con estética **Liquid Glass** (con botón rápido para activar o desactivar el modo cristal al instante), **conectividad nativa en vivo con VirtualDJ en Windows**, **sección exclusiva de Música Descargada sin conexión**, **salas colaborativas Escuchar Juntos**, **sincronización en espejo sin bucles entre móvil y PC (Wi-Fi Directo y Nube)** y **Escudo Glassify** de seguridad y privacidad.

Creada originalmente por **lissandroemanuelgonzales** (2026–2027 — Todos los derechos reservados).

---

## Descargas oficiales (v2.9.1)

Puedes descargar los archivos directamente desde este repositorio o desde **[Releases](https://github.com/convidad/Glassify-Music/releases/latest)**:

| Archivo | Plataforma | Tamaño | Descripción |
|---|---|---|---|
| **[`glassify.exe`](./glassify.exe)** | **Windows 10 / 11 (64-bit)** | ~12.17 MB (`12762552` bytes) | Aplicación nativa en Rust (`v2.9.1`, Symphonia + WASAPI). Incluye **conectividad nativa con VirtualDJ** (`Mis Listas .vdjfolder` + control remoto de cabina `Deck 1`, `Deck 2` y `Automix` vía `VDJScript` HTTP), **reproductor exclusivo de Música Descargada**, arranque optimizado y firma Authenticode válida hasta 2051. |
| **[`Glassify.apk`](./Glassify.apk)** | **Android 8.0+ (API 26+)** | ~253.4 KB (`259502` bytes) | Aplicación móvil verificada en **Android Developer Console** (`package: com.lissandroemanuelgonzales.glassifymusic`, `versionCode 291`, `versionName 2.9.1`), firmada con APK Signature Scheme v2/v3. Incluye **Música Descargada sin conexión** compatible con Android 10–15 `Scoped Storage`, renderizado Liquid Glass optimizado y mezclador PCM continuo. |
| **[`Glassify-Windows-2051.cer`](./Glassify-Windows-2051.cer)** | **Certificado Authenticode** | `1426` bytes | Certificado público RSA-4096 de firma de código para Windows (válido hasta 2051 con sello de tiempo DigiCert). |

---

## Novedades de Glassify v2.9.1

- **Paquete oficial verificado en Android Developer Console (`com.lissandroemanuelgonzales.glassifymusic`):**
  - Migración completa del paquete Android y sus acciones (`MusicService`, `Widget`, `MediaSession`) al identificador verificado en Android Developer Console, firmado con la clave oficial `SHA-256: EB:9D:63:53:DA:5E:2E:91:64:94:D4:2D:25:9C:6C:CA:C0:3C:1B:E5:37:1B:BD:82:74:F0:D8:4E:4F:3D:07:B5`.
- **Conectividad nativa con VirtualDJ en Windows (`src/virtualdj.rs`):**
  - **Puente automático en `Mis Listas` (`.vdjfolder` XML + `.m3u8`):** Exporta y sincroniza automáticamente tus descargas, cola activa, favoritos y playlists dentro de `%LOCALAPPDATA%\VirtualDJ\MyLists\` sin necesidad de reiniciar VirtualDJ.
  - **Envío directo a `Deck 1`, `Deck 2` o `Automix`:** Carga cualquier canción (local o desde YouTube Music) directamente en los platos de VirtualDJ desde *Ahora Suena* o desde el menú de cualquier pista.
  - **Cabina remota en vivo (`Network Control` HTTP):** Controles en *Configuraciones* para abrir VirtualDJ, cargar pistas, `Play/Pause`, `Sync BPM`, `Crossfade DJ` y `Automix`, con contraseña Bearer cifrada en bóveda Windows DPAPI.
- **Reproductor de Música Descargada sin conexión (Windows y Android):**
  - Nueva vista y filtro **Descargas** en *Tu Biblioteca* que lista exclusivamente tus archivos de audio descargados sin mezclar radio online ni archivos no musicales.
- **Arranque y fluidez optimizados:**
  - Escaneo asíncrono en segundo plano en Windows y Android, textura Liquid Glass optimizada y gradientes radiales sin sobrecarga de blur en GPU.

---

## Verificación de integridad (SHA-256 — v2.9.1)

- **`glassify.exe`:** `4CD9970D559613CF44A3BD493E4483BC01CCF7E610380BE91D643C32C19C092C`
- **`Glassify.apk`:** `D20A8504837DB902CD0BB79C6024C760633FA34429AA8DA9B6BEBD43BA4553F8`
- **`Glassify-Windows-2051.cer`:** `F1DEEFD7E8843C2B8AE6C8FA4F7C10BE3192DF9C14DB3E24FCD6B5DD1C99CDA0`

---

## Autoría

- **Autor original:** `lissandroemanuelgonzales`
- **Derechos:** Todos los derechos reservados 2026–2027 `lissandroemanuelgonzales`
