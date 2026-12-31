Quiero que construyas esto conmigo. Abajo está el plan completo.

1. Lee todo el plan antes de escribir código. Después dime en pocas líneas qué vas a hacer y hazme solo las preguntas de «Lo que hay que decidir», si las hay. Como máximo tres.
2. Construye las partes en orden, una por una. Al terminar cada una, haz su comprobación y muéstrame el resultado antes de seguir.
3. Sigue las reglas tal como están. No agregues funciones que el plan no pide.
4. Hazlo como una página web sencilla que funcione en el teléfono y en la computadora, con letra grande y botones fáciles de tocar. Si el plan pide otra cosa, sigue el plan. Si solo puedes darme texto, dame los archivos completos y dime cómo abrirlos.
5. Al final haz la prueba del plan y dime con honestidad qué quedó sin hacer o sin comprobar.

---

# Plan: Aprende paso a paso

## Para qué sirve

Para entender un tema de verdad, una idea a la vez, empezando por lo que todavía no sabes.

## Partes

Van en el orden en que conviene construirlas. Las marcadas como opcionales se pueden quitar.

### Parte 1: El curso en un archivo

Capítulos, ideas, preguntas y el error que hay detrás de cada respuesta equivocada.

Reglas:
- Todo se escribe antes y lo revisa una persona que sabe del tema.
- Empieza con un solo capítulo de cinco ideas.

Comprobación: Un programa revisa que cada respuesta equivocada tenga su explicación.

### Parte 2: Encontrar dónde empezar

Opcional. De 3 a 6 preguntas cortas para saltarte lo que ya sabes. Necesita: El curso en un archivo.

Comprobación: Quien acierta las del capítulo 1 empieza en el 2.

### Parte 3: Una idea a la vez

Primero una pregunta para adivinar, después la explicación, después un caso nuevo.

Reglas:
- La de adivinar nunca cuenta como error.

Comprobación: El caso nuevo no repite el ejemplo de la explicación.

### Parte 4: Arreglar la idea equivocada

Dice qué idea llevó a esa respuesta y la corrige en dos frases.

Reglas:
- Nunca regaña.

Comprobación: Dos respuestas equivocadas distintas reciben dos explicaciones distintas.

### Parte 5: Repasar después

Opcional. Lo que costó vuelve en los días siguientes. Necesita: Arreglar la idea equivocada.

Comprobación: Lo que fallaste hoy sale mañana.

### Parte 6: El mapa

Los capítulos con su número y cuál toca ahora.

Comprobación: Se cierra y al volver sigue en la misma idea.

## Lo que siempre se cumple

- Sin puntos, rachas ni premios.
- El avance queda en el equipo.

## Los datos

```
Una idea: { id, adivina, explica, caso: { pregunta, opciones: [{ texto, vale, error, arreglo }] } }
```

## Las pantallas

De arriba abajo, en un teléfono. En una pantalla ancha, lo mismo con más espacio.

### Pantalla 1: Adivina

![Adivina](screens/es-1.svg)

- Título: Capítulo 1, idea 2
- Texto: ¿Una IA busca en internet cada respuesta?
- Botón secundario: Sí
- Botón secundario: No
- Nota pequeña: Adivinar no cuenta como error.

### Pantalla 2: El arreglo

![El arreglo](screens/es-2.svg)

- Título: Casi
- Texto: Elegiste «Siempre lo sabe». Eso viene de pensar que busca todo.
- Fila destacada: Aprende de textos hasta una fecha. Solo busca si tiene esa herramienta.
- Botón principal: Probar otro caso

## Casos difíciles

- Alguien acierta sin entender: Pregunta qué tan segura está; si dudó, esa idea vuelve al repaso.

## La prueba final

Haz esto: Falla el caso nuevo eligiendo «Siempre lo sabe».

Debe salir esto: Nombra esa idea, la corrige en dos frases y la vuelve a mostrar mañana.

## Lo que hay que decidir

- ¿Qué tema quieres y quién puede revisar que esté bien?

## Fuera de la primera versión

- Explicaciones escritas por una IA en el momento.

Este plan se puede usar, cambiar y compartir libremente.
