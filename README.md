# Franco Chioato — Sitio Público + Panel Admin (GitHub Pages)

## Estructura
- `index.html`: landing page **100% pública** (sin botones de edición, sin admin, sin importar/exportar ni textos de GitHub Pages). Lee los datos desde `./data.json`.
- `admin.html`: panel de edición privado (contraseña: `Website123`). No está enlazado desde ningún lugar de `index.html`.
- `404.html`: resuelve redirecciones como `francochioato.com.ar/proyecto` usando `data.json` (incluso para links ocultos del listado público).
- `data.json`: archivo único de datos en español e inglés.
- `.nojekyll`: evita el procesamiento de Jekyll en GitHub Pages.
- `CNAME.example`: renombralo a `CNAME` cuando conectes `francochioato.com.ar`.

## Flujo de edición
1. Entrá a `https://francochioato.com.ar/admin.html` e ingresá `Website123`.
2. Podés cargar tu `data.json` actual, editar cualquier sección (incluyendo hobbies bilingües ES/EN y visibilidad pública/oculta de cada link) y usar **Vista previa**.
3. Hacé clic en **Descargar data.json** y reemplazá el archivo `data.json` en la raíz de tu repo en GitHub.
