Quiero que construyas esto conmigo. Abajo está el plan completo.

1. Lee todo el plan antes de escribir código. Después dime en pocas líneas qué vas a hacer y hazme solo las preguntas de «Lo que hay que decidir», si las hay. Como máximo tres.
2. Construye las partes en orden, una por una. Al terminar cada una, haz su comprobación y muéstrame el resultado antes de seguir.
3. Sigue las reglas tal como están. No agregues funciones que el plan no pide.
4. Hazlo como una página web sencilla que funcione en el teléfono y en la computadora, con letra grande y botones fáciles de tocar. Si el plan pide otra cosa, sigue el plan. Si solo puedes darme texto, dame los archivos completos y dime cómo abrirlos.
5. Al final haz la prueba del plan y dime con honestidad qué quedó sin hacer o sin comprobar.

---

# Plan: Quita los nombres de tu hoja

## Para qué sirve

Para preguntarle algo a una IA sobre una hoja de cálculo sin darle los nombres de nadie.

## Partes

Van en el orden en que conviene construirlas. Las marcadas como opcionales se pueden quitar.

### Parte 1: Solo los títulos

Se pegan los títulos de las columnas y lo que se quiere saber. Ninguna fila.

Reglas:
- Si se pega una fila por error, avisa y no sigue.

Comprobación: «Paciente, Teléfono, Fecha» entra; una línea con un teléfono de verdad se rechaza.

### Parte 2: Quizá basta una fórmula

Primero dice si la pregunta se resuelve con una fórmula o una tabla en la misma hoja.

Comprobación: Para «cuánto por servicio cada mes» da la fórmula y termina.

### Parte 3: Qué hacer con cada columna

Quitar, cambiar por un código, agrupar o dejar.

Reglas:
- Las notas libres se quitan: suelen llevar nombres.

Comprobación: Teléfono y Notas fuera, Paciente a código, Fecha a mes.

### Parte 4: Los códigos

Una fórmula pone el mismo código, P-001, a la misma persona.

Reglas:
- Primero se mezclan las filas: el código no debe mostrar el orden de la lista.
- Los códigos se pegan como valores antes de ordenar.
- La clave se queda en otro archivo, con la persona.

Comprobación: Las sumas por persona dan lo mismo con nombre que con código.

### Parte 5: El archivo limpio

Uno nuevo, solo con los valores de las columnas que se quedan.

Reglas:
- Ocultar una columna no la borra: por eso es un archivo nuevo.

Comprobación: Se buscan tres nombres conocidos y no aparece ninguno.

### Parte 6: Que lo haga la página

Opcional. Abre el archivo en el equipo y hace todos los pasos sin fórmulas. Necesita: Los códigos.

Reglas:
- El archivo no sale del equipo.

Comprobación: Da el archivo limpio y la clave por separado.

## Lo que siempre se cumple

- Nunca dice que la hoja es anónima: quitar nombres no alcanza.
- No junta dos nombres parecidos sin preguntar.

## Los datos

```
Una columna: { titulo, que: "quitar" | "codigo" | "agrupar" | "dejar", como }. La clave va aparte: { codigo, nombre }
```

## Las pantallas

De arriba abajo, en un teléfono. En una pantalla ancha, lo mismo con más espacio.

### Pantalla 1: Los títulos

![Los títulos](screens/es-1.svg)

- Título: Pega solo los títulos
- Campo: Títulos → Paciente, Teléfono, Fecha…
- Campo: Quiero saber → cuánto por servicio al mes
- Botón principal: Seguir

### Pantalla 2: Las columnas

![Las columnas](screens/es-2.svg)

- Título: Qué pasa con cada una
- Fila: Teléfono, Notas → quitar
- Fila: Paciente → P-001
- Fila: Fecha → mes
- Fila: Servicio, Monto → dejar
- Botón principal: Ver las fórmulas

## Casos difíciles

- Una edad, un pueblo y una fecha juntos: Pueden identificar a alguien: propone agrupar por rangos.

## La prueba final

Haz esto: Una clínica inventada: Paciente, Teléfono, Fecha, Servicio, Monto, Notas.

Debe salir esto: Quedan código, mes, servicio y monto. Los totales por servicio no cambian y ningún nombre aparece.

## Lo que hay que decidir

- ¿En qué idioma están tus fórmulas (SUMA o SUM)?

Este plan se puede usar, cambiar y compartir libremente.
