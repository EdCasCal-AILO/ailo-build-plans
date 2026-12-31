Quiero que construyas esto conmigo. Abajo está el plan completo.

1. Lee todo el plan antes de escribir código. Después dime en pocas líneas qué vas a hacer y hazme solo las preguntas de «Lo que hay que decidir», si las hay. Como máximo tres.
2. Construye las partes en orden, una por una. Al terminar cada una, haz su comprobación y muéstrame el resultado antes de seguir.
3. Sigue las reglas tal como están. No agregues funciones que el plan no pide.
4. Hazlo como una página web sencilla que funcione en el teléfono y en la computadora, con letra grande y botones fáciles de tocar. Si el plan pide otra cosa, sigue el plan. Si solo puedes darme texto, dame los archivos completos y dime cómo abrirlos.
5. Al final haz la prueba del plan y dime con honestidad qué quedó sin hacer o sin comprobar.

---

# Plan: Firma un PDF

## Para qué sirve

Para firmar, llenar y fechar un documento sin imprimirlo ni subirlo a ningún lado.

## Partes

Van en el orden en que conviene construirlas. Las marcadas como opcionales se pueden quitar.

### Parte 1: Abrir el documento

Un PDF o la foto de un papel, con todas sus hojas, zoom y gestos con dos dedos.

Reglas:
- Las páginas giradas se ven derechas.
- Un PDF con contraseña la pide y no se guarda.

Comprobación: Un PDF de 3 páginas, una de ellas girada, se ve completo y derecho.

### Parte 2: Hacer la firma

Dibujarla con el dedo o el mouse, o sacarla de una foto con el fondo transparente.

Reglas:
- La línea sale suave y se recorta al tamaño del dibujo.
- También iniciales. Las dos se pueden guardar en el equipo, si la persona quiere.

Comprobación: La firma puesta sobre texto deja ver el texto de abajo.

### Parte 3: Ponerla en su lugar

Firma, iniciales, fecha, texto y marcas donde toques. Se mueven, cambian de tamaño, giran y se quitan.

Reglas:
- El lugar se guarda como parte de la hoja, de 0 a 1, no en puntos de pantalla: así queda en el mismo punto con cualquier zoom.
- Deshacer y rehacer.

Comprobación: Se pone con el zoom al doble y en el PDF queda en el mismo punto.

### Parte 4: Llenar formularios

Opcional. Los campos del PDF se llenan en su sitio y siguen siendo campos. Necesita: Abrir el documento.

Reglas:
- Un botón lleva al siguiente campo vacío.

Comprobación: Un formulario llenado aquí se lee igual en otro programa.

### Parte 5: Sugerir dónde va cada cosa

Opcional. Busca rayas, cuadritos y palabras como «Firma» o «Fecha» y propone el lugar. Necesita: Ponerla en su lugar.

Reglas:
- Son sugerencias. Siempre se puede poner en cualquier parte.

Comprobación: En una hoja con «Firma: ____» la propone sobre la raya.

### Parte 6: Agregar otras hojas

Opcional. Juntar otro PDF o la foto de un papel, enderezada y limpia. Necesita: Abrir el documento.

Comprobación: Se suma una foto y queda como una hoja más del mismo tamaño.

### Parte 7: Seguir después

Opcional. Lo que quedó a medias espera en el navegador. Necesita: Ponerla en su lugar.

Reglas:
- 3 documentos y 30 días como máximo. Se borra al guardar.

Comprobación: Se cierra la página a medias, se abre y sigue igual.

### Parte 8: Guardar y compartir

Un PDF nuevo, con el original intacto. En el teléfono, ofrece compartir primero.

Comprobación: El PDF abre en otro programa con la firma en su lugar.

## Lo que siempre se cumple

- El documento y la firma no salen del equipo.
- Es una firma dibujada, no un certificado digital, y la página lo dice.

## Los datos

```
Una marca: { tipo: "firma" | "iniciales" | "fecha" | "texto", hoja, x, y, ancho, giro, valor }
```

## Las pantallas

De arriba abajo, en un teléfono. En una pantalla ancha, lo mismo con más espacio.

### Pantalla 1: Abrir

![Abrir](screens/es-1.svg)

- Título: Firma un PDF
- Imagen: Suelta aquí tu documento
- Botón principal: Elegir un PDF
- Botón secundario: Foto de un papel
- Nota pequeña: No se sube a ningún lado.

### Pantalla 2: Firmar

![Firmar](screens/es-2.svg)

- Título: Contrato, hoja 2 de 3
- Imagen: La hoja, con la firma sobre su raya
- Opciones para elegir una: Firma (elegida), Fecha, Texto
- Botón principal: Ir al siguiente lugar

### Pantalla 3: Listo

![Listo](screens/es-3.svg)

- Título: Tu PDF está listo
- Fila: Firmas → 1
- Fila: Campos llenos → 4 de 4
- Botón principal: Compartir
- Botón secundario: Guardar

## Casos difíciles

- El teclado tapa el campo en el teléfono: La hoja sube sola y la barra para escribir va encima del teclado.
- Letras que la fuente no tiene: Se dibujan como imagen, para que no salgan cuadritos vacíos.

## La prueba final

Haz esto: Firma la página 2 de un PDF de 3 páginas, pon la fecha al lado y guárdalo.

Debe salir esto: En otro programa, la firma y la fecha están en el mismo lugar y las otras dos páginas no cambiaron.

## Fuera de la primera versión

- Firma con certificado digital.
- Mandar el documento para que lo firme otra persona.

## Piezas libres que ayudan

- [pdf.js](https://github.com/mozilla/pdf.js) (Apache-2.0): mostrar las páginas
- [pdf-lib](https://github.com/Hopding/pdf-lib) (MIT): escribir el PDF

Este plan se puede usar, cambiar y compartir libremente.
