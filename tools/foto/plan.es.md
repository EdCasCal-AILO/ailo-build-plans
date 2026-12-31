Quiero que construyas esto conmigo. Abajo está el plan completo.

1. Lee todo el plan antes de escribir código. Después dime en pocas líneas qué vas a hacer y hazme solo las preguntas de «Lo que hay que decidir», si las hay. Como máximo tres.
2. Construye las partes en orden, una por una. Al terminar cada una, haz su comprobación y muéstrame el resultado antes de seguir.
3. Sigue las reglas tal como están. No agregues funciones que el plan no pide.
4. Hazlo como una página web sencilla que funcione en el teléfono y en la computadora, con letra grande y botones fáciles de tocar. Si el plan pide otra cosa, sigue el plan. Si solo puedes darme texto, dame los archivos completos y dime cómo abrirlos.
5. Al final haz la prueba del plan y dime con honestidad qué quedó sin hacer o sin comprobar.

---

# Plan: Fotos limpias de lo que vendes

## Para qué sirve

Para quitar el fondo de una foto de producto y dejarla lista para la tienda, sin mandarla a ningún servicio.

## Partes

Van en el orden en que conviene construirlas. Las marcadas como opcionales se pueden quitar.

### Parte 1: Abrir las fotos

Una o varias, con la orientación correcta.

Reglas:
- Se trabaja con una copia de 3200 puntos de largo como máximo, sin ubicación ni fecha.

Comprobación: Una foto de 12 megapíxeles abre sin cerrar la página.

### Parte 2: Quitar el fondo

Un modelo abierto, dentro del navegador, decide qué es producto y qué es fondo.

Reglas:
- Dice cuánto pesa antes de bajarlo y lo guarda para la próxima.
- Calcula el recorte en pequeño y lo aplica a la foto grande.
- Revisa que la licencia del modelo permita usarlo para vender.

Comprobación: El hueco del asa de una taza queda sin fondo.

### Parte 3: Bordes limpios

Opcional. Ajusta el recorte al borde real y quita el color del fondo viejo. Necesita: Quitar el fondo.

Comprobación: Una taza roja sobre madera no deja una orilla café.

### Parte 4: Corregir con el dedo

Borrar y recuperar, con lupa, zoom con dos dedos y deshacer.

Reglas:
- Lo pintado a mano manda siempre sobre el modelo.
- Si el modelo no baja, se corta a mano.

Comprobación: Se borra un pedazo, se deshace y vuelve igual.

### Parte 5: Fondo y sombra

Opcional. Blanco, de color o transparente, con una sombra suave. Necesita: Quitar el fondo.

Comprobación: Con fondo transparente, el PNG no tiene ni un punto blanco alrededor.

### Parte 6: Tamaños para cada tienda

Centra el producto con su margen y guarda varios tamaños de una vez.

Reglas:
- Las medidas de cada tienda cambian: se revisan en su página de ayuda y se anota la fecha.

Comprobación: Sale centrado a 1200 × 1200.

### Parte 7: Tus fotos recientes

Opcional. Se quedan en el equipo por si hay que corregir algo: 24 fotos, 30 días. Necesita: Corregir con el dedo.

Comprobación: Se abre una de ayer y se puede seguir corrigiendo.

## Lo que siempre se cumple

- Las fotos no salen del equipo.
- No cambia el color ni la forma del producto: quien compra tiene que recibir lo que vio.

## Los datos

```
Una foto: { id, original, recorte, pintado, fondo, sombra, margen }
```

## Las pantallas

De arriba abajo, en un teléfono. En una pantalla ancha, lo mismo con más espacio.

### Pantalla 1: Elegir

![Elegir](screens/es-1.svg)

- Título: Fotos limpias
- Imagen: Suelta aquí tu foto
- Botón principal: Elegir fotos
- Nota pequeña: La primera vez baja 34 MB.

### Pantalla 2: Corregir

![Corregir](screens/es-2.svg)

- Título: Revisa los bordes
- Imagen: La taza, sin fondo
- Opciones para elegir una: Borrar, Recuperar (elegida)
- Botón principal: Listo

### Pantalla 3: Guardar

![Guardar](screens/es-3.svg)

- Título: Fondo y tamaño
- Opciones para elegir una: Blanco (elegida), Color, Nada
- Fila: Cuadrada → 1200 × 1200
- Fila: Horizontal → 2700 × 2025
- Botón principal: Guardar las 2

## Casos difíciles

- Vidrio, pelo o joyas brillantes: Es lo más difícil: avisa y lleva directo a corregir a mano.
- El teléfono se queda sin memoria: La siguiente vez usa un tamaño menor.

## La prueba final

Haz esto: Una taza roja con asa sobre una mesa de madera.

Debe salir esto: El hueco del asa queda sin fondo, no hay orilla café y sale centrada a 1200 × 1200.

## Lo que hay que decidir

- ¿En qué tiendas vendes?

## Fuera de la primera versión

- Inventar escenas o fondos con IA.

## Piezas libres que ayudan

- [ONNX Runtime Web](https://github.com/microsoft/onnxruntime) (MIT): correr el modelo
- [IS-Net (DIS)](https://github.com/xuebinqin/DIS) (Apache-2.0): el modelo que recorta

Este plan se puede usar, cambiar y compartir libremente.
