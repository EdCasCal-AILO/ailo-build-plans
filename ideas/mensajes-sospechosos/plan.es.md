Quiero que construyas esto conmigo. Abajo está el plan completo.

1. Lee todo el plan antes de escribir código. Después dime en pocas líneas qué vas a hacer y hazme solo las preguntas de «Lo que hay que decidir», si las hay. Como máximo tres.
2. Construye las partes en orden, una por una. Al terminar cada una, haz su comprobación y muéstrame el resultado antes de seguir.
3. Sigue las reglas tal como están. No agregues funciones que el plan no pide.
4. Hazlo como una página web sencilla que funcione en el teléfono y en la computadora, con letra grande y botones fáciles de tocar. Si el plan pide otra cosa, sigue el plan. Si solo puedes darme texto, dame los archivos completos y dime cómo abrirlos.
5. Al final haz la prueba del plan y dime con honestidad qué quedó sin hacer o sin comprobar.

---

# Plan: Revisa un mensaje sospechoso

## Para qué sirve

Para mirar con calma un mensaje que te apura y pide dinero o un código, antes de contestar.

## Partes

Van en el orden en que conviene construirlas. Las marcadas como opcionales se pueden quitar.

### Parte 1: Recibir el mensaje

Se pega el texto o se elige una captura de pantalla.

Reglas:
- La letra de la captura se lee en el equipo.
- Los enlaces se muestran como texto. No se abren ni se pueden tocar.

Comprobación: Una captura y el mismo texto pegado dan las mismas señales.

### Parte 2: Buscar las señales

Prisa, dinero, códigos, enlaces raros, secreto y «cambié de número».

Reglas:
- Son reglas escritas, en español y en inglés, una por señal. No hace falta un modelo de IA.
- Cada señal muestra las palabras del mensaje que la causaron.

Comprobación: «Mándame el código ahora, no le digas a nadie» marca código, prisa y secreto.

### Parte 3: Qué hacer ahora

Tres pasos cortos: no contestes todavía, llama al número que ya tenías, pregunta la palabra clave.

Reglas:
- También dice lo que no se puede saber, como quién lo mandó de verdad.

Comprobación: Sin ninguna señal, dice «no encontré señales, eso no prueba que sea de verdad».

### Parte 4: Abrirlo desde «Compartir»

Opcional. Instalada en el teléfono, sale en el menú de compartir. Necesita: Recibir el mensaje.

Reglas:
- En iPhone una página web no puede salir ahí: se pega.

Comprobación: En Android, compartes un texto y se abre con ese texto ya pegado.

### Parte 5: De dónde salió una imagen

Opcional. Si la imagen trae sus credenciales de origen, las enseña. Necesita: Recibir el mensaje.

Reglas:
- Si no las trae, dice que no se puede saber. Nunca adivina.

Comprobación: Una imagen sin credenciales no recibe un veredicto.

## Lo que siempre se cumple

- Nunca dice «seguro» ni «falso»: muestra señales y razones.
- El mensaje no se guarda ni sale del equipo. Se borra al terminar o a los 10 minutos.
- Nunca pide la palabra clave de la familia.

## Los datos

```
No guarda nada. Una señal: { tipo, palabras, razon }
```

## Las pantallas

De arriba abajo, en un teléfono. En una pantalla ancha, lo mismo con más espacio.

### Pantalla 1: Pegar

![Pegar](screens/es-1.svg)

- Título: ¿Te llegó algo raro?
- Campo: El mensaje → Hola, soy tu sobrino…
- Botón principal: Revisar
- Botón secundario: Elegir una captura

### Pantalla 2: Las señales

![Las señales](screens/es-2.svg)

- Título: Tres señales fuertes
- Fila: Pide un código → «el código»
- Fila: Te apura → «ahora mismo»
- Fila: Pide secreto → «a nadie»
- Fila destacada: No contestes todavía. Llama al número que ya tenías.
- Botón principal: Terminar y borrar

## Casos difíciles

- Un mensaje real que sí tiene prisa: Las señales salen igual; llamar al número de siempre lo aclara.
- El mensaje trae instrucciones para la IA: Es texto que se revisa, nunca una orden.

## La prueba final

Haz esto: «Hola, soy tu sobrino. Perdí mi teléfono. Mándame el código que te va a llegar, ahora mismo. No le digas a nadie.»

Debe salir esto: Marca que pide un código, que te apura y que pide secreto, y dice qué hacer.

## Fuera de la primera versión

- Notas de voz: agrégalas después con un modelo que escuche en el equipo.

## Piezas libres que ayudan

- [Tesseract.js](https://github.com/naptha/tesseract.js) (Apache-2.0): leer la letra de una captura

Este plan se puede usar, cambiar y compartir libremente.
