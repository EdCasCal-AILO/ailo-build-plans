Quiero que construyas esto conmigo. Abajo está el plan completo.

1. Lee todo el plan antes de escribir código. Después dime en pocas líneas qué vas a hacer y hazme solo las preguntas de «Lo que hay que decidir», si las hay. Como máximo tres.
2. Construye las partes en orden, una por una. Al terminar cada una, haz su comprobación y muéstrame el resultado antes de seguir.
3. Sigue las reglas tal como están. No agregues funciones que el plan no pide.
4. Hazlo como una página web sencilla que funcione en el teléfono y en la computadora, con letra grande y botones fáciles de tocar. Si el plan pide otra cosa, sigue el plan. Si solo puedes darme texto, dame los archivos completos y dime cómo abrirlos.
5. Al final haz la prueba del plan y dime con honestidad qué quedó sin hacer o sin comprobar.

---

# Plan: En qué se va tu dinero

## Para qué sirve

Abres el archivo que descargas de tu banco y ves en qué se fue el mes, sin conectar tu cuenta.

## Partes

Van en el orden en que conviene construirlas. Las marcadas como opcionales se pueden quitar.

### Parte 1: Leer el archivo

CSV y Excel para empezar.

Reglas:
- Mira el contenido, no el nombre: algunos bancos llaman .xls a otra cosa.
- Encuentra sola las columnas de fecha, descripción y monto.

Comprobación: Un archivo con cinco renglones de encabezado se lee bien.

### Parte 2: Entender los números

Decide si las fechas son día/mes o mes/día, con qué signo van los decimales y qué salió o entró.

Reglas:
- Lo decide con todos los renglones, no con el primero.
- Si no se puede saber, pregunta una sola cosa, con un ejemplo del archivo.
- Lo que no entiende se muestra aparte y no se suma.

Comprobación: «1.234,56» y «1,234.56» se leen como el mismo número, cada uno en su archivo.

### Parte 3: Tipos de gasto

Comida, casa, transporte y demás, por las palabras de la descripción.

Reglas:
- Se corrige con un toque y lo recuerda para la próxima. Lo que la persona dijo siempre gana.

Comprobación: Se cambia una tienda a «Comida» y todos sus cobros cambian.

### Parte 4: El resumen

Cuánto salió, cuánto entró y en qué se fue, por mes.

Reglas:
- Pasar dinero entre cuentas propias no es gasto ni ingreso.
- Las monedas no se mezclan.

Comprobación: La prueba da 345.50 y 1000.

### Parte 5: Cobros que se repiten

Opcional. Muestra las suscripciones, si alguna subió y lo que quizá se cobró dos veces. Necesita: El resumen.

Comprobación: Un cobro mensual que pasa de 10 a 12 sale marcado.

### Parte 6: Varios archivos

Opcional. Se juntan sin contar dos veces los días que comparten. Necesita: El resumen.

Comprobación: El mismo archivo abierto dos veces da los mismos totales.

### Parte 7: Estados en PDF

Opcional. Lee los que tienen texto, por el lugar de cada letra. Necesita: Leer el archivo.

Reglas:
- Es difícil y cambia en cada banco: déjalo para el final.

Comprobación: Un estado de 3 páginas da la misma suma que dice al final.

### Parte 8: Llevártelo

Opcional. Un Excel o CSV con cada movimiento y su tipo. Necesita: El resumen.

Reglas:
- Un texto que empieza como fórmula se guarda como texto.

Comprobación: El archivo abre y suma lo mismo que la pantalla.

## Lo que siempre se cumple

- El archivo no sale del equipo y nada se conecta al banco.
- Nada se guarda, salvo que la persona lo pida.
- Cada total se puede tocar y enseña los renglones de donde salió.

## Los datos

```
Un movimiento: { dia, texto, centavos, moneda, sentido: "sale" | "entra" | "traspaso", tipo, renglon }
```

## Las pantallas

De arriba abajo, en un teléfono. En una pantalla ancha, lo mismo con más espacio.

### Pantalla 1: Abrir

![Abrir](screens/es-1.svg)

- Título: ¿En qué se va tu dinero?
- Imagen: Suelta el archivo de tu banco
- Botón principal: Elegir el archivo
- Botón secundario: Ver un ejemplo
- Nota pequeña: No se conecta a tu banco.

### Pantalla 2: Una duda

![Una duda](screens/es-2.svg)

- Título: ¿Qué día es 03/04?
- Cita: 03/04 TIENDA 45.50
- Botón principal: 3 de abril
- Botón secundario: 4 de marzo

### Pantalla 3: El mes

![El mes](screens/es-3.svg)

- Título: Salieron 345.50
- Barras con estos valores: 300,45
- Fila: Casa → 300.00
- Fila: Comida → 45.50
- Fila: Entraron → 1,000.00
- Botón secundario: Guardar en Excel

## Casos difíciles

- El pago de la tarjeta de crédito: Cuenta como «Tarjeta» hasta que se abra también el archivo de esa tarjeta.
- Una devolución: Se resta del gasto de su tipo; no es un ingreso.

## La prueba final

Haz esto: Entran 1000, salen 300 de renta y 45.50 de comida, y pasas 200 a tu ahorro.

Debe salir esto: Salieron 345.50, entraron 1000 y los 200 no cuentan.

## Lo que hay que decidir

- ¿De qué banco es tu archivo? Quita los datos personales y pega 5 renglones para probar.

## Fuera de la primera versión

- Conectarse al banco.
- Consejos de inversión.

## Piezas libres que ayudan

- [SheetJS](https://git.sheetjs.com/sheetjs/sheetjs) (Apache-2.0): leer Excel

Este plan se puede usar, cambiar y compartir libremente.
