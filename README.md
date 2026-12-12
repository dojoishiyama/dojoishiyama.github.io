# Dojo Katsuya Ishiyama, sitio web

Sitio del Dojo Katsuya Ishiyama (Altos de la Laguna, Maldonado, Uruguay):
Karate Shotokan y Jiu-Jitsu Brasilero.

## Qué es

Sitio estático + PWA. Sin backend, sin base de datos, sin costos de servidor.
Las consultas e inscripciones salen por WhatsApp con mensaje pre-armado.

- `index.html`: la página (contenido, estilos y la animación del video al bajar).
- `assets/`: el video (`film.mp4`), sus imágenes fijas, fotos, logo e íconos.
- `manifest.webmanifest` + `sw.js`: hacen que se pueda instalar en el celular y que
  abra sin conexión.
- `img/`: fotos de la versión anterior, conservadas.

## Cómo actualizar contenido

Este `index.html` es generado: no se edita a mano. La fuente está en el proyecto
`dojo-ishiyama` (textos y horarios en `app/src/components/dojo/` y
`app/src/scroll-scrub-scenes.ts`). Se regenera con
`node export/build.js <puppeteer-core> --pages <carpeta>` y se copia acá.

## Publicación

Hosteado con GitHub Pages desde este repositorio (rama `main`). Publica solo en 1-2
minutos después de subir.
