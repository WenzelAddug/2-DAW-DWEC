# UT7.1 Presentando el DOM

Introducción al **DOM (Document Object Model)**: cómo ve el navegador la página como un árbol de nodos.

## Introducción

| Archivo | Qué hace | Qué se practica |
| --- | --- | --- |
| `Introducción-al-DOM(2ºDAW).pdf` | Tema de introducción al DOM | |
| `arbol-DOM-V1.html` | Al pulsar el botón escribe en un `textarea` el árbol de nodos de la página | `childNodes`, `nodeType`, `nodeName` y función recursiva |
| `arbol-dom-V2.html` | Lo mismo, con todo el código en pocas líneas | Igual que la V1 |
| `arbol-DOM-v0-17-ene-24.html` | Lo mismo, con el script al final del `body` | Igual que la V1 |
| `arbol-DOM-v1-17-ene-24.html` | Lo mismo, versión compacta con el script al final | Igual que la V1 |

## Estudio del DOM

| Archivo | Qué hace | Qué se practica |
| --- | --- | --- |
| `Estudio del modelo del DOM.pdf` | Tema del modelo de objetos del DOM | |
| `0 Apoyo Teoría Propiedades Genéricas Style.html` | Cambia el color de un párrafo con una clase o con `style` | `className` y `style` |
| `1 Apoyo Teoría Object Element.html` | Pone una clase a un párrafo y la lee | `setAttribute()`, `hasAttribute()` y `getAttribute()` |
| `2 Apoyo Teoría NamedNodeMap.html` | Crea un atributo y lista todos los atributos del párrafo | `createAttribute()`, `attributes` y `setNamedItem()` |
| `uso-readystate.html` | Muestra el estado de carga del documento | `document.readyState` |
| `Ejercicio-2-de-DOM.doc` | Enunciado del ejercicio 2 | |
| `solución-a-ajercicio2.html` | Muestra el `src` de una imagen de la página | `getElementsByTagName()` |

## Batería

| Archivo | Qué es |
| --- | --- |
| `Bateria-de-ejercicios.docx` | Ejercicios del DOM, empezando por el uso de `attributes` |

## Notas

- `solución-a-ajercicio2.html` usa `imagen1.jpeg` e `imagen2.jpeg`, que no están en la carpeta, así que las imágenes no se ven. Además el botón dice "primera imagen" pero muestra la segunda (`[1]`).
