# Glassify — Liquid Glass Music Player (Windows & Android)

**Glassify** es una alternativa moderna, ligera y gratuita a Spotify impulsada por **YouTube Music / YouTube Premium**, diseñada con estética **Liquid Glass** (con botón rápido para activar o desactivar el modo cristal al instante).

Creada originalmente por **lissandroemanuelgonzales** (© 2026 — Todos los derechos reservados).

---

## Descargas oficiales (v1.0.0)

Descarga la versión para tu dispositivo desde la sección de **[Releases](https://github.com/convidad/Glassify-Music/releases/latest)**:

| Archivo | Plataforma | Tamaño | Descripción |
|---|---|---|---|
| **`glassify.exe`** | **Windows 10 / 11 (64-bit)** | ~9.7 MB | Aplicación nativa de escritorio escrita **100% en Rust puro** (sin Electron ni WebView). Arranque ultrarrápido (~0.5 s), bajo consumo de RAM (< 200 MB), motor de audio WASAPI + Symphonia, atajos de teclado (`Espacio`, flechas, `M`, `L`, `Ctrl+F`), cola interactiva, descargas `.m4a` y Radio Infinita Personalizada. No requiere instalación: solo haz doble clic. |
| **`Glassify.apk`** | **Android 8.0+ (API 26+)** | ~93 KB | Aplicación móvil firmada (v2/v3) con interfaz **Liquid Glass real a 60 FPS por GPU**, reproductor en segundo plano, mini-reproductor flotante expandible, pestaña de Cola, descarga directa a `Descargas/Glassify/`, letras en vivo y aprendizaje de gustos musicales. |

---

## ¿Qué ofrece Glassify?

- **Música 100% gratis y sin anuncios**: busca y reproduce millones de canciones de YouTube Music nada más abrir la app, sin necesidad de cuenta (con soporte opcional para vincular **YouTube Premium** o una **YouTube Data API v3 Key**).
- **Estética Liquid Glass con botón ON / OFF**: superficies cristalinas dinámicas que adaptan su color a la canción actual, 3 presets (*Crystal Liquid*, *Frosted Aurora*, *Obsidian Glass*) y modo sólido de alto rendimiento a un clic.
- **Aprendizaje de gustos y Radio Infinita Personalizada**: Glassify aprende en tiempo real de tus reproducciones, canciones terminadas, *Me Gusta*, playlists, descargas y saltos tempranos para crear tu feed **Para ti** y continuar automáticamente con música nueva similar cuando termina tu cola.
- **Cola de reproducción y Descargas**: gestiona tu cola al instante (`Cola`) y descarga cualquier canción en formato `.m4a` directo a tu carpeta `Descargas/Glassify/`.
- **Letras en vivo y biblioteca local**: consulta la letra de la canción actual y guarda tus *Me Gusta*, playlists personalizadas e historial localmente.

---

## Atajos de teclado (Windows)

- `Espacio`: Reproducir / Pausar
- `←` / `→`: Retroceder / Avanzar 5 segundos (`Ctrl + ←/→` para canción anterior / siguiente)
- `↑` / `↓`: Subir / Bajar volumen
- `M`: Silenciar / Activar sonido
- `L`: Activar / Desactivar Liquid Glass
- `Ctrl + F`: Ir directo al buscador

---

## Verificación de integridad y autoría (SHA-256)

Autor original: **`lissandroemanuelgonzales`** *(certificado incrustado de forma inamovible dentro de ambos binarios)*.

- **`glassify.exe` (SHA-256)**:
  ```text
  AD2EBD82CF64AAE0775108E83B4559CB36688BCAD591973DE676107157B0C064
  ```
- **`Glassify.apk` (SHA-256)**:
  ```text
  DE174796000A69CA1AA50EE378DCD2C482AF0BBA44B94A5E8B75B61F492107C5
  ```
