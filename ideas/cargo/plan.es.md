Quiero que construyas esto conmigo. Abajo está el plan completo.

1. Lee todo el plan antes de escribir código. Después dime en pocas líneas qué vas a hacer y hazme solo las preguntas de «Lo que hay que decidir», si las hay. Como máximo tres.
2. Construye las partes en orden, una por una. Al terminar cada una, haz su comprobación y muéstrame el resultado antes de seguir.
3. Sigue las reglas tal como están. No agregues funciones que el plan no pide.
4. Hazlo como una página web sencilla que funcione en el teléfono y en la computadora, con letra grande y botones fáciles de tocar. Si el plan pide otra cosa, sigue el plan. Si solo puedes darme texto, dame los archivos completos y dime cómo abrirlos.
5. Al final haz la prueba del plan y dime con honestidad qué quedó sin hacer o sin comprobar.

---

# Plan: Reclama un cargo que no reconoces

## Para qué sirve

Aparece un cobro que no hiciste. Hay que contarlo por escrito y las pruebas están repartidas entre capturas, correos y recibos. Esta herramienta las pone en orden y hace un solo PDF: la carta, los hechos por fecha y las pruebas numeradas.

## Partes

Van en el orden en que conviene construirlas. Las marcadas como opcionales se pueden quitar.

### Parte 1: Primero, avisa al banco

Lo primero que se ve: llama al número del reverso de tu tarjeta o usa la aplicación oficial, pide que la bloqueen y anota el número de reporte.

Reglas:
- Tres campos: día y hora de la llamada, número de reporte y la fecha límite que dio el banco.
- No muestra plazos por país. Cambian, y uno viejo hace daño.
- Se puede saltar, pero queda un aviso visible hasta que se llene.

Comprobación: Sin número de reporte, el resumen dice «Falta: avisar al banco».

### Parte 2: El cargo

Nombre que aparece, día, monto, moneda y los últimos 4 números de la tarjeta.

Reglas:
- Nunca pide el número completo, la clave ni un código. Si alguien pega 16 números, se queda con los últimos 4.
- Antes de seguir pregunta: ¿alguien en casa lo reconoce?, ¿es una suscripción con otro nombre?
- Una lista corta dice qué pasó: no lo hice, me cobraron dos veces, el monto está mal, no llegó lo que compré, ya lo cancelé.

Comprobación: Si pegas un número completo, se recorta a 4 cifras y el original no se guarda en ningún lado.

### Parte 3: Los hechos, por fecha

Una línea por cada cosa que pasó: día, hora si se sabe, y una frase corta.

Reglas:
- Se ordenan solas. Dos sin hora en el mismo día se acomodan a mano.
- Distingue lo que la persona sabe de lo que cree: «creo que» queda marcado.

Comprobación: Tres hechos escritos en desorden quedan en orden.

### Parte 4: Las pruebas

Capturas, fotos y PDF, cada uno unido a su hecho y con su número.

Reglas:
- Los números empiezan en 1 y siguen el orden de los hechos. Si algo se mueve, cambian en todos lados a la vez.
- Antes de agregar, ofrece tapar datos que el banco no necesita.
- Un hecho sin prueba se queda y lo dice: «sin prueba».

Comprobación: Al mover un hecho al principio, su prueba pasa a ser la 1 en la lista, en la carta y en el PDF.

### Parte 5: La carta

Media página ya escrita con esos datos: qué cargo es, qué pasó, qué pides y qué pruebas van.

Reglas:
- Sale de una plantilla, no de una IA: solo dice lo que la persona escribió.
- Se puede editar completa. Los datos que cambian en otro lado se actualizan aquí, sin borrar lo editado.
- Pide respuesta por escrito y un número de caso. No amenaza ni cita leyes.

Comprobación: La carta de la prueba dice 48.90 y el día 3 de marzo, igual que el cargo.

### Parte 6: Ver si algo no cuadra

Opcional. Compara entre sí los montos y las fechas que escribiste y avisa. Necesita: Las pruebas.

