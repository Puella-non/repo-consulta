# Carpeta css/ (consulta rapida)

Misma estructura que el resto del repo: un archivo por tema, bloque entre
`COPIA DESDE AQUI` / `HASTA AQUI` y un `GLOSARIO` al final con cada propiedad explicada.

## Si piden... abre este archivo

| Si piden / necesitas | Archivo |
|---|---|
| Enlazar mi CSS con Bootstrap (orden correcto) | `00-como-enlazar-css.html` |
| Seleccionar elementos, hover, especificidad | `01-selectores-y-especificidad.css` |
| Margenes, padding, bordes, sombras, unidades | `02-caja-y-espaciado.css` |
| Colores, fuentes, texto, fondos, degradados | `03-colores-fondos-tipografia.css` |
| Alinear / centrar / distribuir en fila o columna | `04-flexbox.css` |
| Galerias y layouts de pagina | `05-grid.css` |
| Posicionar, superponer, fijar, ocultar | `06-posicion-y-z-index.css` |
| Responsive (movil / tablet / escritorio) | `07-media-queries.css` |
| Cambiar colores/estilos de Bootstrap | `08-variables-y-sobrescribir-bootstrap.css` |
| Efectos hover, transiciones, animaciones | `09-hover-transiciones-animaciones.css` |
| Hero, card, navbar, footer, tabla personalizados | `10-componentes-personalizados.css` |
| Trucos: texto cortado, imagenes, tablas, inputs | `11-utilidades-y-trucos.css` |
| Buscar por objetivo ("centrar", "ocultar en movil") | `CHULETA-CSS.md` |

## Como usarlo en la prueba

1. Crea `css/style.css` en tu proyecto y enlazalo DESPUES de Bootstrap (ver archivo 00).
2. Busca el tema, copia el bloque entre las marcas y cambia nombres de clase y valores.
3. Si algo no se ve: F12 > Elements > Styles para ver que regla gana.

## Como agregarla a tu repo

Copia esta carpeta dentro de `repo-consulta/` junto a las demas.
Luego:

    git add css
    git commit -m "Agrega carpeta css de consulta"
    git push
