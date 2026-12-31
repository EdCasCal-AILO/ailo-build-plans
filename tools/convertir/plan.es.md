Quiero que construyas esto conmigo. Abajo está el plan completo.

1. Lee todo el plan antes de escribir código. Después dime en pocas líneas qué vas a hacer y hazme solo las preguntas de «Lo que hay que decidir», si las hay. Como máximo tres.
2. Construye las partes en orden, una por una. Al terminar cada una, haz su comprobación y muéstrame el resultado antes de seguir.
3. Sigue las reglas tal como están. No agregues funciones que el plan no pide.
4. Hazlo como una página web sencilla que funcione en el teléfono y en la computadora, con letra grande y botones fáciles de tocar. Si el plan pide otra cosa, sigue el plan. Si solo puedes darme texto, dame los archivos completos y dime cómo abrirlos.
5. Al final haz la prueba del plan y dime con honestidad qué quedó sin hacer o sin comprobar.

---

# Plan: Convierte archivos

## Para qué sirve

Para pasar fotos, documentos, hojas de cálculo, audio y video de un formato a otro, o hacer que pesen menos, sin subirlos.

## Partes

Van en el orden en que conviene construirlas. Las marcadas como opcionales se pueden quitar.

### Parte 1: Elegir los archivos

Uno o varios a la vez, con el botón o soltándolos encima.

Reglas:
- Revisa qué es cada archivo por su contenido, no por su nombre.
- Solo ofrece los formatos que de verdad puede hacer; los tres más pedidos van primero.

Comprobación: Un PNG con nombre «foto.jpg» se reconoce como PNG.

### Parte 2: Fotos

Entre JPG, PNG y WebP, conservando la orientación y el tamaño.

Reglas:
- Un fondo transparente que pasa a JPG queda blanco, no negro.

Comprobación: Una foto tomada de lado sale derecha.

### Parte 3: Fotos a un PDF

Opcional. Varias fotos en un solo PDF, una por hoja y en el orden que se elija. Necesita: Fotos.

Comprobación: Tres fotos dan un PDF de 3 hojas en ese orden.

### Parte 4: Que pese menos

Opcional. Se elige un tope (25, 10, 5, 2 o 1 MB) y busca la mejor calidad que cabe. Necesita: Fotos.

Reglas:
- Si no cabe, lo dice y da el más ligero.
- Si el resultado pesa más, entrega el original.

Comprobación: Se ve cuánto pesaba antes y cuánto pesa después.

### Parte 5: Documentos a PDF

Opcional. Word, texto y parecidos salen como se ven en el papel. Necesita: Elegir los archivos.

Reglas:
- Es la parte más larga de construir. Empieza por Word (.docx) con texto, listas, tablas e imágenes.
- Si algo no se puede copiar igual, lo avisa.

Comprobación: Una carta de Word de 2 hojas sale en 2 hojas, con sus listas y su tabla.

### Parte 6: Hojas de cálculo

Opcional. De Excel a CSV y al revés, y a PDF. Necesita: Elegir los archivos.

Reglas:
- Las fechas y los ceros a la izquierda («007») no se pierden.

Comprobación: Una hoja con «007» lo conserva al ir y volver.

### Parte 7: Audio y video

Opcional. Sacar el audio de un video y pasar entre los formatos que el navegador sabe hacer. Necesita: Elegir los archivos.

Reglas:
- Antes de empezar dice cuánto puede tardar y deja cancelar.

Comprobación: Un video de 1 minuto da su audio con la misma duración.

### Parte 8: Ver y guardar

Puedes ver cada resultado antes de guardarlo, con el nombre del original.

Reglas:
- Varios archivos se guardan juntos en un .zip.
- Si uno falla, dice cuál y por qué, y sigue con los demás.

Comprobación: Con un archivo dañado entre tres, los otros dos salen bien.

## Lo que siempre se cumple

- Los archivos no salen del equipo.
- La pantalla no se traba: lo pesado corre aparte y se ve el avance.
- Nunca cambia solo la terminación del nombre.

## Los datos

```
No guarda nada. Mientras está abierto: { archivo, tipo, destino, estado, antes, despues }
```

## Las pantallas

De arriba abajo, en un teléfono. En una pantalla ancha, lo mismo con más espacio.

### Pantalla 1: Elegir

![Elegir](screens/es-1.svg)

- Título: Convierte tus archivos
- Imagen: Suelta aquí tus archivos
- Botón principal: Elegir archivos
- Nota pequeña: Se quedan en tu equipo.

### Pantalla 2: A qué formato

![A qué formato](screens/es-2.svg)

- Título: 3 fotos
- Opciones para elegir una: JPG (elegida), PNG, PDF
- Opciones para elegir una: Igual (elegida), 5 MB, 1 MB
- Botón principal: Convertir

### Pantalla 3: Listas

![Listas](screens/es-3.svg)

- Título: Listas
- Fila: playa.jpg → 4.1 a 0.9 MB
- Fila: mesa.jpg → 3.2 a 0.8 MB
- Fila destacada: firma.png: está dañada
- Botón principal: Guardar todo

## Casos difíciles

- Fotos HEIC de un iPhone: Depende de lo que sepa leer el navegador; si no puede, lo dice antes de empezar.
- Un archivo enorme: Se procesa por partes y se puede cancelar.

## La prueba final

Haz esto: Convierte a JPG tres fotos, una tomada de lado y otra con fondo transparente.

Debe salir esto: Las tres se abren, están derechas, el fondo transparente quedó blanco y se ve el peso de antes y el de después.

## Lo que hay que decidir

- ¿Qué dos formatos usas de verdad? Con solo esos, la herramienta es mucho más fácil de hacer.

## Fuera de la primera versión

- Convertir por enlace o desde la nube.

## Piezas libres que ayudan

- [pdf-lib](https://github.com/Hopding/pdf-lib) (MIT): armar los PDF
- [pdf.js](https://github.com/mozilla/pdf.js) (Apache-2.0): leer los PDF

Este plan se puede usar, cambiar y compartir libremente.