Reglas:
- Avisa de un monto distinto entre el cargo y un hecho, de un hecho anterior al cargo y de una fecha en el futuro.
- Solo avisa: a veces la diferencia es justo el reclamo.

Comprobación: Con 48.90 en el cargo y 49.80 en un hecho, sale el aviso.

### Parte 7: Un solo PDF

Hoja 1, la carta. Hoja 2, los hechos con el número de su prueba. Después, una prueba por hoja, con su número arriba.

Reglas:
- Las hojas dicen «1 de 5».
- Pesa menos de 10 MB, para que pase por correo; si no cabe, reduce el tamaño de las fotos y lo dice.
- Tamaño carta o A4, según el lugar.

Comprobación: Con 3 pruebas sale un PDF de 5 hojas con los números en orden.

### Parte 8: Seguir el caso

Opcional. Qué se mandó, cuándo, qué contestaron y la próxima fecha, con un aviso para el calendario. Necesita: Un solo PDF.

Reglas:
- Cada respuesta del banco es un hecho nuevo, así el siguiente PDF ya la lleva.

Comprobación: Se anota una respuesta y el PDF nuevo la trae en la hoja de hechos.

## Lo que siempre se cumple

- Todo se guarda en el equipo de la persona, con un botón para borrar el caso entero.
- La persona lo envía por el canal oficial de su banco. La herramienta no manda nada.
- No promete que devuelvan el dinero. Promete orden.

## Los datos

```
Un caso: { banco: { llamada, reporte, limite }, cargo: { nombre, dia, monto, moneda, ultimos4, motivo }, hechos: [{ id, dia, hora, texto, seguro, pruebas: [] }], carta }
```

## Las pantallas

De arriba abajo, en un teléfono. En una pantalla ancha, lo mismo con más espacio.

### Pantalla 1: El cargo

![El cargo](screens/es-1.svg)

- Título: ¿Qué cargo es?
- Campo: Nombre → TIENDA XQ 22
- Campo: Día y monto → 3 mar, 48.90
- Opciones para elegir una: No lo hice (elegida), Doble, Otro
- Fila destacada: Falta: avisar al banco
- Botón principal: Seguir

### Pantalla 2: Hechos y pruebas

![Hechos y pruebas](screens/es-2.svg)

- Título: Qué pasó
- Fila: 3 mar · Se hizo el cargo → 1
- Fila: 6 mar · Lo vi en mi cuenta → 2
- Fila: 6 mar · Llamé al banco → 3
- Botón secundario: Agregar un hecho
- Botón principal: Ver la carta

### Pantalla 3: El PDF

![El PDF](screens/es-3.svg)

- Título: Tu reclamo
- Imagen: 5 hojas: carta, hechos y 3 pruebas
- Fila: Pesa → 2.1 MB
- Botón principal: Guardar el PDF
- Botón secundario: Cambiar algo

## Casos difíciles

- El cargo aparece con dos fechas: Se guardan las dos: el día de la compra y el día en que se cobró.
- Otra moneda: Se escribe el monto como sale en la cuenta y, si se sabe, el original al lado.
- Una captura muy larga: Se reparte en varias hojas con el mismo número: 2a, 2b.

## La prueba final

Haz esto: Cargo inventado de 48.90 del 3 de marzo de 2027. Hechos: 6 de marzo, lo vi; 3 de marzo, se hizo el cargo; 6 de marzo a las 17:20, llamé y me dieron el reporte A-1042. Una captura en cada uno.

Debe salir esto: Debe dar 5 hojas: carta, hechos en orden (3, 6 y 6 de marzo) y las pruebas 1, 2 y 3. La carta menciona 48.90 y A-1042.

## Lo que hay que decidir

- ¿Lo usarás solo con cargos del banco, o también con compras que no llegaron?

## Fuera de la primera versión

- Mandar el reclamo o llamar al banco.
- Consejo legal.

## Piezas libres que ayudan

- [pdf-lib](https://github.com/Hopding/pdf-lib) (MIT): armar el PDF

Este plan se puede usar, cambiar y compartir libremente.
