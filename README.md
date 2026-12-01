# INFO-SAINZ

Portal informativo estudiantil, construido con HTML, CSS y JavaScript sin backend. Incluye navegación fija entre secciones con indicador de sección activa, búsqueda, filtros por categoría, lectura de artículos, menú móvil y opciones para compartir. El diseño usa los tonos azul y amarillo del emblema escolar. Los 22 artículos iniciales viven como datos locales en `app.js`. El archivo `logo.jpeg` contiene el emblema del Colegio Nacional Antonio José de Sainz, mostrado junto a la identificación del estudiante.

## Publicar gratis en GitHub Pages

1. Crea un repositorio en GitHub y sube `index.html`, `styles.css`, `app.js`, `logo.jpeg` y este README a la rama `main`.
2. En el repositorio, abre **Settings → Pages**.
3. En **Build and deployment**, elige **Deploy from a branch**, selecciona `main` y la carpeta `/(root)`, y guarda.
4. GitHub mostrará la dirección pública del sitio en esa misma sección.

Al ser un sitio estático, no necesita instalar paquetes ni compilarse. Las fotos usan imágenes remotas de Unsplash y las fuentes remotas de Google Fonts; el resto del sitio funciona desde los archivos del repositorio.

## Actualizar las noticias

Edita el arreglo `articles` en `app.js`. Cada nota tiene `id`, `category`, `section`, `title`, `summary`, `body`, `date`, `author` e `image`. Puedes añadir o quitar párrafos separándolos con una línea en blanco. Usa una imagen disponible públicamente y con permiso de uso. El artículo con `id: 'sanjose'` se usa como noticia de portada.

Las noticias que vienen con el proyecto son ejemplos educativos basados en el texto del brief; algunos textos son guías editoriales y no hechos confirmados. Verifica fechas, resultados, cifras, anuncios y fuentes antes de publicar información como noticia real. Añade las fuentes consultadas a `author` o al cuerpo de cada nota.

## Datos del proyecto

**INFO-SAINZ | NOTICIAS QUE CONECTAN CON LA REALIDAD**  
Estudiante y editor: Jhon Castro Salazar · Curso: 3.º “D” · Colegio Nacional Antonio José de Sainz · Oruro, Bolivia  
Proyecto educativo de periodismo digital.
