Quiero que construyas esto conmigo. Abajo está el plan completo.

1. Lee todo el plan antes de escribir código. Después dime en pocas líneas qué vas a hacer y hazme solo las preguntas de «Lo que hay que decidir», si las hay. Como máximo tres.
2. Construye las partes en orden, una por una. Al terminar cada una, haz su comprobación y muéstrame el resultado antes de seguir.
3. Sigue las reglas tal como están. No agregues funciones que el plan no pide.
4. Hazlo como una página web sencilla que funcione en el teléfono y en la computadora, con letra grande y botones fáciles de tocar. Si el plan pide otra cosa, sigue el plan. Si solo puedes darme texto, dame los archivos completos y dime cómo abrirlos.
5. Al final haz la prueba del plan y dime con honestidad qué quedó sin hacer o sin comprobar.

---

# Plan: Tapa tus datos antes de compartir

## Para qué sirve

Mandas un recibo o un estado de cuenta y ahí van tu número, tu dirección o una cara. Pintar una raya encima no siempre sirve: el texto puede seguir debajo. Esta herramienta hace una copia nueva donde lo tapado ya no existe.

## Partes

Van en el orden en que conviene construirlas. Las marcadas como opcionales se pueden quitar.

### Parte 1: Abrir el archivo

Un PDF, una foto o una captura, con todas sus páginas a la vista.

Reglas:
- Si el PDF tiene contraseña, la pide y no la guarda.
- El original nunca se cambia.
- Varios archivos a la vez se juntan en el orden en que llegan. Tope: 200 páginas.
- Si hay algo tapado sin guardar, avisa antes de salir: aquí no queda nada guardado.

Comprobación: Un PDF de 20 páginas abre y se recorre sin trabarse.

### Parte 2: Tapar con el dedo

Arrastrar crea un rectángulo negro. Se mueve, se estira y se quita.

Reglas:
- Tocar una palabra la tapa entera, con un poco de margen: que no asome ninguna letra. En una foto o donde no hay palabra, dice que arrastres.
- Negro sólido siempre. Lo borroso o lo pixelado a veces se puede recuperar.
- En «Tapar», un dedo dibuja y dos mueven y acercan la página. En «Mover», un dedo mueve la página, no la caja.
- Una caja se toca para elegirla: se arrastra, se estira por las esquinas o se quita. Hay deshacer y rehacer.
- También con el teclado: Enter pone una caja, las flechas la mueven y Suprimir la quita.

Comprobación: Se tapa una palabra en una página girada y queda en su sitio.

### Parte 3: Buscar y tapar en todas

Opcional. Escribes un nombre o un número y se tapa en todas las páginas. Necesita: Tapar con el dedo.

Reglas:
- Ignora mayúsculas, acentos, espacios y guiones: «4417 2210» también encuentra «4417-2210».
- Ignorar espacios da resultados falsos: «ana» sale en «pan amor». Un nombre que cruza un espacio solo cuenta si empieza al principio de una palabra y termina al final de otra.
- Dice cuántos lugares hay y muestra cada uno, en la página y en una lista, con las palabras de al lado. Se puede dejar alguno fuera.
- Una biblioteca de PDF da el ancho del renglón, no el de cada letra. Para tapar justo «4417», recorre las instrucciones de dibujo y suma el ancho de cada letra. Lo escrito en formularios también cuenta.
- Un número cortado entre dos renglones lleva una caja en cada uno.
- En una foto o una página escaneada no hay texto que buscar: lo dice, y se tapa a mano.

Comprobación: Un número que sale en dos páginas queda tapado en las dos.

### Parte 4: Sugerir qué tapar

Opcional. Propone correos, teléfonos, números largos y códigos QR. Necesita: Buscar y tapar en todas.

Reglas:
- Solo propone. La persona acepta cada uno.
- Nunca dice «ya está todo»: dice «revisa cada página».
- Las cuentas van primero, luego correos, teléfonos y códigos. Lo que se repite sale una vez e indica en cuántos lugares aparece.
- Un número largo tiene 6 cifras o más. Fechas, años e importes no cuentan.
- No todos los navegadores traen un lector de QR. Basta con encontrar sus tres cuadros de las esquinas: no hace falta leerlo.

Comprobación: En la hoja de prueba propone el correo y la cuenta, y no tapa nada solo.

### Parte 5: Quitarlo de verdad

Cada página se vuelve a dibujar como imagen, con lo negro ya pintado, y con esas imágenes se arma un archivo nuevo.

