# Chuleta Bootstrap 5.3: busca aqui por lo que quieres lograr

Este archivo es solo un indice rapido. La explicacion completa esta en el glosario de cada archivo.

## Centrar cosas
| Quiero...                         | Clases                                              |
|-----------------------------------|-----------------------------------------------------|
| Centrar texto                     | `text-center`                                       |
| Centrar un bloque con ancho       | `mx-auto` (+ un ancho: `w-50`)                      |
| Centrar horizontal y vertical     | `d-flex justify-content-center align-items-center`  |
| Poner dos cosas en los extremos   | `d-flex justify-content-between`                    |
| Empujar un elemento a la derecha  | `ms-auto`                                           |

## Espaciado: `{m|p}{t|b|s|e|x|y}-{0..5|auto}`
`mt-3` margen arriba · `pb-2` padding abajo · `mx-auto` margen izq+der auto · `p-4` padding en los 4 lados · `gap-3` espacio entre hijos de flex/grid.

## Responsive
| Quiero...                          | Clases                                |
|------------------------------------|---------------------------------------|
| 1 columna en movil, 2 en tablet, 3 en desktop | `col-12 col-md-6 col-lg-4` |
| Ocultar en movil                   | `d-none d-md-block`                   |
| Mostrar solo en movil              | `d-md-none`                           |
| Imagen que no se desborda          | `img-fluid`                           |
| Tabla con scroll en movil          | `table-responsive` (en un div)        |

Breakpoints: `sm 576` · `md 768` · `lg 992` · `xl 1200` · `xxl 1400`

## Colores (reemplaza `{c}`)
`primary secondary success danger warning info light dark`
Texto `text-{c}` · Fondo `bg-{c}` · Borde `border-{c}` · Boton `btn-{c}` · Alerta `alert-{c}` · Fila de tabla `table-{c}`

## Texto
`fs-1..fs-6` tamano · `fw-bold` negrita · `fst-italic` cursiva · `text-uppercase` mayusculas · `text-muted` gris · `text-truncate` cortar con ... · `lead` destacado · `display-1..6` gigante

## Bordes, sombras, formas
`border` `border-0` `rounded` `rounded-circle` `rounded-pill` `shadow-sm` `shadow` `shadow-lg`

## Tamano y posicion
`w-25 w-50 w-75 w-100` · `h-100` · `min-vh-100` · `position-relative` `position-absolute` `sticky-top` `fixed-top`

## Componentes: atributos que activan el JS (sin escribir codigo)
| Componente | Boton / disparador                                          |
|------------|-------------------------------------------------------------|
| Hamburguesa, collapse | `data-bs-toggle="collapse" data-bs-target="#id"`  |
| Modal      | `data-bs-toggle="modal" data-bs-target="#id"` · cerrar: `data-bs-dismiss="modal"` |
| Tabs       | `data-bs-toggle="tab" data-bs-target="#id"`                 |
| Dropdown   | `data-bs-toggle="dropdown"`                                 |
| Carrusel   | `data-bs-ride="carousel"` · flechas: `data-bs-slide="prev|next"` |
| Offcanvas  | `data-bs-toggle="offcanvas" data-bs-target="#id"`           |
| Cerrar alerta | `data-bs-dismiss="alert"`                                |

## Errores tipicos
1. Falta el script `bootstrap.bundle.min.js` → menu, carrusel y modal no funcionan.
2. El `data-bs-target` no coincide con el `id` del elemento.
3. El carrusel no tiene ningun `.carousel-item` con `.active` → se ve vacio.
4. Falta el `<meta name="viewport">` → no es responsive en celular.
5. Una columna fuera de un `.row`, o un `.row` fuera de un `.container`.
6. Usar sintaxis de Bootstrap 4 (`data-toggle`, `ml-3`, `float-left`) → en Bootstrap 5 es `data-bs-toggle`, `ms-3`, `float-start`.
7. `label for="x"` que no coincide con `input id="x"`.

## Documentacion oficial
- Componentes: https://getbootstrap.com/docs/5.3/components/
- Utilidades: https://getbootstrap.com/docs/5.3/utilities/
- Layout (grid): https://getbootstrap.com/docs/5.3/layout/grid/
- Formularios: https://getbootstrap.com/docs/5.3/forms/overview/
- Iconos: https://icons.getbootstrap.com/
- HTML (MDN): https://developer.mozilla.org/es/docs/Web/HTML/Element
