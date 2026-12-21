# Guía de diseño

El portafolio está dirigido a reclutadores y líderes técnicos. El diseño busca transmitir seriedad y criterio técnico: que la información se lea rápido y que el trabajo, no la decoración, sea el protagonista.

## Principios

1. **Contenido primero.** Nombre, rol, disponibilidad y stack son visibles sin desplazarse. Los casos de proyecto conservan toda su profundidad en el diálogo.
2. **Sobriedad.** Superficies planas, bordes de 1 px y un solo color de acento. Sin degradados, brillos, sombras decorativas, emojis ni ilustraciones genéricas.
3. **Jerarquía tipográfica clara.** Una familia para el texto y una monoespaciada solo para metadatos (etiquetas, periodos, tecnologías).
4. **Accesibilidad.** Contraste AA en ambos temas, foco visible, objetivos táctiles de al menos 38 px y respeto a `prefers-reduced-motion`.
5. **Exactitud.** Ninguna cifra o afirmación visual que el contenido no respalde.

## Tipografía

| Uso | Fuente | Tamaño |
| --- | --- | --- |
| Nombre (h1) | IBM Plex Sans 600 | 2.5–4.25 rem, fluido |
| Títulos de sección | IBM Plex Sans 600 | 1.85–2.6 rem, fluido |
| Texto base | IBM Plex Sans 400 | 1.0625 rem (17 px) |
| Resúmenes de proyecto y casos | IBM Plex Sans 400 | 1.125 rem (18 px) |
| Metadatos y etiquetas | IBM Plex Mono 500, mayúsculas | 0.75–0.8125 rem |

El texto de lectura se mantiene grande a propósito: una versión anterior se rechazó por tener texto demasiado pequeño.

## Color

Los tokens viven al inicio de `css/style.css`. Cada tema define los mismos nombres.

| Token | Claro | Oscuro | Uso |
| --- | --- | --- | --- |
| `--bg` | `#f5f6f8` | `#0f141a` | Fondo de página |
| `--surface` | `#ffffff` | `#151c24` | Tarjetas, paneles y secciones alternas |
| `--surface-2` | `#eef1f5` | `#1c2530` | Chips y fondos secundarios |
| `--border` | `#d8dde5` | `#2a3542` | Separadores y bordes |
| `--text` | `#121a26` | `#e8edf3` | Texto principal |
| `--text-muted` | `#46505f` | `#aab4c1` | Texto secundario |
| `--text-subtle` | `#5a6575` | `#9aa5b3` | Metadatos |
| `--primary` | `#1f4fbf` | `#8fb0ff` | Acento: enlaces, botón principal, marcadores |

El acento se usa con moderación: botón principal, enlaces, etiquetas de sección y marcadores de listas. El resto de la interfaz es neutra.

## Componentes

- **Hero:** nombre completo, posicionamiento en una frase, resumen, tabla de datos clave (stack, ubicación, disponibilidad, idiomas) y panel "Actualmente" con el proyecto en curso.
- **Tarjetas de proyecto:** etiqueta de tipo, título, resumen, tres aportaciones, botón al caso completo, tecnologías y pie con estado y periodo. Las tarjetas de una fila comparten altura.
- **Diálogo de caso completo:** `<dialog>` nativo con barra fija, cierre con Escape y botón, y retorno del foco.
- **Experiencia:** columna de metadatos (periodo, rol, empresa) y columna de contenido; tabla de proyectos por periodo que en móvil se apila.
- **Habilidades:** cuadrícula de categorías separadas por líneas de 1 px, sin iconos.
- **Contacto:** lista de definiciones con correo, teléfono, ubicación y perfiles.

## Breakpoints

| Ancho | Cambio |
| --- | --- |
| ≤ 1240 px | Proyectos y habilidades a dos columnas |
| ≤ 1100 px | Hero en una columna |
| ≤ 960 px | Menú hamburguesa; experiencia, perfil y contacto en una columna |
| ≤ 700 px | Todas las cuadrículas a una columna; tabla de proyectos apilada |

## Qué evitar al extender el diseño

- Frases publicitarias o eslóganes ("resuelvo complejidad", "impacto real").
- Contadores animados, insignias con puntos pulsantes, orbes o fondos con patrones.
- Iconos decorativos junto a cada título.
- Métricas sin contexto o redondeadas hacia arriba.
