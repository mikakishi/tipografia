# Tipografía Color — v4 SVG real

Sube esta carpeta completa a GitHub Pages.

Para conservar el color exacto del SVG usa **OTF SVG Color REAL**.

**No uses COLRv0 para reproducir el SVG tal cual:** COLRv0 no entiende un SVG completo; solo capas vectoriales simples + paleta. En muchas apps se verá negro.

Correcciones v4:
- Incrusta colores CSS de `.st0`, `.st1`, etc. como atributos `fill`/`stroke` directos.
- Elimina `<style>`, `class`, `width` y `height` internos del SVG.
- Mantiene `viewBox` y baseline normalizada.
- Exporta OpenType-SVG como `.otf`.
