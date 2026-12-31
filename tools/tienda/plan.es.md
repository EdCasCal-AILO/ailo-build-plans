Quiero que construyas esto conmigo. Abajo está el plan completo.

1. Lee todo el plan antes de escribir código. Después dime en pocas líneas qué vas a hacer y hazme solo las preguntas de «Lo que hay que decidir», si las hay. Como máximo tres.
2. Construye las partes en orden, una por una. Al terminar cada una, haz su comprobación y muéstrame el resultado antes de seguir.
3. Sigue las reglas tal como están. No agregues funciones que el plan no pide.
4. Hazlo como una página web sencilla que funcione en el teléfono y en la computadora, con letra grande y botones fáciles de tocar. Si el plan pide otra cosa, sigue el plan. Si solo puedes darme texto, dame los archivos completos y dime cómo abrirlos.
5. Al final haz la prueba del plan y dime con honestidad qué quedó sin hacer o sin comprobar.

---

# Plan: Ventas y deudas de tu negocio

## Para qué sirve

Para saber cuánto vendiste, cuánto gastaste y quién te debe, sin libreta ni hojas de cálculo.

## Partes

Van en el orden en que conviene construirlas. Las marcadas como opcionales se pueden quitar.

### Parte 1: Anotar una venta

Producto y monto en dos toques, o solo el monto.

Reglas:
- Cada anotación lleva el día en que se hizo; cambiar de huso horario no la mueve.
- Se guarda al instante, aunque se cierre la página justo después.
- Montos en centavos enteros.

Comprobación: Se anota una venta, se cierra la página y al abrir sigue ahí.

### Parte 2: Lo fiado

Una venta se marca como fiada con un nombre, y los pagos se anotan aparte.

Reglas:
- Un pago no es otra venta: solo baja la deuda.
- No se guarda el saldo: se calcula de lo anotado, así nunca se descuadra.

Comprobación: La prueba da 75 vendidos y 20 que te deben.

### Parte 3: Los gastos

Opcional. Mercancía, renta, lo que sea, con su fecha. Necesita: Anotar una venta.

Comprobación: Un gasto de 12 baja lo que quedó del día, no lo vendido.

### Parte 4: Hoy, la semana y el mes

Vendido, gastado, lo que queda y lo que te deben.

Reglas:
- Quien cierra tarde elige a qué hora termina su día.

Comprobación: Una venta a la 1:00 cuenta para ayer si el día termina a las 3:00.

### Parte 5: Tus productos

Opcional. Aprende los precios de lo que vendes y, si quieres, cuántos quedan. Necesita: Anotar una venta.

Comprobación: Al vender 2 de 10, quedan 8.

### Parte 6: Corregir

Cualquier anotación se cambia o se deshace.

Comprobación: Se borra una venta y el total del día baja lo mismo.

### Parte 7: Recordar una deuda

Opcional. Un mensaje amable con el monto, que la persona manda por su chat. Necesita: Lo fiado.

Reglas:
- La herramienta no manda nada sola.

Comprobación: El mensaje dice 20, igual que la cuenta.

### Parte 8: Copia y Excel

Un archivo con todo para otro teléfono, y una hoja para el contador.

Reglas:
- Al abrir la copia, se junta con lo que haya; no lo reemplaza.
- Recuerda hacer una copia cada semana.

Comprobación: Se abre la misma copia dos veces y nada se duplica.

## Lo que siempre se cumple

- Funciona sin internet.
- Si el equipo no tiene espacio, avisa y no finge que guardó.
- No habla de impuestos ni de contabilidad.

## Los datos

```
Una anotación: { id, tipo: "venta" | "pago" | "gasto", dia, centavos, producto, cantidad, persona, cambiadoEl, borrado }
```

## Las pantallas

De arriba abajo, en un teléfono. En una pantalla ancha, lo mismo con más espacio.

### Pantalla 1: Hoy

![Hoy](screens/es-1.svg)

- Título: Vendido hoy: 75
- Fila: Te deben → 20
- Opciones para elegir una: Café 15 (elegida), Pan 10, Otro
- Campo: Monto → 30
- Opciones para elegir una: Pagado, Fiado (elegida)
- Botón principal: Anotar

### Pantalla 2: Quién te debe

![Quién te debe](screens/es-2.svg)

- Título: Te deben 20
- Fila: Marta → 20
- Nota pequeña: Compró 30, pagó 10.
- Botón principal: Anotar un pago
- Botón secundario: Mandar un recordatorio

### Pantalla 3: El mes

![El mes](screens/es-3.svg)

- Título: Enero
- Barras con estos valores: 40,65,30,80,55,75
- Fila: Vendido → 1,840
- Fila: Gastado → 620
- Fila: Queda → 1,220
- Botón secundario: Guardar una copia

## Casos difíciles

- Dos pestañas abiertas: Se avisan entre ellas y gana el cambio más nuevo.
- Algo borrado vuelve desde una copia vieja: Lo borrado deja una marca, para que no regrese.

## La prueba final

Haz esto: Vende 45 pagados y 30 fiados a Marta. Después Marta paga 10.

Debe salir esto: Vendido hoy 75. Te deben 20. En caja entraron 55.

## Lo que hay que decidir

- ¿Qué moneda usas y a qué hora cierras?

## Fuera de la primera versión

- Varios vendedores en teléfonos distintos a la vez.
- Cobrar con tarjeta.

Este plan se puede usar, cambiar y compartir libremente.
