Quiero que construyas esto conmigo. Abajo está el plan completo.

1. Lee todo el plan antes de escribir código. Después dime en pocas líneas qué vas a hacer y hazme solo las preguntas de «Lo que hay que decidir», si las hay. Como máximo tres.
2. Construye las partes en orden, una por una. Al terminar cada una, haz su comprobación y muéstrame el resultado antes de seguir.
3. Sigue las reglas tal como están. No agregues funciones que el plan no pide.
4. Hazlo como una página web sencilla que funcione en el teléfono y en la computadora, con letra grande y botones fáciles de tocar. Si el plan pide otra cosa, sigue el plan. Si solo puedes darme texto, dame los archivos completos y dime cómo abrirlos.
5. Al final haz la prueba del plan y dime con honestidad qué quedó sin hacer o sin comprobar.

---

# Plan: Escanea tus papeles

## Para qué sirve

Para convertir fotos de papeles en un solo PDF derecho, limpio y ligero.

## Partes

Van en el orden en que conviene construirlas. Las marcadas como opcionales se pueden quitar.

### Parte 1: Tomar las fotos

Con la cámara, una tras otra, o con fotos que ya están en el equipo.

Reglas:
- Sin permiso de cámara, el botón abre la cámara propia del teléfono.

Comprobación: Se toman 5 hojas seguidas sin salir de la cámara.

### Parte 2: Encontrar la hoja

Busca las cuatro esquinas y deja corregirlas con el dedo, con una lupa.

Reglas:
- Si no lo tiene claro, deja la foto entera y te pide marcarlas. Nunca recorta si hay dudas.

Comprobación: Una hoja blanca sobre una mesa blanca no se recorta: pide las esquinas.

### Parte 3: Enderezar y limpiar

La hoja queda plana, con el fondo blanco y la letra clara.

Reglas:
- Cuatro modos: color, gris, blanco y negro, y foto.
- Quita sombras sin borrar sellos ni lápiz claro.

Comprobación: Una hoja con una sombra encima se lee completa.

### Parte 4: Ordenar las páginas

Opcional. Mover, girar, quitar y deshacer. Necesita: Enderezar y limpiar.

Reglas:
- Cada cambio guarda la lista anterior: deshacer es volver a ella.

Comprobación: Se quita la página 2, se deshace y vuelve a su lugar.

### Parte 5: Sumar otros PDF

Opcional. Las páginas de un PDF entran tal como están, con su texto. Necesita: Ordenar las páginas.

Comprobación: Un PDF de 2 páginas y una foto dan 3 páginas.

### Parte 6: Seguir después

Opcional. Lo que quedó a medias espera: 3 trabajos, 30 días. Necesita: Ordenar las páginas.

Comprobación: Se cierra la página y las hojas siguen ahí.

### Parte 7: Un solo PDF

Tamaño carta o A4, con un tope de peso si se quiere.

Reglas:
- En blanco y negro se guarda un bit por punto: una hoja pesa muy poco.
- Si pasa del tope, lo avisa y da el más ligero.

Comprobación: Cinco hojas en blanco y negro pesan menos de 1 MB.

## Lo que siempre se cumple

- Los papeles no salen del equipo.
- Mejor una foto entera que una letra cortada.

## Los datos

```
Una hoja: { id, foto, esquinas: [4 puntos de 0 a 1], aspecto, giro }
```

## Las pantallas

De arriba abajo, en un teléfono. En una pantalla ancha, lo mismo con más espacio.

### Pantalla 1: La cámara

![La cámara](screens/es-1.svg)

- Título: Pon la hoja en el cuadro
- Imagen: La hoja, con su borde marcado
- Fila: Llevas → 2 hojas
- Botón principal: Tomar
- Botón secundario: Elegir fotos

### Pantalla 2: Las esquinas

![Las esquinas](screens/es-2.svg)

- Título: ¿Está bien el borde?
- Imagen: Cuatro esquinas que se mueven
- Opciones para elegir una: Color, Gris, B y N (elegida)
- Botón principal: Listo

### Pantalla 3: El PDF

![El PDF](screens/es-3.svg)

- Título: 5 hojas
- Imagen: Las cinco hojas, en orden
- Fila: Pesa → 0.4 MB
- Botón principal: Guardar el PDF
- Botón secundario: Agregar otra

## Casos difíciles

- Una hoja doblada o arrugada: Se endereza el borde; las arrugas suaves desaparecen en blanco y negro.
- Muchas hojas en un teléfono modesto: Se trabaja una a la vez y en pantalla solo hay miniaturas.

## La prueba final

Haz esto: Toma foto de una hoja inclinada sobre una mesa oscura y de otra con sombra. Guarda las dos en blanco y negro.

Debe salir esto: El PDF tiene 2 páginas derechas, sin mesa, y se lee toda la letra.

## Fuera de la primera versión

- Pasar la letra a texto que se pueda buscar.

## Piezas libres que ayudan

- [pdf-lib](https://github.com/Hopding/pdf-lib) (MIT): armar el PDF

Este plan se puede usar, cambiar y compartir libremente.
