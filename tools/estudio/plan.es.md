Quiero que construyas esto conmigo. Abajo está el plan completo.

1. Lee todo el plan antes de escribir código. Después dime en pocas líneas qué vas a hacer y hazme solo las preguntas de «Lo que hay que decidir», si las hay. Como máximo tres.
2. Construye las partes en orden, una por una. Al terminar cada una, haz su comprobación y muéstrame el resultado antes de seguir.
3. Sigue las reglas tal como están. No agregues funciones que el plan no pide.
4. Hazlo como una página web sencilla que funcione en el teléfono y en la computadora, con letra grande y botones fáciles de tocar. Si el plan pide otra cosa, sigue el plan. Si solo puedes darme texto, dame los archivos completos y dime cómo abrirlos.
5. Al final haz la prueba del plan y dime con honestidad qué quedó sin hacer o sin comprobar.

---

# Plan: Haz un video corto

## Para qué sirve

Para anunciar algo o felicitar a alguien con un video de unos segundos, hecho con tus palabras y tus fotos.

## Partes

Van en el orden en que conviene construirlas. Las marcadas como opcionales se pueden quitar.

### Parte 1: Tus palabras y fotos

Hasta cinco frases cortas y una foto para cada una, si tienes.

Reglas:
- Cada frase avisa cuando es demasiado larga para leerse a tiempo.

Comprobación: Con tres frases y dos fotos ya hay un video.

### Parte 2: Ponerlo en movimiento

Cada frase sobre su foto, con un movimiento suave, entre 10 y 30 segundos.

Reglas:
- Cada cuadro se dibuja según su segundo exacto: así el video guardado sale igual al que viste.
- La letra no tapa lo importante de la foto y se lee sobre cualquier fondo.

Comprobación: Lo ves dos veces y es idéntico.

### Parte 3: Vertical, cuadrado u horizontal

Opcional. La misma historia se acomoda a cada forma. Necesita: Ponerlo en movimiento.

Reglas:
- En vertical, la letra queda lejos de los botones que ponen las redes.

Comprobación: Se cambia de forma y ninguna frase se corta.

### Parte 4: Colores y letra

Opcional. Unas pocas combinaciones que siempre se leen, o los colores de tus fotos. Necesita: Ponerlo en movimiento.

Comprobación: Cualquier combinación se lee en un teléfono al sol.

### Parte 5: Plantillas

Opcional. Videos ya hechos (cumpleaños, rebaja, invitación) donde solo se cambian las palabras. Necesita: Ponerlo en movimiento.

Reglas:
- Cada plantilla es un archivo con datos, no código nuevo.

Comprobación: Se cambia una plantilla en menos de un minuto.

### Parte 6: Música

Opcional. La que elijas de tus archivos, y los cambios de toma caen al ritmo. Necesita: Ponerlo en movimiento.

Reglas:
- Solo música propia o con permiso.

Comprobación: La música termina con el video, sin corte seco.

### Parte 7: Tu voz y subtítulos

Opcional. Se graba encima, la música baja sola y salen los subtítulos. Necesita: Ponerlo en movimiento.

Comprobación: Los subtítulos no se enciman con las frases.

### Parte 8: Guardar el video

Un MP4 en el equipo, con el avance a la vista.

Reglas:
- Si el navegador no puede hacer MP4, dice en qué formato sale y dónde abre.

Comprobación: El archivo abre fuera del navegador y dura lo mismo.

## Lo que siempre se cumple

- Las fotos y el video no salen del equipo.
- Quien pidió menos movimiento ve la vista previa en pausa.

## Los datos

```
Un video: { forma, segundos, tomas: [{ texto, foto, punto }], colores, letra, musica, voz }
```

## Las pantallas

De arriba abajo, en un teléfono. En una pantalla ancha, lo mismo con más espacio.

### Pantalla 1: Contar

![Contar](screens/es-1.svg)

- Título: ¿Qué quieres contar?
- Campo: Frase 1 → Abrimos el sábado
- Campo: Frase 2 → Pan recién hecho
- Botón secundario: Agregar una foto
- Botón principal: Ver el video

### Pantalla 2: Verlo

![Verlo](screens/es-2.svg)

- Título: 15 segundos
- Imagen: «Abrimos el sábado» sobre tu foto
- Opciones para elegir una: Vertical (elegida), Cuadrado, Ancho
- Botón secundario: Cambiar colores
- Botón principal: Guardar el video

### Pantalla 3: Guardar

![Guardar](screens/es-3.svg)

- Título: Haciendo tu video
- Barras con estos valores: 100,100,100,40
- Nota pequeña: Faltan unos segundos.
- Botón secundario: Cancelar

## Casos difíciles

- Una foto vertical en un video ancho: Se ve entera, con un panel de color al lado para la letra.
- Una frase larguísima: La letra se achica hasta un límite; después pide acortarla.

## La prueba final

Haz esto: Dos fotos y tres frases, vertical, 15 segundos.

Debe salir esto: El archivo abre fuera del navegador, dura 15 segundos y se leen las tres frases.

## Lo que hay que decidir

- ¿Qué vas a anunciar primero? Con eso se hace la primera plantilla.

## Fuera de la primera versión

- Generar imágenes o voces con IA.
- Publicar en redes.

Este plan se puede usar, cambiar y compartir libremente.
