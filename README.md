# Glassify — Liquid Glass Music Player (Windows y Android)

**Glassify** es una alternativa moderna, ligera y gratuita a Spotify impulsada por **YouTube Music / YouTube Premium**, disenada con estetica **Liquid Glass** (con boton rapido para activar o desactivar el modo cristal al instante), **sincronizacion en tiempo real entre movil y PC (Wi-Fi y Nube)**, **reconocimiento oficial como reproductor multimedia del sistema**, **Discord Rich Presence estilo Spotify** y **Escudo Glassify** de seguridad y privacidad.

Creada originalmente por **lissandroemanuelgonzales** (2026 — Todos los derechos reservados).

---

## Descargas oficiales (v2.5.0)

Puedes descargar los archivos directamente desde este repositorio o desde **[Releases](https://github.com/convidad/Glassify-Music/releases/latest)**:

| Archivo | Plataforma | Tamano | Descripcion |
|---|---|---|---|
| **[`glassify.exe`](./glassify.exe)** | **Windows 10 / 11 (64-bit)** | ~11.0 MB | Aplicacion nativa de escritorio escrita en Rust puro. Arranque rapido, bajo consumo de RAM, motor de audio Symphonia + WASAPI, **boveda cifrada con Windows DPAPI**, **cifrado nube GLS2 (CSPRNG + HMAC-SHA256)**, **Wi-Fi Directo autenticado con HMAC y PIN de 6 digitos**, **Atmosfera Sonora en vivo**, **Momentos Glassify**, **ADN Diario y Pulso de Energia**, reproductor oficial del sistema (Windows SMTC, teclas multimedia, Bluetooth, Abrir con para MP3/M4A/WAV/OGG/AAC y protocolo `glassify://`), AI DJ por voz y texto, perfiles de musicos y Discord Rich Presence. Firma Authenticode valida hasta 2051. |
| **[`Glassify.apk`](./Glassify.apk)** | **Android 8.0+ (API 26+)** | ~200.7 KB | Aplicacion movil firmada (v2/v3 valida hasta 2054) con **boveda Android Keystore AES-256-GCM**, `allowBackup="false"`, bloqueo estricto HTTPS (`network_security_config`), **cifrado nube GLS2 con HMAC-SHA256**, **PIN y aprobacion explicita en Wi-Fi LAN**, **Atmosfera Sonora nativa (`AudioTrack`)**, **Momentos Glassify**, **ADN Diario y Pulso de Energia**, `MediaBrowserService`, `MediaButton`, `APP_MUSIC`, reproductor de video HD y letras karaoke sincronizadas. |

---

## Novedades de Glassify v2.5.0

- **Escudo Glassify — Auditoria y endurecimiento completo de seguridad:**
  - **Almacenamiento cifrado por hardware/SO:** Cifrado local con **Windows DPAPI** en PC y **Android Keystore (AES-256-GCM)** en Android para cookies, tokens, claves API y credenciales, eliminando copias de seguridad en texto plano (`allowBackup="false"` en Android).
  - **Sincronizacion en la nube `GLS2`:** Nonces criptograficos aleatorios (`OsRng` / `SecureRandom`) + autenticacion **HMAC-SHA256** (Encrypt-then-MAC) y exigencia de **PIN secreto personal** para la sincronizacion con correo de Google.
  - **Proteccion Wi-Fi / LAN en tiempo real:** Eliminacion del acceso abierto sobre cuentas iniciadas, firma **HMAC-SHA256** en paquetes UDP y comandos TCP, lectura acotada contra denegacion de servicio, **PIN Wi-Fi de 6 digitos** y banner de aprobacion explicita para nuevos dispositivos.
  - **Defensa contra inyecciones y rutas inseguras:** Validacion estricta de `video_id`, URLs externas HTTPS, enlaces oficiales de GitHub Releases, bloqueo de rutas SMB/UNC y archivos locales >250 MB, token aleatorio por sesion en servidores locales de video y saneado DOM/URL (`safeImgUrl`, `data-*`) en Android WebView.
- **Atmosfera Sonora en Vivo:**
  - Mezclador ambiental procedural en tiempo real independiente de la musica (`Apagado`, `Lluvia`, `Vinilo`, `Olas`, `Concentracion`) con control de nivel propio tanto en Windows (`rodio`) como en Android (`AudioTrack`).
- **Momentos Glassify:**
  - Guarda marcadores con etiqueta y segundo exacto por cada cancion para saltar al instante al coro, drop o solo favorito.
- **ADN Diario y Pulso de Energia:**
  - Seguimiento diario de minutos escuchados y racha de dias en Inicio junto con selector de energia (**Suave**, **Equilibrado**, **Intenso**) que adapta tus recomendaciones.

---

## Verificacion de integridad (SHA-256 — v2.5.0)

- **`glassify.exe`:** `6FB4F600FECDA81F6DBAC699991CA4F02F560AF4A3F3920C628158403672A975`
- **`Glassify.apk`:** `CAA9FE9E5C777BDB9CD7215235C46A28A58A5959714B776A07889AAACB8ED52B`

---

## Autoria

- **Autor original:** `lissandroemanuelgonzales`
- **Derechos:** Todos los derechos reservados 2026 `lissandroemanuelgonzales`
