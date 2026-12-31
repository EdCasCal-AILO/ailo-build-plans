Quiero que construyas esto conmigo. Abajo está el plan completo.

1. Lee todo el plan antes de escribir código. Después dime en pocas líneas qué vas a hacer y hazme solo las preguntas de «Lo que hay que decidir», si las hay. Como máximo tres.
2. Construye las partes en orden, una por una. Al terminar cada una, haz su comprobación y muéstrame el resultado antes de seguir.
3. Sigue las reglas tal como están. No agregues funciones que el plan no pide.
4. Hazlo como una página web sencilla que funcione en el teléfono y en la computadora, con letra grande y botones fáciles de tocar. Si el plan pide otra cosa, sigue el plan. Si solo puedes darme texto, dame los archivos completos y dime cómo abrirlos.
5. Al final haz la prueba del plan y dime con honestidad qué quedó sin hacer o sin comprobar.

---

# Plan: Los turnos de tu equipo

## Para qué sirve

Quien lleva un negocio pequeño arma los turnos en papel o en el chat, y siempre hay un hueco o alguien dos veces a la misma hora. Aquí se arma la semana, se ve lo que falta y se manda una imagen que se lee en el teléfono.

## Partes

Van en el orden en que conviene construirlas. Las marcadas como opcionales se pueden quitar.

### Parte 1: El equipo

Cada persona con su nombre corto, su color y los días y las horas que puede.

Reglas:
- Hasta 30 personas. El color no va solo: siempre con el nombre o las iniciales.
- «No puede» se marca por día y por horas, y puede ser solo de esa semana.
- Quitar a alguien no borra sus semanas pasadas.

Comprobación: Se agregan 4 personas en menos de un minuto.

### Parte 2: La semana

Una fila por persona y una columna por día. Se toca un cuadro y se pone la entrada y la salida.

Reglas:
- Los turnos de siempre («mañana», «tarde») se guardan y se ponen con un toque.
- En el teléfono se ve un día a la vez; en la computadora, la semana entera.
- Un turno que pasa de medianoche pertenece al día en que empieza.
- Cada quien elige qué día empieza la semana.

Comprobación: Un turno de viernes 22:00 a 02:00 suma 4 horas y sale en viernes.

### Parte 3: Avisar de choques

Marca a quien tiene dos turnos a la misma hora o uno cuando dijo que no puede.

Reglas:
- Avisa en el cuadro, con palabras y no solo con color. No impide guardar.
- Un turno que termina a las 15:00 y otro que empieza a las 15:00 no chocan.

Comprobación: Ana de 9 a 17 y otra vez de 15 a 18 el mismo día: choque de 15 a 17.

### Parte 4: Ver los huecos

Opcional. Dices cuántas personas hacen falta a cada hora y se marca donde faltan. Necesita: La semana.

Reglas:
- Se pone una vez por día de la semana y se repite.
- Dice cuántas faltan y a qué hora: «Lunes, falta 1 de 17 a 18».
- Que sobre gente no es un error: no avisa.

Comprobación: La semana de prueba marca un solo hueco: el lunes de 17 a 18.

### Parte 5: Horas de cada persona

Opcional. Suma las horas de la semana, sin el descanso si no se paga. Necesita: La semana.

Reglas:
- Cuenta en minutos enteros y muestra «7 h 30 min», no 7.5.
- No calcula sueldos ni horas extra: las reglas cambian en cada lugar.

Comprobación: De 9 a 17 con 30 minutos de descanso son 7 h 30 min.

### Parte 6: Mandar la semana

Una imagen o un PDF con la semana, listo para el grupo.

Reglas:
- La letra se lee en el teléfono sin acercar. Con más de 8 personas hace dos imágenes.
- También la semana de una sola persona, como texto para pegar en su chat.
- Lleva la fecha de la semana y la hora en que se hizo, para saber cuál es la última.
- No muestra por qué alguien no puede.

Comprobación: La imagen se manda por chat y se leen todos los nombres y las horas.

### Parte 7: Copiar a la siguiente

Opcional. La semana nueva empieza igual que la anterior y solo se cambia lo distinto. Necesita: La semana.

Reglas:
- No copia los «no puede» que eran de una sola semana.
- Vuelve a revisar choques y huecos con las reglas de la semana nueva.

Comprobación: Se copia la semana, se cambia un turno y la anterior queda igual.

## Lo que siempre se cumple

- Funciona sin internet y todo queda en el equipo de quien lo arma.
- Botón para guardar una copia y otro para abrirla, porque el navegador puede borrar lo guardado.
- Los teléfonos y los motivos personales no hacen falta: no los pide.

## Los datos

```
Una semana: { empieza, turnos: [{ persona, dia, entra, sale, descanso }], hacenFalta: [{ dia, de, a, cuantas }] }, con las horas en minutos desde la medianoche
```

## Las pantallas

De arriba abajo, en un teléfono. En una pantalla ancha, lo mismo con más espacio.

### Pantalla 1: La semana

![La semana](screens/es-1.svg)

- Título: Semana del 4 de enero
- Opciones para elegir una: Lun (elegida), Mar, Mié, Jue
- Fila: Ana → 9:00 a 17:00
- Fila: Luis → 16:00 a 20:00
- Fila destacada: Falta 1 de 17:00 a 18:00
- Botón principal: Poner un turno

### Pantalla 2: Poner un turno

![Poner un turno](screens/es-2.svg)

- Título: Luis, lunes
- Opciones para elegir una: Mañana, Tarde (elegida), Otro
- Campo: Entra → 16:00
- Campo: Sale → 20:00
- Nota pequeña: Suma 4 h. No choca con nada.
- Botón principal: Guardar

### Pantalla 3: Mandar

![Mandar](screens/es-3.svg)

- Título: Lista para el grupo
- Imagen: La semana en una imagen
- Fila: Ana → 37 h 30 min
- Fila: Luis → 20 h
- Botón principal: Compartir
- Botón secundario: Copiar a la siguiente

## Casos difíciles

- Cambio de horario de verano: El turno guarda la hora del reloj. Las horas trabajadas de esa noche se revisan a mano y se avisa.
- Dos personas con el mismo nombre: Pide una inicial más.
- Dos personas cambian un turno: Se eligen los dos turnos y se intercambian con un toque; si uno no puede, avisa.

## La prueba final

Haz esto: Lunes: Ana de 9 a 17 con 30 minutos de descanso, Luis de 16 a 20 sin descanso. Hacen falta 2 personas de 16 a 18.

Debe salir esto: Debe decir: Ana 7 h 30 min, Luis 4 h, y un hueco: falta 1 de 17 a 18.

## Lo que hay que decidir

- ¿Qué día empieza tu semana y cuáles son tus turnos de siempre?

## Fuera de la primera versión

- Armar los turnos automáticamente.
- Sueldos, horas extra y asistencia.

## Piezas libres que ayudan

- [pdf-lib](https://github.com/Hopding/pdf-lib) (MIT): guardar en PDF

Este plan se puede usar, cambiar y compartir libremente.
