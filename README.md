# Glassify — Liquid Glass Music Player (Windows y Android)

**Glassify** es una alternativa moderna, ligera y gratuita a Spotify impulsada por **YouTube Music / YouTube Premium**, disenada con estetica **Liquid Glass** (con boton rapido para activar o desactivar el modo cristal al instante), **sincronizacion en tiempo real entre movil y PC (Wi-Fi y Nube)**, **reconocimiento oficial como reproductor multimedia del sistema**, **Modo DJ AutoMix Dual-Deck**, **DSP de audio profesional** y **Escudo Glassify** de seguridad y privacidad.

Creada originalmente por **lissandroemanuelgonzales** (2026 — Todos los derechos reservados).

---

## Descargas oficiales (v2.6.0)

Puedes descargar los archivos directamente desde este repositorio o desde **[Releases](https://github.com/convidad/Glassify-Music/releases/latest)**:

| Archivo | Plataforma | Tamano | Descripcion |
|---|---|---|---|
| **[`glassify.exe`](./glassify.exe)** | **Windows 10 / 11 (64-bit)** | ~11.3 MB | Aplicacion nativa de escritorio en Rust (Symphonia + WASAPI). Incluye resolucion multi-cliente renovada para reproduccion continua (`visitor_id`, `VISIONOS 0.1`, `IOS 20.10.4`, `ANDROID 20.10.38`), **Modo DJ AutoMix Dual-Deck** con Crossfader A/B, Bass-Swap y filtro LPF/HPF, **EQ parametrico de 7 bandas + AutoEQ**, **Modo Sing Karaoke**, **Efectos Creativos DSP**, **Sweet Fades + pre-carga de 3 pistas**, **Playlists Inteligentes** con reglas y exportacion/importacion `.m3u` / `.json`, boveda **Windows DPAPI**, **Wi-Fi Directo HMAC + PIN**, AI DJ y Discord Rich Presence. Firma Authenticode valida hasta 2051. |
| **[`Glassify.apk`](./Glassify.apk)** | **Android 8.0+ (API 26+)** | ~233 KB | Aplicacion movil firmada (v2/v3 valida hasta 2054, `versionCode 260`). Incluye reparacion critica del reproductor y letras (`sheetLyrics`), resolucion multi-cliente actualizada, **Mesa DJ nativa (`GlassifyAudioMixer` sobre `MediaExtractor` + `MediaCodec` + `AudioTrack`)**, **EQ de 7 bandas + AutoEQ**, **Modo Sing**, **Efectos Creativos (`Sala / Reverb`, `8D Envolvente`, `Lo-Fi Calido`, `Club Bass`)**, **Sweet Fades con pre-cache de 3 canciones**, **Playlists Inteligentes**, **Widget de pantalla de inicio (`GlassifyAppWidgetProvider`)**, exportacion/importacion `.m3u` / `.json` y boveda **Android Keystore AES-256-GCM**. |

---

## Novedades de Glassify v2.6.0

- **Reparacion integral de reproduccion en Windows y Android:**
  - Sustitucion de clientes InnerTube obsoletos o bloqueados por resolucion dinamica de `visitor_id` y clientes activos (`VISIONOS 0.1`, `IOS 20.10.4`, `ANDROID 20.10.38`) con cabecera `User-Agent` emparejada por cliente y lectura por rangos HTTP.
  - Restauracion del contenedor de letras en Android (`sheetLyrics`) que interrumpia el arranque de `resolveAudioAsync`, ademas de cola de comandos pendientes en `MainActivity` y watchdog de carga de 24 s en Windows.
- **Modo DJ AutoMix y Mesa Dual-Deck (Mezcla directa de playlists y cola):**
  - Motor de doble deck independiente (**Deck A** y **Deck B**) en ambos sistemas operativos con **AutoMix DJ (Bass-Swap)**, **Empate DJ**, **Crossfader manual A/B**, **Filtro DJ LPF/HPF**, **Mezcla DJ ahora**, **Cargar en Deck B** y **Ordenar Cola DJ**.
- **EQ Parametrico de 7 Bandas + Perfiles AutoEQ (Funcion 9):**
  - Bandas reales de `60 Hz` a `12 kHz` mediante filtros biquad y curvas dedicadas para **AirPods Pro 2**, **Sony WH-1000XM5**, **Galaxy Buds2 Pro**, **IEM Estudio (KZ/Moondrop)** y **Altavoces Portatil**.
- **Modo Sing Karaoke en Vivo (Funcion 6):**
  - Deslizador regulable de atenuacion vocal (`0% a 100%`) con preservacion de subgraves por debajo de `240 Hz`.
- **Efectos de Audio Creativos en Tiempo Real (Funcion 13):**
  - Perfiles seleccionables: **Sin efecto**, **Sala / Reverb**, **8D Envolvente**, **Lo-Fi Calido** y **Club Bass**.
- **Sweet Fades + Pre-cache Inteligente de 3 Pistas (Funcion 14):**
  - Transiciones suaves guiadas por energia RMS y descarga anticipada en segundo plano de las siguientes 3 pistas de la cola para eliminar cortes entre canciones.
- **Playlists Inteligentes Basadas en Reglas (Funcion 2):**
  - Listas dinamicas listas para usar (**Radar Mas Repetidas**, **Sesion Favoritas Inteligente**, **Recien Descubiertas**) y constructor personalizado por artista, genero, energia o reproducciones minimas, compatibles con mezcla directa en Modo DJ.
- **Widget Nativo en Android y Exportacion `.m3u` / `.json` (Funcion 20):**
  - Widget de pantalla de inicio para controlar reproduccion, pista anterior/siguiente y abrir la app al instante, junto con importacion y exportacion portable de playlists entre dispositivos.

---

## Verificacion de integridad (SHA-256 — v2.6.0)

- **`glassify.exe`:** `8F946409D96EC62B0A2EC6D75557A37AD75EFF119894543333764880CAE3D3F4`
- **`Glassify.apk`:** `EC70D20EE52921B8C07B66676625ACE70AAF22C4A1559EA28274984E845E1F09`
- **`Glassify-Windows-2051.cer`:** `F1DEEFD7E8843C2B8AE6C8FA4F7C10BE3192DF9C14DB3E24FCD6B5DD1C99CDA0`

---

## Autoria

- **Autor original:** `lissandroemanuelgonzales`
- **Derechos:** Todos los derechos reservados 2026 `lissandroemanuelgonzales`
