# Sitio profesional de JIGAINGENIEROS

Sitio estático publicado en GitHub Pages: <https://jigaingenieros.github.io/>

## Editar el contenido

- `index.html` contiene todos los textos, enlaces y secciones.
- `styles.css` contiene colores, tipografía, diseño adaptable y estilos.
- Los cambios en la rama `main` se publican automáticamente mediante GitHub Pages.

## Añadir una nueva investigación

1. Abra `index.html` en GitHub y pulse el icono de lápiz.
2. Busque el bloque `<section class="section research" id="investigacion">`.
3. Copie uno de los bloques `<article class="research-card"> ... </article>`.
4. Cambie la etiqueta, el título y la descripción.
5. Sustituya el texto `Enlace ... por añadir` por un enlace real, por ejemplo:

```html
<a class="text-link" href="https://direccion-de-la-investigacion" target="_blank" rel="noopener noreferrer">Leer investigación</a>
```

6. Pulse **Commit changes**. GitHub Pages publicará la actualización en unos minutos.

No agregue enlaces vacíos (`href="#"`). Hasta contar con una dirección válida, mantenga la etiqueta informativa `pending-link`.
