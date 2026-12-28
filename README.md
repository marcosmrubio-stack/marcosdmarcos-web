# marcosdmarcos-web

Web de Marcos D Marcos: geopolítica y macroeconomía, en perspectiva. https://marcosdmarcos.es

Web estática (HTML y CSS, sin dependencias), publicada con GitHub Pages. Todos los archivos van sueltos en la raíz, sin carpetas.

- `index.html`: portada (último análisis, vídeos, newsletter, sobre mí).
- `analisis.html`: análisis por tema y por zona. Admite `?tema=` y `?zona=` en la dirección.
- `1-cuba.html`, `0-netanyahu.html`...: un archivo por número de la newsletter.
- `portada-cuba.jpg.png`: portada del vídeo de Cuba. La usan `index.html` y `1-cuba.html`: no borrar.
- `logo-*.png` y `anagrama-*.png`: logotipos.
- `CNAME`: une la web con el dominio. No borrar.

Para añadir un número nuevo: crear `N-tema.html` en la raíz, añadirlo al listado `A` de `analisis.html` y actualizar la portada (último análisis, tarjetas de newsletter y vídeos).
