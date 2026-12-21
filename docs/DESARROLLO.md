# Guía de desarrollo y mantenimiento

Esta guía explica cómo está construido el portafolio, cómo ejecutarlo en local, cómo editar su contenido y cómo publicar cambios.

## Resumen técnico

| Aspecto | Decisión |
| --- | --- |
| Tecnología | HTML, CSS y JavaScript sin framework, bundler ni dependencias npm |
| Publicación | GitHub Pages desde la rama `main` |
| URL pública | https://deriancardenas.github.io/deriancardenas/ |
| Idiomas | Español (predeterminado) e inglés, con cambio en el cliente |
| Temas | Claro y oscuro; respeta `prefers-color-scheme` y recuerda la elección |
| Fuentes | IBM Plex Sans e IBM Plex Mono (Google Fonts); iconos Material Symbols servidos localmente |

`package-lock.json` es un remanente de una configuración anterior. No existe flujo npm y no se debe reintroducir sin una decisión explícita.

## Estructura

```text
.
├── index.html                 Contenido y estructura de todas las secciones
├── css/style.css              Tokens de diseño, layout, componentes y breakpoints
├── js/translations.js         Textos en español e inglés (una definición por clave)
├── js/main.js                 Tema, idioma, navegación, filtros, carruseles y casos completos
├── assets/
│   ├── fonts/                 Subconjunto local de Material Symbols y su licencia Apache 2.0
│   └── certs/                 Certificados en PDF enlazados desde la sección de formación
├── cursos/                    Reconocimientos de la Coding Cup y certificado de egreso
├── docs/                      Esta guía y la guía de diseño
├── README.md                  Presentación para el perfil de GitHub
└── AGENTS.md                  Contexto y reglas de exactitud para asistentes de código
```

## Ejecutar en local

