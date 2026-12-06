# CHULETA CSS (busca por lo que quieres lograr)

Usa `Ctrl + Shift + F` en VS Code y escribe la palabra clave.

| Quiero... | Usa | Archivo |
|---|---|---|
| Centrar horizontal y vertical | `display:flex; justify-content:center; align-items:center` | 04 |
| Centrar un bloque con ancho fijo | `margin: 0 auto` | 02 |
| Centrar texto | `text-align:center` | 03 |
| Elementos en fila, uno a la derecha | `display:flex; justify-content:space-between` o `margin-left:auto` | 04 |
| Galeria de N columnas | `grid-template-columns: repeat(3, 1fr)` | 05 |
| Columnas que se adaptan solas | `repeat(auto-fit, minmax(250px, 1fr))` | 05 |
| Insignia en una esquina | padre `relative` + hijo `absolute; top; right` | 06 |
| Menu fijo arriba | `position:fixed; top:0; width:100%` (+ `padding-top` al body) | 06 |
| Capa oscura sobre imagen | `inset:0; background:rgba(0,0,0,.5)` | 06 / 10 |
| Ocultar en movil | `@media (max-width:767.98px){ display:none }` | 06 / 07 |
| Cambiar diseno en tablet/movil | `@media (max-width: 768px)` | 07 |
| Cambiar el color primario de Bootstrap | `--bs-primary` + `--bs-btn-bg` | 08 |
| Bootstrap no respeta mi CSS | Mi link va DESPUES, mas especifico, o `!important` | 00 / 08 |
| Efecto al pasar el mouse | `:hover` + `transition` | 09 |
| Animacion de entrada | `@keyframes` + `animation` | 09 |
| Imagen que no se deforma | `object-fit: cover` | 02 |
| Imagen de fondo | `background: url() center / cover` | 03 |
| Degradado | `linear-gradient(135deg, #a, #b)` | 03 |
| Sombra | `box-shadow: 0 4px 12px rgba(0,0,0,.15)` | 02 |
| Esquinas redondeadas / circulo | `border-radius: 12px` / `50%` | 02 |
| Cortar texto con "..." | `white-space:nowrap; overflow:hidden; text-overflow:ellipsis` | 11 |
| Tabla desplazable en movil | contenedor con `overflow-x:auto` | 11 |
| Footer pegado abajo | body `flex column; min-height:100vh` + `main{flex:1}` | 04 |
| Variables propias | `:root{--color:#000}` y `var(--color)` | 08 |

## Equivalencias rapidas Bootstrap <-> CSS

| Bootstrap | CSS |
|---|---|
| `p-3` / `m-3` | `padding:1rem` / `margin:1rem` |
| `mx-auto` | `margin-left:auto; margin-right:auto` |
| `d-flex` | `display:flex` |
| `justify-content-center` | `justify-content:center` |
| `align-items-center` | `align-items:center` |
| `text-center` | `text-align:center` |
| `fw-bold` | `font-weight:700` |
| `rounded` / `rounded-circle` | `border-radius` / `50%` |
| `shadow` | `box-shadow` |
| `w-100` | `width:100%` |
| `d-none d-md-block` | `display:none` + `@media (min-width:768px){display:block}` |
| `position-relative` | `position:relative` |
| `img-fluid` | `max-width:100%; height:auto` |

Escala de espaciado Bootstrap: 1 = .25rem, 2 = .5rem, 3 = 1rem, 4 = 1.5rem, 5 = 3rem.

## Errores tipicos

1. **Mi CSS no se aplica**: el `<link>` esta antes que Bootstrap, la ruta esta mal, o el nombre de la clase no coincide (revisa mayusculas y guiones).
2. **Olvidar el punto**: `.tarjeta {}` (clase) vs `tarjeta {}` (etiqueta que no existe).
3. **`z-index` no funciona**: el elemento no tiene `position`.
4. **`top/left` no funcionan**: el elemento es `position: static`.
5. **Absolute se va a otro lado**: al padre le falta `position: relative`.
6. **`transition` no anima**: ponla en el estado normal, no en `:hover`.
7. **`::before` / `::after` no se ven**: falta `content: ""`.
8. **Scroll horizontal en movil**: algun elemento con ancho fijo mayor a la pantalla; usa `max-width:100%`.
9. **Falta el meta viewport**: sin el, `@media` no responde bien en movil.
10. **Punto y coma o llave sin cerrar**: rompe todas las reglas siguientes; revisa en F12.
11. **Elemento `fixed` tapa el contenido**: agrega `padding-top` al body.
12. **Imagen deformada**: usa `object-fit: cover` con alto fijo.
