Quiero que construyas esto conmigo. Abajo está el plan completo.

1. Lee todo el plan antes de escribir código. Después dime en pocas líneas qué vas a hacer y hazme solo las preguntas de «Lo que hay que decidir», si las hay. Como máximo tres.
2. Construye las partes en orden, una por una. Al terminar cada una, haz su comprobación y muéstrame el resultado antes de seguir.
3. Sigue las reglas tal como están. No agregues funciones que el plan no pide.
4. Hazlo como una página web sencilla que funcione en el teléfono y en la computadora, con letra grande y botones fáciles de tocar. Si el plan pide otra cosa, sigue el plan. Si solo puedes darme texto, dame los archivos completos y dime cómo abrirlos.
5. Al final haz la prueba del plan y dime con honestidad qué quedó sin hacer o sin comprobar.

---

# Plan: Entiende una carta oficial

## Para qué sirve

Llega una carta larga de una oficina y no se sabe si pide algo, si hay que pagar o hasta cuándo. Esta herramienta la lee y contesta esas tres cosas con palabras simples, y al lado de cada respuesta pone la frase exacta de la carta.

## Partes

Van en el orden en que conviene construirlas. Las marcadas como opcionales se pueden quitar.

### Parte 1: Abrir la carta

Una foto, un PDF o el texto pegado se vuelven texto que se puede corregir.

Reglas:
- Lo que se leyó con duda sale marcado. Nunca se completa una palabra adivinando.
- La foto queda al lado del texto, para comparar sin salir de la pantalla.
- Antes de seguir, la persona confirma las fechas y los montos que se leyeron.

Comprobación: Una foto de una carta impresa da el texto completo y sus palabras dudosas marcadas.

### Parte 2: Las tres respuestas

Qué dice, qué pide y hasta cuándo, en ese orden. Arriba, una línea: «Te pide algo» o «Solo te avisa».

Reglas:
- La IA solo puede usar la carta. Si algo no está, la respuesta es «La carta no lo dice».
- Cada respuesta trae la frase copiada letra por letra.
- No aconseja si conviene pagar, firmar o reclamar.

Comprobación: La carta de prueba da tres respuestas, cada una con su frase.

### Parte 3: Comprobar cada frase

Un programa, no la IA, busca cada frase dentro de la carta.

Reglas:
- Al comparar se ignoran los espacios y los saltos de línea; las palabras y los números, no.
- Una respuesta sin frase en la carta va aparte, bajo «Sin comprobar». Nunca se mezcla con las demás.
- Al tocar una respuesta se ilumina su frase en la carta.

Comprobación: Si se cambia un número en una frase, esa respuesta pasa a «Sin comprobar».

### Parte 4: El último día

Opcional. Convierte «antes del 16» o «hasta el 16» en un día del calendario. Necesita: Comprobar cada frase.

Reglas:
- «Antes del 16» es el 15. «Hasta el 16» es el 16.
- Un plazo en días («diez días hábiles») no se calcula: se muestra la frase y se pide preguntar en la oficina desde cuándo se cuenta.
- Siempre recuerda revisar que la oficina abra ese día.

Comprobación: «Antes del 16 de abril de 2027» da jueves 15 de abril de 2027.

### Parte 5: Guardar la fecha

Opcional. Un archivo de calendario con el último día y un aviso una semana antes. Necesita: El último día.

Reglas:
- La descripción del evento lleva la frase de la carta.
- También se puede copiar en una línea, porque algunos teléfonos no abren ese archivo.

Comprobación: El archivo abre en un calendario y cae en el día correcto.

### Parte 6: La IA dentro del equipo

Opcional. Un modelo abierto lee la carta sin mandarla a ningún lado. Necesita: Las tres respuestas.

Reglas:
- Se dice cuánto pesa antes de bajarlo y se baja una sola vez.
- Si el equipo no puede, ofrece el otro camino: copiar un mensaje, pegarlo en un chat de IA y traer aquí la respuesta para comprobarla.

Comprobación: Con el internet desconectado, una carta ya abierta se explica igual.

## Lo que siempre se cumple

- Antes de abrir la carta, pide tapar el documento, las cuentas y los códigos si se va a usar un chat de IA.
- Nada se guarda al cerrar, salvo que la persona lo pida.
- No abre enlaces ni códigos de la carta, y no usa sus teléfonos: pide buscar el contacto oficial por otro lado.
- No dice que una carta es verdadera. Una falsa también se puede explicar bien.

## Los datos

```
Una carta: { nombre, texto, dudas, respuestas: [{ pregunta, respuesta, frase, comprobada }], ultimoDia }
```

## Las pantallas

De arriba abajo, en un teléfono. En una pantalla ancha, lo mismo con más espacio.

### Pantalla 1: Abrir la carta

![Abrir la carta](screens/es-1.svg)

- Título: Entiende tu carta
- Imagen: Foto de la carta
- Botón principal: Tomar foto
- Botón secundario: Abrir un PDF
- Botón secundario: Pegar el texto
- Nota pequeña: Lo que abras se queda en tu equipo.

### Pantalla 2: Revisar lo leído

![Revisar lo leído](screens/es-2.svg)

- Título: ¿Se leyó bien?
- Imagen: La carta, con una línea marcada
- Fila destacada: 16 de abril de 2027
- Fila: Mostrador 3 → Bien
- Botón principal: Sí, está bien
- Botón secundario: Corregir

### Pantalla 3: Las respuestas

![Las respuestas](screens/es-3.svg)

- Título: Te pide algo
- Texto: Llevar un comprobante de domicilio al mostrador 3.
- Cita: «Presente un comprobante de domicilio en el mostrador 3»
- Fila destacada: Último día: jueves 15 de abril
- Botón principal: Guardar la fecha
- Botón secundario: Ver la carta

## Casos difíciles

- Letra a mano o un sello encima: Se marca como dudoso y se pide escribirlo.
- Dos fechas límite: Se muestran las dos, cada una con lo que pide.
- La carta está en otro idioma: La respuesta va en el idioma de la persona; la frase queda en el original, con su traducción debajo.

## La prueba final

Haz esto: Carta inventada: «Oficina de Aguas de Valdelirio. Su tarifa reducida vence el 30 de abril de 2027. Para conservarla, presente un comprobante de domicilio en el mostrador 3 antes del 16 de abril de 2027. Esta carta no es un requerimiento de pago.»

Debe salir esto: Debe decir: te pide algo; no hay que pagar; llevar un comprobante al mostrador 3; último día, jueves 15 de abril de 2027.

## Lo que hay que decidir

- ¿Quieres que la IA corra en tu equipo, o prefieres pegar la respuesta de tu chat de IA? Lo segundo se construye mucho más rápido.

## Fuera de la primera versión

- Contestar la carta.
- Calcular días hábiles o festivos.

## Piezas libres que ayudan

- [tesseract.js](https://github.com/naptha/tesseract.js) (Apache-2.0): leer la foto
- [pdf.js](https://github.com/mozilla/pdf.js) (Apache-2.0): leer un PDF
- [Transformers.js](https://github.com/huggingface/transformers.js) (Apache-2.0): correr un modelo en el navegador

Este plan se puede usar, cambiar y compartir libremente.
