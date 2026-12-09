---
name: imagen-detras
description: Pone una imagen en la mitad de arriba del cuadro y deja la persona por delante, cruzando la línea; la mitad de abajo conserva el video original. Úsala con /imagen-detras y el video, o cuando pidan poner una imagen detrás de la persona, mostrar una captura o foto arriba mientras habla a cámara.
---

# /imagen-detras

Pone una imagen en la mitad de arriba del cuadro (o en la altura que se pida) y deja a la persona recortada por delante, de modo que cruza la línea entre la imagen y el video original. La mitad de abajo sigue mostrando el video original, sin desenfoque.

Parte del pack gratuito de efectos de Converzzo (@converzzo).

## Primero
1. Corre `bash "<carpeta de esta skill>/../../preparar.sh"` (la carpeta de esta skill es la que aparece como "Base directory"). La primera vez instala el motor (1 a 3 minutos): avísale a la persona en una línea que es solo esta vez. Después responde `LISTO` al instante.
   Si imprime `FALTA_FFMPEG`, `FALTA_NODE` o `FALTA_PYTHON`, instala eso tú mismo (Mac: `brew`, Windows: `winget`, Linux: `apt`) y vuelve a correrlo. En Windows usa Git Bash.
2. Lee `~/.claude/efectos-converzzo/GUIA.md` y sigue su flujo: video, momentos, plan, fotos de control, render.

## Cuándo ponerlo
- Pide a la persona que suba la imagen que quiere de fondo (una captura, una foto o un diseño). Puede cambiar en cada video, así que nunca uses una imagen de ejemplo ni una anterior sin preguntar. También pide el tramo del video (desde qué segundo hasta cuál).
- La persona debe estar a cuadro y bien recortada. Si la imagen tapa algo importante del video, sugiere cambiar la altura.

## Capa
```json
{"efecto": "imagen-detras", "desde": 4.0, "hasta": 9.5, "imagen_archivo": "captura.png", "altura": 0.5}
```
Opciones: `imagen_archivo` (ruta relativa al plan o absoluta), `altura` (fracción del alto del cuadro que ocupa la imagen desde arriba; 0,5 es la mitad de arriba), `difuminado` (0 a 0,5; fracción de la altura de la imagen que se desvanece en el borde de abajo, 0,12 por defecto, para que no quede una raya), `transicion` (0.35 s de entrada y salida suave).

Se puede combinar con cualquier otro efecto del pack en el mismo plan (ver GUIA.md).
