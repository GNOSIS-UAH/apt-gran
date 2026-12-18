# Web del proyecto APT-GRAN

Sitio estático construido con [Astro](https://astro.build), con la misma hoja de estilos (convenciones al-folio: Roboto, un color de acento en `--global-theme-color`, barra y pie fijos, modo oscuro automático) que la web personal del IP. Todo el contenido vive en `src/content/` como ficheros Markdown con cabecera YAML; no hace falta tocar código para añadir noticias, resultados, publicaciones, recursos o personas.

## Uso

```bash
npm install        # solo la primera vez
npm run dev        # servidor local en http://localhost:4321
npm run build      # genera el sitio en dist/
```

## Añadir contenido

| Qué | Carpeta | Plantilla |
|---|---|---|
| Noticia | `src/content/noticias/` y `noticias/en/` | ver `2026-10-semana-ciencia.md` (campos opcionales `url` y `etiqueta` para un enlace, `imagen`, `imagen_alt` y `mas_imagenes` para fotos) |
| Resultado | `src/content/resultados/` y `resultados/en/` | `_ejemplo.md.txt` |
| Publicación | `src/content/publicaciones/` | `_ejemplo.md.txt` |
| Recurso (dataset, software) | `src/content/recursos/` | `_ejemplo.md.txt` |
| Persona | `src/content/equipo/` | cualquier fichero existente |
| Estudiante de TFM | se genera solo: entrada en resultados con `clase: tfm` | `_ejemplo.md.txt` |

Copia la plantilla, renómbrala a `<slug>.md`, rellena la cabecera y ejecuta `npm run build`. Si falta un campo obligatorio o un valor no es válido, la compilación falla indicando el fichero.

Los ficheros `_ejemplo.md.txt` no se publican.

### Imágenes en las noticias

Una noticia puede llevar fotos, que se muestran bajo el resumen y enlazan al fichero a tamaño completo. Los campos son opcionales:

- `imagen`: ruta del fichero dentro de `public/`, sin el `base` del sitio (por ejemplo, `img/2026-11-taller-grafos.jpg`).
- `imagen_alt`: texto alternativo, en el idioma de la noticia. Es obligatorio si hay `imagen`: sin él, la compilación falla.
- `mas_imagenes`: lista de fotos adicionales, cada una con su `imagen` y su `imagen_alt` (ambos obligatorios). Ver `2026-12-taller-grafos-celebrado.md`.

Una noticia también puede llevar un vídeo alojado en la propia web, sin reproductores externos: campo `video` con `src` (MP4 dentro de `public/`), `portada` (imagen fija) y `descripcion` (qué se ve, porque los vídeos no llevan sonido). Ver `2026-12-demostrador.md`. Un recurso puede enlazar al mismo vídeo con `video`.

El ancho y el alto se leen del propio fichero. Antes de añadir una foto, redúcela (1200 px de ancho como máximo, menos de 300 KB) y elimina sus metadatos EXIF.

## Idiomas

El español se sirve en la raíz y el inglés en `/en/`. Cada página tiene su equivalente en `src/pages/en/` y la navegación incluye el cambio de idioma. Los textos de interfaz (menú, rótulos, avisos) están en `src/i18n.ts`.

- **Noticias y resultados**: un fichero por idioma. Los ingleses van en la subcarpeta `en/` de la colección, con el mismo nombre de fichero que el español.
- **Publicaciones, recursos y equipo**: un solo fichero para ambos idiomas, con campos opcionales `titulo_en`, `venue_en`, `resumen_en` y `rol_en`. Si faltan, se muestra el texto en español.

## Páginas

- `src/pages/index.astro`: portada con presentación y últimas noticias. Los listados viven en `src/components/` y se reutilizan en ambos idiomas.
- `src/pages/proyecto.astro`: motivación, hipótesis, objetivos, impacto y financiación. Texto fijo.
- `src/pages/resultados.astro`: lista cronológica de resultados con etiqueta temática.
- `src/pages/publicaciones.astro`: agrupadas por tipo.
- `src/pages/recursos.astro`: tarjetas con enlaces a GitHub y Zenodo.
- `src/pages/equipo.astro`: fichas, colaboraciones y contacto.

## Datos estructurados

`src/components/JsonLd.astro` genera en cada página un bloque JSON-LD de schema.org con la universidad, los grupos, el proyecto (`ResearchProject` con su `MonetaryGrant`), las personas del equipo (con su ORCID como identificador), el sitio y la página. En publicaciones, recursos y resultados añade además cada entrada (`ScholarlyArticle`, `Dataset`, `SoftwareSourceCode`, `Thesis`). Los datos fijos del proyecto están en `proyecto`, en `src/i18n.ts`.

## Pendiente antes de publicar

- Enlaces reales a Zenodo, X y Bluesky en `src/components/Social.astro`.
- Crear el sitio `apt-gran` en GoatCounter (o cambiar `goatcounter` en `src/i18n.ts`).

## Despliegue en GitHub Pages

El repositorio es https://github.com/GNOSIS-UAH/apt-gran. Cada push a `main` ejecuta `.github/workflows/deploy.yml` y publica el sitio en https://gnosis-uah.github.io/apt-gran/. Si se cambia el repositorio o el dominio, ajustar `site` y `base` en `astro.config.mjs`.
