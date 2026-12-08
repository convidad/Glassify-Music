# Glassify — Liquid Glass Music Player (Windows & Android)

**Glassify** es una alternativa moderna, ligera y gratuita a Spotify impulsada por **YouTube Music / YouTube Premium**, diseñada con estética **Liquid Glass** (con botón rápido para activar o desactivar el modo cristal al instante), **Discord Rich Presence estilo Spotify** y **sincronización en la nube entre Windows y Android**.

Creada originalmente por **lissandroemanuelgonzales** (© 2026 — Todos los derechos reservados).

---

## Descargas oficiales (v1.1.0)

Puedes descargar los archivos directamente desde este repositorio o desde **[Releases](https://github.com/convidad/Glassify-Music/releases/latest)**:

| Archivo | Plataforma | Tamaño | Descripción |
|---|---|---|---|
| **[`glassify.exe`](./glassify.exe)** | **Windows 10 / 11 (64-bit)** | ~9.9 MB | Aplicación nativa de escritorio escrita **100% en Rust puro** (sin Electron ni WebView). Arranque ultrarrápido (~0.5 s), bajo consumo de RAM (< 200 MB), motor de audio WASAPI + Symphonia, **Discord Rich Presence automático estilo Spotify** (sin App ID), **Cuentas Glassify + Google** con sincronización cifrada PC ↔ Android, atajos de teclado (`Espacio`, flechas, `M`, `L`, `Ctrl+F`), cola interactiva, descargas `.m4a` y Radio Infinita Personalizada. No requiere instalación. |
| **[`Glassify.apk`](./Glassify.apk)** | **Android 8.0+ (API 26+)** | ~105 KB | Aplicación móvil firmada (v2/v3) con interfaz **Liquid Glass real a 60 FPS por GPU**, reproductor en segundo plano con **reanudación automática tras salir de otras apps con sonido** (TikTok, Instagram, WhatsApp, YouTube, juegos), **Inicio de sesión con Google y Cuentas Glassify** sincronizadas con Windows, compartir directo a Discord / Webhook, descarga directa a `Descargas/Glassify/`, letras en vivo y aprendizaje de gustos. |

---

## Novedades v1.1.0

- **Discord Rich Presence directo estilo Spotify (Windows):** muestra automáticamente **"Escuchando <canción>"**, artista, portada y **barra de progreso en tiempo real** (tiempo transcurrido y restante) sin necesidad de crear ni configurar ningún App ID, además de soporte opcional para Webhooks.
- **Cuentas Glassify e Inicio de sesión con Google (PC ↔ Android):** crea una cuenta o inicia sesión con tu cuenta de Google para sincronizar tus favoritos, playlists, cola e historial entre Windows y Android con **cifrado extremo a extremo** (`SHA-256 CTR`).
- **Reanudación inteligente en segundo plano (Android):** al cambiar a otra app con sonido y salir de ella, Glassify detecta cuándo termina el otro audio y reanuda tu música automáticamente (respetando pausas manuales, llamadas y desconexión de auriculares).
- **Conectividad con Discord en Android:** botón para compartir directamente en la app de Discord, envío por Webhook y metadatos `MediaSession` completos compatibles con puentes RPC de Android.

---

## ¿Qué ofrece Glassify?

- **Música 100% gratis y sin anuncios:** busca y reproduce millones de canciones de YouTube Music nada más abrir la app, sin cuenta obligatoria (con soporte opcional para **YouTube Premium** o **YouTube Data API v3 Key**).
- **Estética Liquid Glass con botón ON / OFF:** superficies cristalinas dinámicas que adaptan su color a la canción actual, 3 presets (*Crystal Liquid*, *Frosted Aurora*, *Obsidian Glass*) y modo sólido de alto rendimiento a un clic.
- **Aprendizaje de gustos y Radio Infinita Personalizada:** aprende en tiempo real de tus reproducciones, canciones terminadas, *Me Gusta*, playlists, descargas y saltos tempranos para personalizar **Para ti** y continuar automáticamente con música similar cuando acaba tu cola.
- **Cola de reproducción y Descargas:** gestiona tu cola al instante (`Cola`) y descarga cualquier canción en formato `.m4a` directo a `Descargas/Glassify/`.

---

## Atajos de teclado (Windows)

| Atajo | Acción |
|---|---|
| `Espacio` | Reproducir / Pausar |
| `←` / `→` | Retroceder / Avanzar 5 segundos |
| `Ctrl + ←` / `Ctrl + →` | Canción anterior / siguiente |
| `↑` / `↓` | Subir / Bajar volumen |
| `M` | Silenciar / Activar sonido |
| `L` | Activar / Desactivar Liquid Glass |
| `Ctrl + F` | Ir al buscador |

---

## Verificación de integridad (SHA-256 — v1.1.0)

- **`glassify.exe`:** `F740556842629A5A4C76A4C906E2FE57DEB470BBAAC29CB1BAC618D47B2A3960`
- **`Glassify.apk`:** `497D96D259FF143A694CAB9DCAC4662ABA68FC13B932C109C4821F96FB8EC089`

---

## Autoría

- **Autor original:** `lissandroemanuelgonzales`
- **Derechos:** Todos los derechos reservados © 2026 `lissandroemanuelgonzales`
