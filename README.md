# Glassify — Liquid Glass Music Player (Windows y Android)

**Glassify** es una alternativa moderna, ligera y gratuita a Spotify impulsada por **YouTube Music / YouTube Premium**, disenada con estetica **Liquid Glass** (con boton rapido para activar o desactivar el modo cristal al instante), **salas colaborativas Escuchar Juntos**, **sincronizacion en tiempo real entre movil y PC (Wi-Fi Directo y Nube)**, **reconocimiento oficial como reproductor multimedia del sistema** y **Escudo Glassify** de seguridad y privacidad.

Creada originalmente por **lissandroemanuelgonzales** (2026 — Todos los derechos reservados).

---

## Descargas oficiales (v2.8.1)

Puedes descargar los archivos directamente desde este repositorio o desde **[Releases](https://github.com/convidad/Glassify-Music/releases/latest)**:

| Archivo | Plataforma | Tamano | Descripcion |
|---|---|---|---|
| **[`glassify.exe`](./glassify.exe)** | **Windows 10 / 11 (64-bit)** | ~11.98 MB (`12557752` bytes) | Aplicacion nativa en Rust (`v2.8.1`, Symphonia + WASAPI). Incluye motor de iconos vectoriales supermuestreados `2x` (`resvg` -> RGBA `image::Handle`) 100% centrados en pantallas HiDPI (`100%`, `125%`, `150%`, `200%`), animaciones a 60 FPS, apartado **Escuchar Juntos** con codificacion ASCII segura (`GLRM1:` Base64) inmune a fallos UTF-8 y sincronizacion de posicion al segundo exacto, y **Glassify Connect** (`Escuchar aqui`, Wi-Fi Directo con `trust_mac`). Firma Authenticode valida hasta 2051. |
| **[`Glassify.apk`](./Glassify.apk)** | **Android 8.0+ (API 26+)** | ~241.4 KB (`247214` bytes) | Aplicacion movil firmada (v2/v3 valida hasta 2054, `versionCode 281`, `versionName 2.8.1`). Incluye iconos vectoriales nativos y SVG centrados al subpixel, animaciones GPU de orbes y reproductor de resorte, seccion **Escuchar Juntos** con transporte `GLRM1:` Base64 compatible con tildes y caracteres especiales, cola compartida editable por todos los participantes, y **Glassify Connect** corregido. |

---

## Novedades de Glassify v2.8.1

- **Centrado exacto de iconos en monitores HiDPI (Windows y Android):**
  - En **Windows** (`src/icons.rs`, `Cargo.toml`) se elimina el pipeline `svg` de `iced_tiny_skia 0.13` (que duplicaba el factor de escala DPI `1.25x / 1.50x` desplazando los iconos fuera de sus botones) y se reemplaza por rasterizacion vectorial `resvg` con supermuestreo `2x` sobre `image::Handle` RGBA en contenedores centrados.
  - En **Android** (`assets/index.html`) se fija `display: block` y alineacion flex centrada sin desfase de linea base en todos los botones circulares y menus contextuales con iconos SVG.
- **Salas colaborativas Escuchar Juntos reparadas (`GLRM1:` Base64 + control de version):**
  - Se corrige el error `HTTP 500` del almacenamiento en la nube cuando los nombres de anfitrion o canciones contenian tildes, enes o guiones UTF-8 (`Anfitrion`, `Cancion`, titulos en espanol), codificando el estado de la sala en ASCII puro (`GLRM1:<base64>` sobre `glassify_room_v2_`).
  - Se anade proteccion por `known_version` en el latido de sincronizacion del anfitrion para que nunca sobrescriba canciones anadidas, seleccionadas o eliminadas por invitados, auto-insercion en la cola compartida cuando el anfitrion inicia una pista nueva, y salto automatico al segundo exacto (`position_secs`) al unirse a una sala activa.

---

## Verificacion de integridad (SHA-256 — v2.8.1)

- **`glassify.exe`:** `E58C9B21FBCA01E96D1D3C4869F64A6B14557B443B86201DB3ADAE188E126ED5`
- **`Glassify.apk`:** `B4F07910592A684F8EB8C3DED89604FF8047CC72731F0E0CA1FCEB4E46C1D769`
- **`Glassify-Windows-2051.cer`:** `F1DEEFD7E8843C2B8AE6C8FA4F7C10BE3192DF9C14DB3E24FCD6B5DD1C99CDA0`

---

## Autoria

- **Autor original:** `lissandroemanuelgonzales`
- **Derechos:** Todos los derechos reservados 2026 `lissandroemanuelgonzales`