Abrir `index.html` directamente en el navegador funciona, porque todas las rutas son relativas. Para probar con un servidor:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
# Abrir http://127.0.0.1:8000
```

## Cómo funciona el contenido bilingüe

1. Cada texto traducible tiene un atributo `data-i18n="clave"` en `index.html`.
2. `js/translations.js` define `i18nData.es` e `i18nData.en` con las mismas claves.
3. Al cargar la página, `setLanguage()` en `js/main.js` reemplaza el `innerHTML` de cada elemento con el valor del idioma activo y guarda la preferencia en `localStorage`.
4. El texto escrito directamente en `index.html` es el respaldo en español para cuando JavaScript no está disponible.

Reglas para editar textos:

- Cambia la clave en `es` y en `en` dentro de `js/translations.js`.
- Actualiza también el texto de respaldo en `index.html` para que coincida con la versión en español.
- Una clave nueva necesita su atributo `data-i18n` en el HTML y su valor en ambos idiomas.
- Los valores se insertan como HTML. Se permiten `<strong>`, `<br/>`, `<li>` y enlaces; escapa las comillas dobles dentro de las cadenas.

Las claves `theme-label`, `lang-toggle-label` y `menu-label` no tienen atributo `data-i18n`: `main.js` las usa como nombre accesible de los botones de tema, idioma y menú.

## Cómo agregar o editar un proyecto

Cada proyecto es un `<article class="project-card">` dentro de `.projects-grid`. Copia una tarjeta existente y conserva esta estructura, porque `main.js` la usa para construir el caso completo:

| Elemento | Clave de traducción | Uso |
| --- | --- | --- |
| `data-type` | — | `work` o `personal`, para los filtros |
| `data-project` | — | Identificador para `PROJECT_IMAGES` en `main.js` |
| `.project-title` | `proj-<id>-title` | Nombre y ámbito del proyecto |
| `.project-summary-box` | `proj-<id>-summary` | Resumen de dos o tres líneas |
| `.project-contribution ul` | `proj-<id>-highlights` | Tres aportaciones principales en `<li>` |
| `.project-desc` | `proj-<id>-desc` | Caso completo (formato abajo) |
| `.project-context` | `proj-<id>-context` | El reto y cómo se abordó |
| `.project-period` | `proj-<id>-period` | Periodo, también usado en la tabla de experiencia |

Formato de `proj-<id>-desc`, que `openProjectCase()` convierte en títulos, párrafos y listas:

```text
<strong>Título de bloque</strong><br/>Párrafo.<br/><br/><strong>Otro bloque</strong><br/>• Punto uno.<br/>• Punto dos.
```

- `<br/><br/>` separa bloques; un `<strong>` al inicio del bloque se convierte en título.
- Las líneas que empiezan con `•` se agrupan en una lista.
- Si cambias este formato, revisa también `openProjectCase()` en `js/main.js`.

Sin JavaScript, el contenido completo sigue disponible en el `<details>` de cada tarjeta. Con JavaScript, ese `<details>` se oculta y se reemplaza por el botón que abre el diálogo.

### Capturas de pantalla

`PROJECT_IMAGES` en `js/main.js` mantiene listas vacías a propósito. Solo deben agregarse capturas reales y autorizadas por el cliente, guardadas en `assets/projects/<id>/`. No se deben usar mockups como evidencia de trabajo real.

### Iconos

`assets/fonts/material-symbols-outlined.ttf` es un subconjunto: solo contiene los iconos que ya usa el sitio (por ejemplo `light_mode`, `dark_mode`, `open_in_full`, `close`). Un nombre de icono nuevo se mostraría como texto hasta ampliar la fuente. El diseño actual evita iconos decorativos.

## Exactitud del contenido

El portafolio complementa el CV y lo leen reclutadores. Antes de cambiar cifras, fechas o responsabilidades, revisa la sección "Contenido profesional y exactitud" de `AGENTS.md`. En resumen:

- No inventar métricas, clientes, enlaces públicos ni responsabilidades.
- Distinguir entre la escala de una plataforma y la aportación individual.
- Si una fuente nueva contradice el sitio, conservar el texto actual y confirmar con Derian antes de cambiarlo.

## Validación antes de publicar

```bash
node --check js/main.js
node --check js/translations.js
git diff --check
```

Comprobación de claves (todas las claves usadas existen en ambos idiomas):

```bash
node -e '
const fs = require("fs");
const i18nData = new Function(fs.readFileSync("js/translations.js", "utf8") + "; return i18nData;")();
const html = fs.readFileSync("index.html", "utf8");
const used = [...new Set([...html.matchAll(/data-i18n="([^"]+)"/g)].map(m => m[1]))];
for (const lang of ["es", "en"]) {
  const missing = used.filter(k => !(k in i18nData[lang]));
  console.log(lang, missing.length ? "faltan: " + missing.join(", ") : "completo");
}'
```

Revisión manual en navegador:

- Ambos temas y ambos idiomas.
- Anchos de 360, 390, 768, 1024, 1440 y 1920 px, sin desbordamiento horizontal.
- Filtros de proyectos, menú móvil (abre, cierra con Escape y al elegir un enlace).
- Diálogo de cada caso: foco dentro de la ventana, cierre con Escape y botón, retorno del foco al botón que lo abrió.
- Navegación completa con teclado y enlace "Saltar al contenido".
- Con `prefers-reduced-motion: reduce` no debe haber animaciones.

## Publicación

GitHub Pages publica automáticamente la rama `main`. El flujo recomendado:

1. Crear una rama para el cambio.
2. Validar con los comandos y la revisión anteriores.
3. Abrir un pull request y revisarlo.
4. Al fusionar en `main`, esperar a que termine el despliegue de Pages y verificar el sitio publicado.

Un commit en `main` no equivale a un despliegue verificado: confirma el resultado en la URL pública.

## Archivos privados

`.gitignore` excluye los archivos Markdown que no forman parte de la documentación del repositorio (por ejemplo `portfolio-data.md` o `ASSETS-README.md`), porque pueden contener borradores con datos no confirmados. Solo se versionan `README.md`, `AGENTS.md` y los documentos de `docs/`.
