Quiero que construyas esto conmigo. Abajo está el plan completo.

1. Lee todo el plan antes de escribir código. Después dime en pocas líneas qué vas a hacer y hazme solo las preguntas de «Lo que hay que decidir», si las hay. Como máximo tres.
2. Construye las partes en orden, una por una. Al terminar cada una, haz su comprobación y muéstrame el resultado antes de seguir.
3. Sigue las reglas tal como están. No agregues funciones que el plan no pide.
4. Hazlo como una página web sencilla que funcione en el teléfono y en la computadora, con letra grande y botones fáciles de tocar. Si el plan pide otra cosa, sigue el plan. Si solo puedes darme texto, dame los archivos completos y dime cómo abrirlos.
5. Al final haz la prueba del plan y dime con honestidad qué quedó sin hacer o sin comprobar.

---

# Plan: Haz una cotización

## Para qué sirve

Para mandar un precio claro y bien presentado en un minuto, desde el teléfono.

## Partes

Van en el orden en que conviene construirlas. Las marcadas como opcionales se pueden quitar.

### Parte 1: La hoja

Se escribe directo sobre la hoja que verá el cliente: tus datos, el cliente, la fecha y los conceptos.

Reglas:
- Cada concepto lleva descripción, cantidad y precio.
- El título se puede cambiar: «Presupuesto», «Oferta».

Comprobación: Lo que se ve al escribir es igual a lo que sale en el PDF.

### Parte 2: Las cuentas

Subtotal, descuento, impuesto y total se calculan solos.

Reglas:
- Todo en centavos enteros. Cada línea se redondea por separado.
- Primero el descuento, después el impuesto sobre lo que queda.
- El impuesto y su nombre los pone la persona. No se sugiere ninguno.

Comprobación: La prueba da 301.29.

### Parte 3: Tu marca

Opcional. Logo, color y datos que se quedan para la próxima. Necesita: La hoja.

Comprobación: La segunda cotización ya trae el logo y los datos.

### Parte 4: Escribirlo de corrido

Opcional. «3 llaves a 120», escrito o dictado, se separa en concepto, cantidad y precio. Necesita: La hoja.

Reglas:
- Lo propone y se acepta con un toque. Un número que puede ser una medida («calibre 12») no se toma como precio.

Comprobación: «3 llaves a 120» da 3 × 120 = 360.

### Parte 5: Recordar precios y clientes

Opcional. Al escribir un concepto o un cliente que ya usaste, aparece con sus datos. Necesita: Las cuentas.

Comprobación: Un concepto repetido trae su último precio.

### Parte 6: Las que ya hiciste

Opcional. Se numeran solas desde la 1. Se copian para otro cliente. Necesita: Las cuentas.

Reglas:
- Una copia lleva número nuevo y sale sin cliente.

Comprobación: Después de la 1 y la 2, la copia es la 3.

### Parte 7: El PDF

Una hoja limpia, con los precios alineados, lista para compartir.

Reglas:
- Una lista larga pasa a otra hoja sin partir un concepto y repite los títulos.
- Antes de guardar dice qué falta, arriba de la hoja.

Comprobación: Con 40 conceptos salen varias hojas y el total queda en la última.

## Lo que siempre se cumple

- Todo se guarda en el navegador, con botón para sacar una copia y otro para borrarlo todo.
- Es una cotización, no una factura, y no lo aparenta.

## Los datos

```
Una cotización: { numero, fecha, vence, cliente, conceptos: [{ texto, milesimas, centavos }], descuento, impuesto: { nombre, porcentaje }, moneda, notas }
```

## Las pantallas

De arriba abajo, en un teléfono. En una pantalla ancha, lo mismo con más espacio.

### Pantalla 1: La hoja

![La hoja](screens/es-1.svg)

- Título: Cotización 1
- Campo: Cliente → Café Luna
- Fila: 3 piezas a 19.99 → 59.97
- Fila: Visita → 250.00
- Botón secundario: Agregar un concepto
- Fila: Total → 301.29
- Botón principal: Ver el PDF

### Pantalla 2: Descuento e impuesto

![Descuento e impuesto](screens/es-2.svg)

- Título: Descuento e impuesto
- Campo: Descuento → 10%
- Campo: Impuesto → 8%
- Fila: Subtotal → 309.97
- Fila: Descuento → 31.00
- Fila: Impuesto → 22.32
- Botón principal: Listo

### Pantalla 3: Lista

![Lista](screens/es-3.svg)

- Título: Lista para enviar
- Imagen: La hoja terminada
- Botón principal: Compartir
- Botón secundario: Guardar el PDF
- Botón secundario: Copiar para otro cliente

## Casos difíciles

- Monedas sin centavos: Cada moneda sabe cuántos decimales lleva.
- Un texto muy largo en un concepto: Baja de renglón; el precio sigue alineado.

## La prueba final

Haz esto: 3 piezas a 19.99 y una visita de 250.00, con 10% de descuento y 8% de impuesto.

Debe salir esto: Subtotal 309.97, descuento 31.00, impuesto 22.32 y total 301.29.

## Lo que hay que decidir

- ¿Qué moneda usas y qué impuesto cobras, si cobras alguno?

## Fuera de la primera versión

- Cobrar en línea o hacer facturas.

## Piezas libres que ayudan

- [pdf-lib](https://github.com/Hopding/pdf-lib) (MIT): armar el PDF

Este plan se puede usar, cambiar y compartir libremente.
