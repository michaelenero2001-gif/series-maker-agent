---
name: video-maker
description: Produce videos verticales 9:16 (1080x1920) con clips reales de Pixabay, narración en español con edge-tts y subtítulos dinámicos quemados con FFmpeg.
---

# Video Maker — clips reales de Pixabay + voz en español + FFmpeg

## Reglas estrictas

1. **Solo clips de video reales de Pixabay.**
   - Busca en `https://pixabay.com/videos/` y descarga **únicamente archivos de video MP4 reales** desde Pixabay (video-files de `cdn.pixabay.com`).
   - Nunca uses imágenes fijas, GIF, imágenes generadas por IA, ni clips de otras fuentes.
   - Cada clip debe estar relacionado con la escena correspondiente del guion.
   - Usa la clave `PIXABAY_API_KEY` desde `.env`. Nunca imprimas ni subas la clave.

2. **Formato vertical 1080x1920 (9:16) con recorte al centro.**
   - Escala cada clip para cubrir 1080x1920 y recorta el centro:
     `scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920`
   - Salida: H.264 (libx264), 30 fps, `yuv420p`, audio AAC 48 kHz.

3. **Narración en español con edge-tts.**
   - Genera la voz con `edge-tts` (p. ej. `es-ES-AlvaroNeural` o `es-MX-JorgeNeural`).
   - Usa la duración real del audio para ajustar la duración de cada escena.

4. **Subtítulos dinámicos sincronizados y quemados.**
   - Crea subtítulos `.ass`/`.srt` sincronizados con la voz y quémalos en el video con el filtro `subtitles` de FFmpeg.
   - Estilo legible en vertical: texto grande, centrado, negrilla, contorno oscuro, dentro de la zona segura inferior.

5. **Montaje final.**
   - Concatena las escenas 1080x1920 con FFmpeg y mezcla la narración en español.
   - Verifica que el resultado sea 1080x1920, que tenga audio y que los subtítulos estén quemados.

## Flujo

1. Leer el guion y dividirlo en escenas.
2. Para cada escena: buscar en la API de Pixabay (`https://pixabay.com/api/videos/`) con `q` relacionado a la escena, elegir un video MP4 y descargarlo.
3. Generar la narración de cada escena con `edge-tts`.
4. Recortar cada clip al centro a 1080x1920 y ajustar su duración a la narración.
5. Generar y quemar los subtítulos.
6. Unir todo con FFmpeg y exportar el MP4 final 1080x1920.
