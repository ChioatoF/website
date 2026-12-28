# Franco Chioato — Landing Page (100% estática para GitHub Pages)

Sitio bilingüe (ES 🇦🇷 / EN 🇺🇸), sin servidor ni servicios externos.

## Archivos incluidos
- `index.html`: landing page completa con selector ES/EN, Instagram, LinkedIn, Enfoque (Electrónica, IEEE, Educación), Radioafición/YOTA/RCA, CV, Voluntariado, Honors, Hobbies, News/Media (con videos embebidos de YouTube), Links & Redirecciones, y Contacto (`mailto:` + copiar correo).
- `404.html`: permite que rutas como `francochioato.com.ar/proyecto` redirijan automáticamente según tu `data.json`.
- `data.json`: tus datos públicos en español e inglés.
- `.nojekyll`: desactiva Jekyll en GitHub Pages.
- `CNAME.example`: renombralo a `CNAME` cuando conectes tu dominio `francochioato.com.ar`.

## Cómo actualizar el sitio
1. Abrí tu página, editá cualquier sección (o tus links de Instagram/LinkedIn y correo).
2. Hacé clic en **Exportar data.json**.
3. Reemplazá `data.json` en la rama `main` de tu repositorio de GitHub Pages.

## Cómo crear redirecciones tipo `francochioato.com.ar/proyecto`
- **Opción A (automática):** agregá el link con un `slug` (ej. `proyecto`) en la sección **Links & Redirecciones**, exportá `data.json` y subilo. `404.html` se encarga de redirigir.
- **Opción B (archivo directo):** desde la tarjeta del link apretá **Redirect HTML** y subí ese archivo como `proyecto/index.html` en tu repo (carga al instante sin pasar por 404).
