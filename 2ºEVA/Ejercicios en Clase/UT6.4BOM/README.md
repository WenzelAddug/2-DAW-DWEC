# UT6.4 BOM - Temporizadores (Timers)

Ejemplos y ejercicios del tema 6.4 sobre los **temporizadores** del objeto `window`: `setTimeout()`, `setInterval()`, `clearTimeout()` y `clearInterval()`.

El tema completo está en `UT6-IV-BOM-Timers.pdf`.

## Ejemplos de soporte teórico

| Archivo | Qué hace | Qué se practica |
| --- | --- | --- |
| `Ej-0-setTimeout.html` | Un botón muestra un `alert` a los 5 segundos y otro lo cancela antes | `setTimeout()` y `clearTimeout()` |
| `Ej-0-setInterval.html` | Escribe dos parámetros en la consola cada medio segundo hasta pulsar Cancelar | `setInterval()` con parámetros y `clearInterval()` |
| `uso-setinterval1.html` | Hace parpadear el texto entre rojo y azul hasta pulsar Parar | `setInterval()`, `clearInterval()` y `style.color` |
| `usando-timeout-0.html` | Saluda por su nombre al usuario a los 5 segundos, con opción de cancelar | `setTimeout()` pasando un parámetro y `clearTimeout()` |
| `uso-setTimeout-0-con-parámetros.html` | Saluda al usuario a los 3 segundos con el nombre escrito | `setTimeout()` con parámetros |
| `uso-setTimeout-saludo.html` | Al cargar la página escribe un saludo en el `textarea` a los 2 segundos | `setTimeout()` en `onload` y `clearTimeout()` |

## Ejercicios propuestos

| Archivo | Qué hace | Qué se practica |
| --- | --- | --- |
| `cuanta-atras-de-20.html` | Cuenta atrás de 20 a 0 en una caja de texto, un número por segundo | `setInterval()` y `clearInterval()` |
| `uso-setTimeout-y-location.html` | Avisa de que la web está en obras y a los 5 segundos redirige a la web del instituto | `setTimeout()` junto con `location` |
| `relojTemp-v-solo-html2.html` | Diseño de un reloj con horas, minutos y segundos | Solo HTML y CSS (falta la parte de JavaScript) |

## Notas

- `relojTemp-v-solo-html2.html` es solo la parte visual: todavía no tiene el `setInterval()` que actualiza la hora.
- `Ej-0-setInterval.html` escribe en la consola, así que hay que abrirla con F12 para ver el resultado.
- `setTimeout()` ejecuta la función una sola vez y `setInterval()` la repite hasta que se cancela.

## Cómo probarlo

Abre cualquiera de los archivos `.html` en el navegador.
