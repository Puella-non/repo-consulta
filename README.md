# Repo de consulta rapida: HTML + Bootstrap 5

Un archivo por tema. Cada archivo tiene el mismo orden:

1. **Seccion 1**: la estructura basica (lo minimo que hay que escribir).
2. **Seccion 2 y 3**: versiones mejoradas (validacion, responsive, variantes).
3. **Al final**: un bloque de comentarios `GLOSARIO` con cada etiqueta, atributo y clase explicados.

Cada bloque a copiar esta entre `COPIA DESDE AQUI` y `HASTA AQUI`.

## Que archivo abrir

| Si te piden...                          | Abre                                   |
|-----------------------------------------|----------------------------------------|
| Empezar una pagina HTML desde cero      | `01-esqueleto-html.html`               |
| Empezar una pagina con Bootstrap        | `02-esqueleto-bootstrap.html`          |
| Formulario (basico, validado, Bootstrap)| `03-formulario.html`                   |
| Tabla                                   | `04-tabla.html`                        |
| Header / menu hamburguesa               | `05-navbar-hamburguesa.html`           |
| Carrusel                                | `06-carrusel.html`                     |
| Cards                                   | `07-cards.html`                        |
| Columnas, grid, flexbox, responsive     | `08-grid-responsive.html`              |
| Modal                                   | `09-modal.html`                        |
| Acordeon, tabs, collapse, panel lateral | `10-acordeon-tabs-collapse.html`       |
| Botones, alertas, badges, progreso      | `11-botones-alertas-badges.html`       |
| Texto, listas, imagenes, enlaces, video | `12-texto-listas-imagenes-enlaces.html`|
| Hero, secciones, footer                 | `13-hero-footer-secciones.html`        |
| Buscar una clase por nombre             | `CHULETA-BOOTSTRAP.md`                 |

## Como consultar durante la prueba

- Abre la carpeta en **VS Code** y usa `Ctrl + Shift + F` para buscar en todos los archivos.
  Ejemplo: busca `navbar-expand` y veras su definicion en el glosario del archivo 05.
- Abre el archivo del tema, copia el bloque entre `COPIA DESDE AQUI` y `HASTA AQUI`, y pegalo en tu proyecto.
- Revisa el resultado en el navegador con `F12` y el icono de celular (modo responsive).

## Subirlo a GitHub
```bash
git init
git add .
git commit -m "Repo de consulta HTML + Bootstrap"
git branch -M main
git remote add origin https://github.com/Puella-non/repo-consulta.git
git push -u origin main
```
