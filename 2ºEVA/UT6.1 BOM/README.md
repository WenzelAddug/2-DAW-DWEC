# UT6.1 BOM

Ejemplos del tema 6.1 sobre el **BOM (Browser Object Model)**: los objetos que da el navegador, como `window`, `navigator`, `location` e `history`.

## Ejercicios

| Archivo | Qué hace | Qué se practica |
| --- | --- | --- |
| `Uso-prop-Window-Obj-0.HTML` | Muestra propiedades de la ventana: nombre, si está cerrada, `self`, `top` y `location` | Objeto `window` |
| `Uso-moveTo-Window-Object-0.html` | Abre una ventana nueva y la mueve o cambia de tamaño con las coordenadas del formulario | `window.open()`, `moveTo()` y `resizeTo()` |
| `Uso-prop-Navigator-0.html` | Lista todas las propiedades del objeto `navigator` con un bucle | Objeto `navigator` y bucle `for...in` |
| `determinar-navegador.html` | Detecta si el navegador es Chrome, Firefox o Edge y lo muestra con un `alert` | `navigator.userAgent`, `indexOf()` y `switch` |
| `Uso-prop-Location-0.html` | Escribe en la página las partes de la URL actual | Propiedades de `location` |
| `uso-location-0.html` | Muestra las propiedades de `location` y tiene botones para recargar, asignar y reemplazar la página | `location.reload()`, `assign()` y `replace()` |
| `Uso-replace-Location.html` | Botón que cambia la página actual por otra con `replace` | `location.replace()` |
| `uso-history-0.html` | Botones para ir atrás, adelante, a una posición concreta y añadir entradas al historial | `history.back()`, `forward()`, `go()`, `pushState()` y evento `popstate` |

## Notas

- `Uso-moveTo-Window-Object-0.html` abre una ventana emergente al cargar, así que hay que permitir las ventanas emergentes en el navegador. `moveTo()` y `resizeTo()` solo funcionan sobre ventanas abiertas con `window.open()`.
- `Uso-replace-Location.html` lleva a `Ejemplo-1-Location.html`, que no está en esta carpeta, así que da error al pulsar el botón.
- En `uso-location-0.html`, `replace()` sustituye la página en el historial, así que después no se puede volver atrás, y con `assign()` sí.
- `Uso-prop-Navigator-0.html` y `determinar-navegador.html` conviene probarlos en varios navegadores (Chrome, Firefox, Edge) para comparar los resultados.
- `uso-history-0.html` muestra el evento `popstate` en la consola (F12). `pushState()` cambia la URL sin recargar la página.
- `window.status` ya no hace nada en los navegadores actuales, solo guarda el texto.

## Cómo probarlo

Abre cualquiera de los archivos `.html` en el navegador.
