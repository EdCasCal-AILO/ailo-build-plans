Quiero que construyas esto conmigo. Abajo está el plan completo.

1. Lee todo el plan antes de escribir código. Después dime en pocas líneas qué vas a hacer y hazme solo las preguntas de «Lo que hay que decidir», si las hay. Como máximo tres.
2. Construye las partes en orden, una por una. Al terminar cada una, haz su comprobación y muéstrame el resultado antes de seguir.
3. Sigue las reglas tal como están. No agregues funciones que el plan no pide.
4. Hazlo como una página web sencilla que funcione en el teléfono y en la computadora, con letra grande y botones fáciles de tocar. Si el plan pide otra cosa, sigue el plan. Si solo puedes darme texto, dame los archivos completos y dime cómo abrirlos.
5. Al final haz la prueba del plan y dime con honestidad qué quedó sin hacer o sin comprobar.

---

# Plan: Haz tu currículum

## Para qué sirve

Para armar un currículum claro y guardarlo en PDF sin sorpresas de pago al final.

## Partes

Van en el orden en que conviene construirlas. Las marcadas como opcionales se pueden quitar.

### Parte 1: Llenar por partes

Quién eres, experiencia, estudios, habilidades e idiomas.

Reglas:
- Las fechas se escriben como cada quien habla: «mar 2022 a hoy».
- Lo vacío no sale en la hoja.

Comprobación: Con dos trabajos y un título ya hay una hoja completa.

### Parte 2: Ver la hoja

La hoja se ve mientras se escribe.

Comprobación: Un cambio en el nombre aparece al momento.

### Parte 3: Ordenar y ocultar

Opcional. Las partes y los puestos se mueven con el dedo o con las flechas. Necesita: Llenar por partes.

Reglas:
- Ocultar no borra: sirve para adaptar cada versión.

Comprobación: Se oculta un trabajo y al mostrarlo vuelve completo.

### Parte 4: Varios diseños

Opcional. Cuatro estilos con los mismos datos. Necesita: Ver la hoja.

Reglas:
- La foto es opcional y viene desactivada.

Comprobación: Al cambiar de diseño no se pierde nada.

### Parte 5: Traer uno viejo

Opcional. Lee un PDF o Word y pone cada cosa en su lugar. Necesita: Llenar por partes.

Reglas:
- Lo que no entiende queda aparte, palabra por palabra, y la persona decide.

Comprobación: No se pierde ni una línea del currículum viejo.

### Parte 6: Varias versiones

Opcional. Una por empleo, copiada de otra. Necesita: Llenar por partes.

Comprobación: Se cambia una copia y la primera queda igual.

### Parte 7: El PDF

Texto de verdad, que se puede copiar y leer en orden, en carta o A4.

Reglas:
- Sin tablas ni texto en imagen, por los programas que filtran currículums.
- Un puesto no se parte si cabe entero en la siguiente hoja, y un título nunca queda solo abajo.
- Si sobran dos líneas en otra hoja, se junta un poco.

Comprobación: Se copia todo el texto del PDF y sale completo y en orden.

### Parte 8: También en Word

Opcional. El mismo contenido en una columna, para quien lo pide así. Necesita: El PDF.

Comprobación: El Word abre y se puede editar.

## Lo que siempre se cumple

- No inventa logros, fechas ni números.
- Todo queda en el navegador.

## Los datos

```
Una versión: { nombre, datos, partes: [{ tipo, titulo, oculta, entradas: [{ que, donde, desde, hasta, puntos }] }], diseno, hoja }
```

## Las pantallas

De arriba abajo, en un teléfono. En una pantalla ancha, lo mismo con más espacio.

### Pantalla 1: Escribir

![Escribir](screens/es-1.svg)

- Título: Experiencia
- Campo: Puesto → Encargada de tienda
- Campo: Dónde → Mercado Sol
- Campo: Cuándo → mar 2022 a hoy
- Botón secundario: Agregar otro trabajo
- Botón principal: Seguir con estudios

### Pantalla 2: La hoja

![La hoja](screens/es-2.svg)

- Título: Tu hoja
- Imagen: El currículum, como quedará
- Opciones para elegir una: Claro (elegida), Sobrio, Color
- Botón principal: Guardar el PDF

### Pantalla 3: Versiones

![Versiones](screens/es-3.svg)

- Título: Tus versiones
- Fila: Tienda → hoy
- Fila: Oficina → 12 dic
- Botón secundario: Copiar una
- Botón principal: Hacer otra

## Casos difíciles

- Un nombre muy largo: Baja de tamaño antes de partirse.
- Un hueco entre empleos: No lo señala ni pide explicarlo.

## La prueba final

Haz esto: Escribe dos trabajos y un título, guarda el PDF y pega todo su texto en un documento.

Debe salir esto: El texto sale completo y en el mismo orden que la hoja.

## Lo que hay que decidir

- ¿Para qué tipo de trabajo es la primera versión?

## Fuera de la primera versión

- Escribir los logros por la persona.

## Piezas libres que ayudan

- [pdf-lib](https://github.com/Hopding/pdf-lib) (MIT): armar el PDF
- [pdf.js](https://github.com/mozilla/pdf.js) (Apache-2.0): leer uno viejo

Este plan se puede usar, cambiar y compartir libremente.
