Quiero que construyas esto conmigo. Abajo está el plan completo.

1. Lee todo el plan antes de escribir código. Después dime en pocas líneas qué vas a hacer y hazme solo las preguntas de «Lo que hay que decidir», si las hay. Como máximo tres.
2. Construye las partes en orden, una por una. Al terminar cada una, haz su comprobación y muéstrame el resultado antes de seguir.
3. Sigue las reglas tal como están. No agregues funciones que el plan no pide.
4. Hazlo como una página web sencilla que funcione en el teléfono y en la computadora, con letra grande y botones fáciles de tocar. Si el plan pide otra cosa, sigue el plan. Si solo puedes darme texto, dame los archivos completos y dime cómo abrirlos.
5. Al final haz la prueba del plan y dime con honestidad qué quedó sin hacer o sin comprobar.

---

# Plan: Aprende jugando

## Para qué sirve

Para aprender un tema con un juego donde para ganar hay que entenderlo.

## Partes

Van en el orden en que conviene construirlas. Las marcadas como opcionales se pueden quitar.

### Parte 1: El tema y para quién

Una frase: qué se aprende y quién juega.

Reglas:
- Un solo concepto por juego.

Comprobación: «Interés compuesto, para alguien que empieza, en el teléfono.»

### Parte 2: Las reglas que enseñan

De 3 a 5 reglas del tema que deciden quién gana, cada una con su fuente.

Reglas:
- Una regla sin fuente no entra.
- Si se puede ganar sin entender el tema, las reglas están mal.

Comprobación: Dos estrategias se comparan con números: gana la que entiende el tema.

### Parte 3: El juego

Una pantalla, rondas cortas y decisiones con efecto a la vista.

Reglas:
- Se entiende jugando: nada de explicaciones largas.
- Nada importante depende solo del color.

Comprobación: La primera decisión llega en menos de 20 segundos.

### Parte 4: Al terminar

Muestra qué decisión cambió el resultado y por qué.

Comprobación: Nombra la ronda exacta.

### Parte 5: Probarlo con personas

Dos o tres personas juegan sin ayuda, y se arregla lo que no entendieron.

Reglas:
- Mira sin explicar: si hay que explicar, el juego no está listo.

Comprobación: Cada una dice con sus palabras qué aprendió.

### Parte 6: Preguntas después

Opcional. Tres preguntas opcionales sobre el tema, ya fuera del juego. Necesita: Al terminar.

Comprobación: Se responden sin volver a jugar.

## Lo que siempre se cumple

- El juego es una carpeta que abre en cualquier navegador, sin internet.
- No se publica solo.

## Los datos

```
Una partida: { ronda, semillas, decisiones: [{ ronda, plantar, gastar }] }
```

## Las pantallas

De arriba abajo, en un teléfono. En una pantalla ancha, lo mismo con más espacio.

### Pantalla 1: Una ronda

![Una ronda](screens/es-1.svg)

- Título: Ronda 3 de 6
- Barras con estos valores: 10,11,12.1
- Fila: Tus semillas → 12.1
- Texto: ¿Las guardas o gastas la mitad?
- Botón principal: Guardar
- Botón secundario: Gastar

### Pantalla 2: El final

![El final](screens/es-2.svg)

- Título: Terminaste con 16.1
- Barras con estos valores: 10,11,12.1,13.3,14.6,16.1
- Fila destacada: Guardar en la ronda 3 fue lo que más sumó.
- Botón principal: Jugar otra vez

## Casos difíciles

- Alguien gana al azar: Se juega 100 veces con decisiones al azar; si así se gana seguido, se cambian las reglas.

## La prueba final

Haz esto: Diez semillas que crecen un décimo cada ronda, guardadas cinco rondas.

Debe salir esto: Terminan en 16.1. Gastar la mitad en la ronda 3 deja menos.

## Lo que hay que decidir

- ¿Qué quieres que se aprenda, y quién lo va a jugar primero?

Este plan se puede usar, cambiar y compartir libremente.
