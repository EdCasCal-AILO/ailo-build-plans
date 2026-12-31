Quiero que construyas esto conmigo. Abajo está el plan completo.

1. Lee todo el plan antes de escribir código. Después dime en pocas líneas qué vas a hacer y hazme solo las preguntas de «Lo que hay que decidir», si las hay. Como máximo tres.
2. Construye las partes en orden, una por una. Al terminar cada una, haz su comprobación y muéstrame el resultado antes de seguir.
3. Sigue las reglas tal como están. No agregues funciones que el plan no pide.
4. Hazlo como una página web sencilla que funcione en el teléfono y en la computadora, con letra grande y botones fáciles de tocar. Si el plan pide otra cosa, sigue el plan. Si solo puedes darme texto, dame los archivos completos y dime cómo abrirlos.
5. Al final haz la prueba del plan y dime con honestidad qué quedó sin hacer o sin comprobar.

---

# Plan: Pide que borren tus datos

## Para qué sirve

Para escribirles a las empresas que compran y venden datos personales, y saber cuál contestó.

## Partes

Van en el orden en que conviene construirlas. Las marcadas como opcionales se pueden quitar.

### Parte 1: Dónde vives

Una tabla con la ley que aplica, el plazo para contestar y dónde quejarse.

Reglas:
- Cada dato lleva su enlace oficial y la fecha en que se revisó.
- Empieza por un solo país o estado, bien revisado.

Comprobación: Si un lugar no tiene ley revisada, lo avisa y no inventa una.

### Parte 2: La lista de empresas

A quién escribirle, su correo para esto y de dónde salió ese dato.

Reglas:
- La persona quita las que quiera.

Comprobación: Ninguna empresa sale sin su fuente.

### Parte 3: Las cartas

Una por empresa, con el nombre y el correo de la persona y la ley de donde vive.

Reglas:
- Un botón abre cada carta en su correo. La persona la manda.
- Grupos de 20 como máximo.

Comprobación: Ninguna carta pide ni lleva dirección, teléfono o identificación.

### Parte 4: Quién contestó

En qué va cada una y cuándo se cumple su plazo.

Reglas:
- Los plazos se cuentan con fechas del calendario, no con horas.

Comprobación: Una carta de hace 46 días con plazo de 45 sale como vencida.

### Parte 5: Qué contestar

Opcional. Pegas lo que respondieron y te propone una respuesta. Necesita: Quién contestó.

Reglas:
- Si piden una identificación, sugiere seguir por escrito sin mandarla.

Comprobación: La sugerencia siempre se lee y se manda a mano.

## Lo que siempre se cumple

- Nunca manda nada solo ni llena formularios de otras páginas.
- Todo queda en el equipo, con botones para exportar y borrar.
- La tabla de leyes es solo informativa, no es consejo legal.

## Los datos

```
Una solicitud: { empresa, correo, fuente, estado: "por mandar" | "mandada" | "contestó" | "lista", mandadaEl, plazoDias, notas }
```

## Las pantallas

De arriba abajo, en un teléfono. En una pantalla ancha, lo mismo con más espacio.

### Pantalla 1: Las cartas

![Las cartas](screens/es-1.svg)

- Título: Dos cartas listas
- Fila: Datamar → por mandar
- Fila: Nexo Plus → por mandar
- Cita: Pido que borren todos mis datos personales y dejen de venderlos.
- Botón principal: Abrir en mi correo

### Pantalla 2: En qué van

![En qué van](screens/es-2.svg)

- Título: Una contestó
- Fila: Datamar → faltan 12 días
- Fila: Nexo Plus → pide identificación
- Fila destacada: No hace falta mandarla. Pide seguir por escrito.
- Botón principal: Ver la respuesta sugerida

## Casos difíciles

- La empresa solo acepta un formulario web: Muestra el enlace y los datos mínimos; la persona lo llena.

## La prueba final

Haz esto: Dos empresas inventadas, Datamar y Nexo Plus. Nexo Plus pide una identificación.

Debe salir esto: Hay dos cartas con solo nombre y correo, y para Nexo Plus sugiere seguir por escrito sin mandarla.

## Lo que hay que decidir

- ¿En qué país o estado vives? La primera tabla se hace solo para ese lugar.

Este plan se puede usar, cambiar y compartir libremente.
