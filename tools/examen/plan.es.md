Quiero que construyas esto conmigo. Abajo está el plan completo.

1. Lee todo el plan antes de escribir código. Después dime en pocas líneas qué vas a hacer y hazme solo las preguntas de «Lo que hay que decidir», si las hay. Como máximo tres.
2. Construye las partes en orden, una por una. Al terminar cada una, haz su comprobación y muéstrame el resultado antes de seguir.
3. Sigue las reglas tal como están. No agregues funciones que el plan no pide.
4. Hazlo como una página web sencilla que funcione en el teléfono y en la computadora, con letra grande y botones fáciles de tocar. Si el plan pide otra cosa, sigue el plan. Si solo puedes darme texto, dame los archivos completos y dime cómo abrirlos.
5. Al final haz la prueba del plan y dime con honestidad qué quedó sin hacer o sin comprobar.

---

# Plan: Practica para tu examen

## Para qué sirve

Para estudiar con las preguntas oficiales de un examen, un poco cada día, y llegar con confianza. Sirve para el de ciudadanía o para cualquier otro con una lista de preguntas.

## Partes

Van en el orden en que conviene construirlas. Las marcadas como opcionales se pueden quitar.

### Parte 1: La lista de preguntas

Un archivo con cada pregunta, sus respuestas aceptadas, su tema y de dónde salió.

Reglas:
- Solo la lista oficial. No se inventan preguntas ni respuestas.
- Se anota la fecha en que se revisó y el enlace a la fuente.
- Un programa revisa la lista: preguntas repetidas, sin respuesta o sin fuente.

Comprobación: Una pregunta sin fuente no entra.

### Parte 2: Practicar

Una pregunta a la vez: piensas, ves la respuesta y dices si la sabías.

Comprobación: Diez preguntas se practican en unos minutos, sin crear cuenta.

### Parte 3: Repasar a tiempo

Lo que fallas vuelve en la misma práctica y al día siguiente. Lo que sabes espera 1, 3, 7, 16 y 35 días.

Reglas:
- Al fallar, la pregunta vuelve al principio de la espera.

Comprobación: La que fallaste sale otra vez hoy y una vez mañana.

### Parte 4: Con opciones

Opcional. Cuatro respuestas para elegir. Necesita: La lista de preguntas.

Reglas:
- Las equivocadas son respuestas de otras preguntas, nunca una que también valga para esta.

Comprobación: Ninguna opción equivocada está entre las aceptadas.

### Parte 5: El simulacro

Opcional. Con las reglas del examen de verdad: cuántas preguntan, cuántas hacen falta y cuándo termina. Necesita: La lista de preguntas.

Reglas:
- Las reglas también llevan su fuente y su fecha.

Comprobación: Termina en cuanto ya no se puede aprobar o ya se aprobó, si así es el de verdad.

### Parte 6: Respuestas que cambian

Opcional. Quién ocupa un cargo, tu estado, tu ciudad: dice dónde mirarlo y tú escribes la tuya. Necesita: La lista de preguntas.

Reglas:
- Nunca se escriben de memoria.

Comprobación: Hasta que la escribas, esa pregunta no sale en el simulacro.

### Parte 7: Escuchar la pregunta

Opcional. Con la voz del propio teléfono, para practicar de oído. Necesita: Practicar.

Comprobación: Si el teléfono no tiene una voz en ese idioma, el botón no aparece.

### Parte 8: Tu avance

Cuántas sabes, cuáles tocan hoy y una copia para otro teléfono.

Comprobación: La copia se abre en otro teléfono y se junta sin perder nada.

## Lo que siempre se cumple

- No promete que vayas a aprobar.
- Dice siempre qué versión del examen es y cómo saber si es la tuya.

## Los datos

```
Una pregunta: { id, texto, respuestas: [], tema, fuente, revisada }. El avance: { id, espera, toca }
```

## Las pantallas

De arriba abajo, en un teléfono. En una pantalla ancha, lo mismo con más espacio.

### Pantalla 1: Hoy

![Hoy](screens/es-1.svg)

- Título: Hoy te tocan 10
- Fila: Las sabes → 42 de 128
- Fila: Vuelven mañana → 6
- Botón principal: Empezar
- Botón secundario: Hacer un simulacro

### Pantalla 2: Una pregunta

![Una pregunta](screens/es-2.svg)

- Título: ¿Cuál es la ley suprema del país?
- Texto: Piensa tu respuesta.
- Botón principal: Ver la respuesta
- Botón secundario: Escuchar
- Nota pequeña: 3 de 10

### Pantalla 3: La respuesta

![La respuesta](screens/es-3.svg)

- Título: La Constitución
- Nota pequeña: Lista oficial, pregunta 2
- Botón principal: La sabía
- Botón secundario: No la sabía

## Casos difíciles

- La lista oficial cambia: Cada pregunta conserva su número; se cambia solo lo distinto y el avance sigue.
- Una respuesta dicha con otras palabras: La persona decide si valía; la herramienta no la califica.

## La prueba final

Haz esto: Practica 10 preguntas: falla la primera y acierta las otras 9.

Debe salir esto: La primera sale otra vez en la misma práctica y una vez más mañana. Las otras 9 no salen mañana si ya las habías acertado antes.

## Lo que hay que decidir

- ¿Qué examen es y dónde está su lista oficial?

## Fuera de la primera versión

- Consejo sobre trámites migratorios.

Este plan se puede usar, cambiar y compartir libremente.
