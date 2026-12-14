# Reporte de testing multimedia

## Entorno

- Servidor local: Live Server (`http://127.0.0.1:5500`).
- Navegadores: Google Chrome 159.0.8154.58 (64 bits) y Mozilla Firefox Developer Edition 163.0b2 (64 bits), con la caché desactivada en DevTools.
- Dispositivos simulados con DevTools de Chrome: iPhone 16 Pro Max (440 × 956) y Pixel 10 (412 × 924).

## Evidencias cross-device

![Simulación iPhone 16 Pro Max](testing-mobile_iPhone_16.png)

*Chrome DevTools simulando un iPhone 16 Pro Max (440 × 956) en modo claro: cabecera con control de audio Play/Stop, imágenes y vídeo vertical adaptados al ancho.*

![Simulación Pixel 10](testing-mobile_Pixel_10.png)

*Chrome DevTools simulando un Pixel 10 (412 × 924) en modo oscuro: mismo contenido sin desbordamientos.*

![Escritorio Chrome - modo claro](testing-desktop_Chrome_Claro.png)

*Vista de escritorio en Chrome, modo claro, con la música ambiental reproduciéndose.*

![Escritorio Chrome - modo oscuro](testing-desktop_Chrome_Oscuro.png)

*Vista de escritorio en Chrome, modo oscuro, con la música ambiental reproduciéndose.*

## Evidencias cross-browser

![Chrome - pestaña Network](testing-chrome_Status200.png)

*Google Chrome, pestaña Network: imágenes `.webp` (estado 200), vídeo `corporativo.webm` y audio `pista-acuario.ogg` (estado 206).*

![Firefox - pestaña Red](testing-firefox_Status200.png)

*Mozilla Firefox, pestaña Red: imágenes `.webp` (estado 200), vídeo `corporativo.webm` y audio `pista-acuario.ogg` (estado 206).*

## Resultados

| Prueba | Chrome | Firefox |
|---|---|---|
| Imágenes `<picture>` (WebP) | ✅ 200 | ✅ 200 |
| Vídeo WebM | ✅ 206 | ✅ 206 |
| Audio OGG (Play/Stop en cabecera) | ✅ 206 | ✅ 206 |
| Responsive (iPhone 16 Pro Max / Pixel 10) | ✅ | — |
| Modo claro / oscuro | ✅ | ✅ |

- El estado **206 (Partial Content)** es el esperado en vídeo y audio: el navegador descarga el archivo por partes a medida que se reproduce, en lugar de descargarlo entero de una vez.
- Los formatos de respaldo (JPG/PNG para imágenes, MP4 para vídeo y MP3 para audio) no se descargan en estas pruebas porque Chrome y Firefox soportan WebP, WebM y OGG. Solo los usan navegadores que no admiten esos formatos, como algunas versiones antiguas de Safari.
- El único error que aparece es `favicon.ico` (404): el navegador pide un icono de pestaña que el proyecto no tiene. No afecta al contenido multimedia.

## Evaluación

- Las imágenes usan `<picture>` con `srcset` en WebP y JPG/PNG como fallback.
- El vídeo usa `.webm` como formato principal y `.mp4` como respaldo dentro de `<video controls>`.
- El audio usa `.ogg` como formato principal y `.mp3` como respaldo dentro de `<audio controls loop>` en la cabecera, con botones Play/Stop personalizados.
- Todos los recursos multimedia que usa el HTML están en `src/media/{img,audio,video}`; los originales sin optimizar están en `media-bruto/`.
