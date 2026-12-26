# Glassify — Liquid Glass Music Player (Windows y Android)

**Glassify** es una alternativa moderna, ligera y gratuita a Spotify impulsada por **YouTube Music / YouTube Premium**, disenada con estetica **Liquid Glass** (con boton rapido para activar o desactivar el modo cristal al instante), **sincronizacion en tiempo real entre movil y PC (Wi-Fi y Nube)**, **reconocimiento oficial como reproductor multimedia del sistema** y **Discord Rich Presence estilo Spotify**.

Creada originalmente por **lissandroemanuelgonzales** (2026 — Todos los derechos reservados).

---

## Descargas oficiales (v2.4.0)

Puedes descargar los archivos directamente desde este repositorio o desde **[Releases](https://github.com/convidad/Glassify-Music/releases/latest)**:

| Archivo | Plataforma | Tamano | Descripcion |
|---|---|---|---|
| **[`glassify.exe`](./glassify.exe)** | **Windows 10 / 11 (64-bit)** | ~10.9 MB | Aplicacion nativa de escritorio escrita en Rust puro. Arranque rapido, bajo consumo de RAM, motor de audio Symphonia + WASAPI, **reproductor oficial del sistema (Windows SMTC, teclas multimedia, Bluetooth, Abrir con para MP3/M4A/WAV/OGG/AAC y protocolo `glassify://`)**, **Glassify Connect Wi-Fi Directo y Modo Espejo en tiempo real**, **guardado automatico del minuto exacto y vista al cerrar**, AI DJ por voz y texto, perfiles de musicos, Discord Rich Presence automatico, cola interactiva y descargas `.m4a`. Firma Authenticode valida hasta 2051. |
| **[`Glassify.apk`](./Glassify.apk)** | **Android 8.0+ (API 26+)** | ~184.6 KB | Aplicacion movil firmada (v2/v3 valida hasta 2054) con interfaz **Liquid Glass a 60 FPS**, servicio en segundo plano compatible con **MediaBrowserService**, **MediaButton**, **`APP_MUSIC`** y apertura de archivos de audio locales (`audio/*`), **Glassify Connect LAN y Nube en segundo plano** (funciona incluso con la pantalla apagada), **guardado nativo al salir o deslizar desde Recientes**, reproductor de video HD, letras karaoke sincronizadas y aprendizaje de gustos. |

---

## Novedades de Glassify v2.4.0

- **Reconocimiento oficial como Reproductor de Musica en Windows y Android:**
  - En Windows integra **System Media Transport Controls (`SMTC`)**, teclas multimedia del teclado, auriculares Bluetooth, control de volumen del sistema, registro de aplicaciones predeterminadas, menu Abrir con para archivos de audio locales (`.mp3`, `.m4a`, `.wav`, `.ogg`, `.aac`, `.mp4`, `.opus`, `.webm`), protocolo `glassify://` e instancia unica.
  - En Android registra categoria oficial `APP_MUSIC`, `MUSIC_PLAYER`, filtros `ACTION_VIEW` (`audio/*`), `GlassifyMediaBrowserService` y receptor `MediaButtonReceiver`.
- **Glassify Connect en tiempo real (`Movil <-> PC`) y Modo Espejo:**
  - Descubrimiento automatico por red Wi-Fi local (sin necesidad de iniciar sesion) y respaldo rapido por Nube cuando estas con datos moviles.
  - Corre directamente dentro del servicio en segundo plano de Android (`MusicService`), mostrando portada, barra de progreso en vivo y controles remotos en ambos dispositivos.
  - Interruptor **Espejo en vivo (`ON/OFF`)** para reproducir y sincronizar en tiempo real lo que suena en tu movil directamente en el ordenador y viceversa, ademas de continuar en el segundo exacto (`Escuchar aqui`) y transferir toda la cola (`Enviar cola`).
- **Guardado del punto exacto al cerrar la app:**
  - Tanto `glassify.exe` como `Glassify.apk` guardan el minuto exacto de reproduccion, cola, indice actual, pestana/artista/playlist y modos `Aleatorio`/`Bucle` para reanudar exactamente donde lo dejaste al volver a abrir la app.
- **Nuevas utilidades en Cola, Busqueda y Reproductor:**
  - Botones **Guardar playlist** y **Mezclar** dentro del cajon de la Cola.
  - **Busquedas recientes** con accesos rapidos y limpieza en Busqueda.
  - Controles rapidos de **Velocidad (`0.75x - 2.00x`)**, **Temporizador de sueno**, **Romanizacion** y **Vista Limpia** en el reproductor a pantalla completa.

---

## Verificacion de integridad (SHA-256 — v2.4.0)

- **`glassify.exe`:** `60E27FA1614B925314B140751041872E5A9D765DD20803925C28CF91C9453122`
- **`Glassify.apk`:** `4D9741F2F85170DE44029E4580373756B949E42B9382465ACB0EBACF83946EEA`

---

## Autoria

- **Autor original:** `lissandroemanuelgonzales`
- **Derechos:** Todos los derechos reservados 2026 `lissandroemanuelgonzales`