Reglas:
- Todas las páginas pasan por ahí, también las que no se tocaron: un PDF puede llevar el mismo texto escondido en otra parte.
- El negro se pinta en puntos enteros, siempre hacia afuera, antes de guardar la imagen. Medio punto deja ver el borde de una letra.
- El archivo nuevo no lleva autor, fecha, ubicación, comentarios, adjuntos ni campos de formulario. Las bibliotecas de PDF ponen su nombre y la fecha por su cuenta: hay que desactivar eso.
- Avisa antes de guardar: en la copia ya no se puede seleccionar el texto.

Comprobación: En el PDF nuevo, buscar o copiar el número tapado no da nada.

### Parte 6: Comprobarlo antes de guardar

La herramienta abre su propia copia y revisa que lo tapado ya no esté.

Reglas:
- Buscar el texto no basta: en una copia de imágenes nunca aparece. Comprueba también que cada caja sea negra en la copia, y que no haya texto, notas ni datos del documento.
- Si encuentra algo, no deja guardar y dice en qué página.
- Si un número o un correo tapado todavía se ve en otra página, o quedó tapado a medias, lo dice y ofrece taparlo ahí.
- Pide mirar cada página una vez, porque lo que no se tapó sigue ahí.

Comprobación: Se quita a propósito el paso anterior y la herramienta se niega a guardar.

### Parte 7: Guardar o compartir

Una copia nueva, en PDF o imagen, con el botón de compartir del teléfono.

Reglas:
- El nombre del archivo es nuevo («documento-tapado»): el original a veces lleva el nombre de la persona.
- Las páginas salen nítidas al imprimir: 200 puntos por pulgada.
- El formato inicial es PDF; si solo hay fotos, es imagen. Si se guardan varias páginas como imagen, sale un archivo por página en un .zip.
- Las fotos conservan su tamaño, hasta 3600 puntos de largo.

Comprobación: La copia abre en otro programa y se lee bien impresa.

## Lo que siempre se cumple

- Nada se sube. Lo abierto se olvida al cerrar.
- Las palabras exactas: «lo que tapaste ya no está en esta copia». Nunca «tu documento es anónimo».

## Los datos

```
Un trabajo: { paginas: [{ ancho, alto, giro, tapados: [{ x, y, ancho, alto }] }] }, con las medidas de 0 a 1 sobre la página que se ve
```

## Las pantallas

De arriba abajo, en un teléfono. En una pantalla ancha, lo mismo con más espacio.

### Pantalla 1: Tapar

![Tapar](screens/es-1.svg)

- Título: Página 1 de 2
- Imagen: Estado de cuenta con dos barras negras
- Opciones para elegir una: Tapar (elegida), Mover, Buscar
- Nota pequeña: Arrastra sobre lo que quieres tapar. Con dos dedos mueves la página.
- Botón principal: Listo

### Pantalla 2: Buscar

![Buscar](screens/es-2.svg)

- Título: Tapar en todas las páginas
- Campo: Buscar → 4417 2210
- Fila: Página 1: Cuenta 4417-2210 → tapar
- Fila: Página 2: Cuenta 4417-2210 → tapar
- Botón principal: Tapar los 2

### Pantalla 3: Antes de guardar

![Antes de guardar](screens/es-3.svg)

- Título: Lo que tapaste ya no está en esta copia
- Fila: Buscamos «4417 2210» → nada
- Texto: Mira cada página una vez. Lo que no tapaste sigue ahí.
- Botón principal: Guardar la copia
- Botón secundario: Seguir tapando

## Casos difíciles

- Una cara en una foto: Se tapa a mano. No hace falta reconocer caras.
- Un reflejo, una placa o una pantalla al fondo: Un recordatorio corto en la revisión: «mira también el fondo».
- Un PDF que su autor protegió contra cambios: Si abre, se puede tapar: la copia es un archivo nuevo. Si pide contraseña, hay que saberla.
- Un PDF muy largo: Va página por página, mostrando el avance, para no llenar la memoria del teléfono.

## La prueba final

Haz esto: Un PDF inventado de 2 páginas con «Cuenta 4417-2210» en las dos y un correo en la primera. Tapa la cuenta con el buscador y guarda.

Debe salir esto: Debe tapar 2 lugares. En la copia, buscar 4417 no encuentra nada; el correo, que no se tapó, se sigue viendo.

## Lo que hay que decidir

- ¿Qué tapas más seguido? Si es algo fijo, como tu nombre o tu dirección, puede salir siempre en las sugerencias. Si es para mucha gente, deja el orden de arriba.

## Fuera de la primera versión

- Dejar texto que se pueda seleccionar en la copia.
- Tapar datos en video o audio.

## Piezas libres que ayudan

- [pdf.js](https://github.com/mozilla/pdf.js) (Apache-2.0): mostrar las páginas y encontrar el texto
- [pdf-lib](https://github.com/Hopding/pdf-lib) (MIT): crear el PDF nuevo

Este plan se puede usar, cambiar y compartir libremente.
