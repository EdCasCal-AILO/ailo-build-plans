Quiero que construyas esto conmigo. Abajo está el plan completo.

1. Lee todo el plan antes de escribir código. Después dime en pocas líneas qué vas a hacer y hazme solo las preguntas de «Lo que hay que decidir», si las hay. Como máximo tres.
2. Construye las partes en orden, una por una. Al terminar cada una, haz su comprobación y muéstrame el resultado antes de seguir.
3. Sigue las reglas tal como están. No agregues funciones que el plan no pide.
4. Hazlo como una página web sencilla que funcione en el teléfono y en la computadora, con letra grande y botones fáciles de tocar. Si el plan pide otra cosa, sigue el plan. Si solo puedes darme texto, dame los archivos completos y dime cómo abrirlos.
5. Al final haz la prueba del plan y dime con honestidad qué quedó sin hacer o sin comprobar.

---

# Plan: Pasa una grabación a texto

## Para qué sirve

Para convertir una reunión, una clase o una nota de voz en texto con la hora de cada línea, sin subir el audio.

## Partes

Van en el orden en que conviene construirlas. Las marcadas como opcionales se pueden quitar.

### Parte 1: Abrir o grabar

Un archivo de audio o video, o el micrófono ahí mismo.

Reglas:
- El archivo se lee por partes: una hora no cabe de golpe en la memoria.
- Lo grabado se guarda cada 2 segundos, por si la página se cierra.

Comprobación: Se cierra la página mientras graba y lo grabado sigue ahí.

### Parte 2: Escribir lo que se dice

Un modelo abierto escucha en el equipo y el texto sale conforme avanza.

Reglas:
- Corta en las pausas, en trozos de menos de 30 segundos.
- Quita los silencios largos antes de escuchar: ahí el modelo inventa frases.
- Si repite lo mismo muchas veces, corta y vuelve a intentar.

Comprobación: En dos minutos de silencio no escribe nada.

### Parte 3: Corregir oyendo

Cada línea se toca, se oye y se corrige ahí mismo.

Reglas:
- Buscar y cambiar una palabra en todo el texto: los nombres propios suelen salir mal.

Comprobación: Al tocar una línea suena lo que dice.

### Parte 4: Quién habla

Opcional. Los nombres los pone la persona, línea por línea o por tramos. Necesita: Corregir oyendo.

Reglas:
- No adivina quién habla.

Comprobación: Se marca un tramo como «Ana» y sale así en el Word.

### Parte 5: Seguir después

Opcional. El avance y las correcciones se guardan. Necesita: Escribir lo que se dice.

Comprobación: Se cierra a la mitad y sigue desde ahí.

### Parte 6: Guardar el texto

Texto con y sin horas, y Word.

Comprobación: El Word abre con cada línea y su hora.

### Parte 7: Subtítulos

Opcional. Archivos SRT y VTT para un video. Necesita: Corregir oyendo.

Reglas:
- Dos renglones cortos como máximo por subtítulo.

Comprobación: Los subtítulos aparecen a tiempo en un reproductor.

### Parte 8: Acuerdos de la reunión

Opcional. Un mensaje listo para pedirle a tu chat de IA los acuerdos, con la hora de donde salió cada uno. Necesita: Corregir oyendo.

Reglas:
- El texto solo sale del equipo si la persona lo copia.

Comprobación: Cada acuerdo lleva una hora que existe en el texto.

## Lo que siempre se cumple

- El audio no sale del equipo.
- Pide revisar oyendo: con ruido o varias voces se equivoca más.
- Te recuerda pedir permiso a quienes grabas.

## Los datos

```
Una grabación: { id, nombre, dura, idioma, lineas: [{ de, a, texto, quien }], hasta }
```

## Las pantallas

De arriba abajo, en un teléfono. En una pantalla ancha, lo mismo con más espacio.

### Pantalla 1: Empezar

![Empezar](screens/es-1.svg)

- Título: Pasa tu grabación a texto
- Botón principal: Elegir un archivo
- Botón secundario: Grabar ahora
- Opciones para elegir una: Español (elegida), Inglés
- Nota pequeña: La primera vez baja unos 55 MB.

### Pantalla 2: Va saliendo

![Va saliendo](screens/es-2.svg)

- Título: 4 de 10 minutos
- Fila: Buenos días a todos. → 0:03
- Fila: Empezamos con el pedido. → 0:07
- Botón secundario: Pausar

### Pantalla 3: Guardar

![Guardar](screens/es-3.svg)

- Título: Tu texto está listo
- Opciones para elegir una: Texto (elegida), Word, Subtítulos
- Opciones para elegir una: Con horas (elegida), Sin horas
- Botón principal: Guardar
- Botón secundario: Copiar

## Casos difíciles

- Dos personas hablan a la vez: Sale lo de una; la línea se marca para revisarla.
- Un teléfono modesto: Va más lento que el audio: dice cuánto falta y te deja cerrar.

## La prueba final

Haz esto: Una grabación de 10 minutos con dos silencios largos.

Debe salir esto: El texto llega al final, no hay frases inventadas en los silencios y cada línea suena a la hora que dice.

## Lo que hay que decidir

- ¿En qué idioma son tus grabaciones y cuánto duran?

## Fuera de la primera versión

- Reconocer voces por persona.

## Piezas libres que ayudan

- [Whisper (base)](https://github.com/openai/whisper) (MIT): el modelo que escucha
- [ONNX Runtime Web](https://github.com/microsoft/onnxruntime) (MIT): correr el modelo

Este plan se puede usar, cambiar y compartir libremente.
