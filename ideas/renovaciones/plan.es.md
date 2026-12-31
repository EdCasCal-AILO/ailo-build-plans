Quiero que construyas esto conmigo. Abajo está el plan completo.

1. Lee todo el plan antes de escribir código. Después dime en pocas líneas qué vas a hacer y hazme solo las preguntas de «Lo que hay que decidir», si las hay. Como máximo tres.
2. Construye las partes en orden, una por una. Al terminar cada una, haz su comprobación y muéstrame el resultado antes de seguir.
3. Sigue las reglas tal como están. No agregues funciones que el plan no pide.
4. Hazlo como una página web sencilla que funcione en el teléfono y en la computadora, con letra grande y botones fáciles de tocar. Si el plan pide otra cosa, sigue el plan. Si solo puedes darme texto, dame los archivos completos y dime cómo abrirlos.
5. Al final haz la prueba del plan y dime con honestidad qué quedó sin hacer o sin comprobar.

---

# Plan: Que no te cobren por sorpresa

## Para qué sirve

La prueba gratis que se vuelve de pago, el cobro que llega una vez al año, el servicio que ya nadie usa. Anotas cada suscripción una vez y tu propio calendario te avisa unos días antes de cada cobro.

## Partes

Van en el orden en que conviene construirlas. Las marcadas como opcionales se pueden quitar.

### Parte 1: Anotar una suscripción

Nombre, monto, moneda, cada cuánto se cobra y qué día es el próximo cobro.

Reglas:
- Frecuencias: cada semana, cada mes, cada 3 meses, cada 6 meses y cada año.
- El monto se guarda en centavos enteros, para que las sumas salgan exactas.
- Con solo nombre y monto ya se guarda; lo que falta queda marcado.

Comprobación: Una suscripción se anota en menos de 20 segundos.

### Parte 2: El próximo cobro

Calcula por sí sola los cobros que siguen.

Reglas:
- Un cobro del día 31 cae en el último día de los meses cortos y después vuelve al 31.
- Uno anual del 29 de febrero cae en el 28 los años que no lo tienen.
- Cuando un cobro pasa, avanza solo a la fecha siguiente.

Comprobación: Del 31 de enero de 2027 sigue el 28 de febrero y después el 31 de marzo.

### Parte 3: Cuánto pagas

El total al mes y al año, con lo más caro primero.

Reglas:
- Lo anual se divide entre 12; lo semanal se multiplica por 52 y se divide entre 12.
- Se suma primero y se redondea al final, una sola vez.
- Cada moneda lleva su total. No se convierten ni se mezclan.

Comprobación: Las tres de la prueba dan 34.49 al mes y 413.88 al año.

### Parte 4: Las pruebas gratis

Opcional. Marcas hasta cuándo es gratis y cuánto costará después. Necesita: El próximo cobro.

Reglas:
- Van arriba de todo, con los días que quedan.
- El aviso sale con anticipación: 3 días antes como mínimo.
- No entran en lo que ya pagas; se ven aparte: «si la dejas seguir, sumará esto».

Comprobación: Una prueba que termina en 4 días sale primero y dice «4 días».

### Parte 5: Los avisos

Un archivo para tu calendario con cada cobro que se repite y su aviso unos días antes.

Reglas:
- 3 días antes por defecto; se cambia en cada una.
- El título dice qué y cuánto: «Mañana…» no sirve, «Música, 9.99, se cobra el 28» sí.
- Para un cobro del 29, 30 o 31 se escriben los próximos 12 meses uno por uno: una repetición simple se salta los meses cortos.
- Dice claro que, si cambias algo aquí, hay que guardar otra vez en el calendario.

Comprobación: El aviso del cobro del 28 de febrero suena el 25.

### Parte 6: Cómo cancelar

Opcional. Un lugar para el enlace y los pasos de cada servicio, escritos por la persona. Necesita: Anotar una suscripción.

Reglas:
- No inventa enlaces: si no hay, sugiere buscar «cancelar» en los ajustes del servicio.
- Al marcarla como cancelada pide la fecha hasta la que ya está pagada y deja de avisar.

Comprobación: Una cancelada sale del total y queda en «Canceladas».

### Parte 7: Lo que dejaste de pagar

Opcional. Suma lo que costaban al año las que cancelaste. Necesita: Cuánto pagas.

Reglas:
- Es una suma simple desde el día en que cancelaste, no una promesa.

Comprobación: Cancelar la de 14.50 al mes muestra 174.00 al año.

## Lo que siempre se cumple

- No se conecta al banco ni al correo. La persona escribe lo suyo.
- No pide números de tarjeta: basta un apodo, como «la azul».
- Todo queda en el equipo, con botón para guardar una copia y abrirla en otro.

## Los datos

```
Una suscripción: { id, nombre, centavos, moneda, cada: "mes", dia, proximo, gratisHasta, avisoDias, tarjeta, cancelar: { enlace, pasos }, canceladaEl }
```

## Las pantallas

De arriba abajo, en un teléfono. En una pantalla ancha, lo mismo con más espacio.

### Pantalla 1: Tus suscripciones

![Tus suscripciones](screens/es-1.svg)

- Título: 34.49 al mes
- Nota pequeña: 413.88 al año
- Fila destacada: Clases: gratis, quedan 4 días
- Fila: Música, el 28 → 9.99
- Fila: Archivos, 10 mar → 120.00
- Botón principal: Anotar otra

### Pantalla 2: Anotar

![Anotar](screens/es-2.svg)

- Título: Nueva suscripción
- Campo: Nombre → Música
- Campo: Cuánto → 9.99
- Opciones para elegir una: Mes (elegida), Año, Otra
- Campo: Próximo cobro → 28 feb 2027
- Botón principal: Guardar

### Pantalla 3: Los avisos

![Los avisos](screens/es-3.svg)

- Título: Tu calendario te avisa
- Fila: Clases → 2 feb
- Fila: Música → 25 feb
- Fila: Archivos → 7 mar
- Botón principal: Guardar en mi calendario
- Nota pequeña: Si cambias algo, guárdalo otra vez.

## Casos difíciles

- El precio sube: Se cambia desde una fecha y lo de antes queda como estaba.
- La paga otra persona: Una marca de «no la pago yo»: avisa, pero no suma.
- El calendario del teléfono no abre el archivo: Ofrece copiar cada aviso como texto.

## La prueba final

Haz esto: Música: 9.99 al mes, cobro el 31 de enero de 2027. Archivos: 120.00 al año, el 10 de marzo. Clases: gratis hasta el 5 de febrero, después 14.50 al mes. Hoy es 1 de febrero de 2027.

Debe salir esto: Si dejas seguir las tres: 34.49 al mes y 413.88 al año. Sin Clases: 19.99 al mes. Próximo cobro de Música: 28 de febrero, con aviso el 25; el siguiente, 31 de marzo.

## Lo que hay que decidir

- ¿Con cuántos días de anticipación quieres el aviso?

## Fuera de la primera versión

- Leer correos o estados de cuenta.
- Cancelar por la persona.

Este plan se puede usar, cambiar y compartir libremente.
