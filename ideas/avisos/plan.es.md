Quiero que construyas esto conmigo. Abajo está el plan completo.

1. Lee todo el plan antes de escribir código. Después dime en pocas líneas qué vas a hacer y hazme solo las preguntas de «Lo que hay que decidir», si las hay. Como máximo tres.
2. Construye las partes en orden, una por una. Al terminar cada una, haz su comprobación y muéstrame el resultado antes de seguir.
3. Sigue las reglas tal como están. No agregues funciones que el plan no pide.
4. Hazlo como una página web sencilla que funcione en el teléfono y en la computadora, con letra grande y botones fáciles de tocar. Si el plan pide otra cosa, sigue el plan. Si solo puedes darme texto, dame los archivos completos y dime cómo abrirlos.
5. Al final haz la prueba del plan y dime con honestidad qué quedó sin hacer o sin comprobar.

---

# Plan: Avisos de la escuela a tu calendario

## Para qué sirve

La escuela manda un aviso largo y en medio va lo que importa: qué día, a qué hora y qué llevar. Esta herramienta saca cada fecha con la frase de donde salió, avisa si algo no cuadra y la deja lista para el calendario.

## Partes

Van en el orden en que conviene construirlas. Las marcadas como opcionales se pueden quitar.

### Parte 1: Pegar el aviso

El texto de un mensaje o un correo, y el día en que se mandó.

Reglas:
- El día en que se mandó es obligatorio: sirve para saber el año y qué quiere decir «el jueves».
- Pide quitar nombres, teléfonos y datos de otros niños antes de pegar.

Comprobación: Un aviso de una página se pega entero y conserva sus renglones.

### Parte 2: Foto del papel

Opcional. Una circular impresa o una captura de pantalla se vuelve texto. Necesita: Pegar el aviso.

Reglas:
- Los números dudosos salen marcados y la persona los confirma mirando la foto.

Comprobación: Una circular fotografiada da el mismo resultado que su texto pegado.

### Parte 3: Encontrar las fechas

Una tarjeta por cada cosa: título, día, hora, lugar, qué llevar y la frase original.

Reglas:
- Entiende «jueves 11 de marzo», «11/03», «mañana» y «este viernes», contando desde el día del aviso.
- «11/03» puede ser 11 de marzo o 3 de noviembre. Usa el orden de la escuela y pregúntalo una sola vez.
- Al final dice cuántas fechas encontró, para notar si falta alguna.

Comprobación: El aviso de prueba da tres tarjetas.

### Parte 4: Ver si cuadra

Compara el día de la semana con la fecha antes de aceptar algo.

Reglas:
- Si no coinciden, la tarjeta va a «Pregúntale a la escuela» con las dos opciones. No elige por la persona.
- «El próximo viernes» o un plazo sin día también van ahí.
- Una fecha que ya pasó se muestra más tenue, sin borrarla.

Comprobación: «Martes 17 de marzo» de 2027 no entra al calendario: ese 17 es miércoles.

### Parte 5: Aprobar cada una

La persona corrige, quita o aprueba cada tarjeta.

Reglas:
- Nada pasa al calendario sin su aprobación.
- Un toque en la tarjeta abre el aviso en esa frase.

Comprobación: Si quitas una tarjeta y deshaces, vuelve igual.

### Parte 6: Llevarlas al calendario

Un solo archivo de calendario con todo lo aprobado, o una línea por fecha para copiar.

Reglas:
- Lo que tiene hora usa la hora local de la escuela. Lo que no, ocupa el día entero.
- El recordatorio llega la tarde anterior, porque es cuando se prepara lo que hay que llevar.
- Abrir el mismo aviso dos veces no crea eventos repetidos: cada evento lleva un identificador fijo.

Comprobación: El archivo abre en dos calendarios distintos con los días y las horas correctos.

### Parte 7: Recordar lo ya guardado

Opcional. En el aviso de la semana siguiente, marca lo que ya pasaste al calendario. Necesita: Llevarlas al calendario.

Reglas:
- Guarda título y fecha, nunca el aviso entero.

Comprobación: El mismo aviso pegado una semana después sale como «Ya lo tienes».

## Lo que siempre se cumple

- Todo pasa en el teléfono o la computadora de la persona.
- Para salidas, recoger a los niños y permisos, manda lo que diga la escuela. La herramienta lo recuerda en esas tarjetas.
- No contesta a la escuela, no firma permisos y no abre enlaces.

## Los datos

```
Una fecha: { id, titulo, dia, hora, lugar, llevar: [], frase, estado: "por revisar" | "aprobada" | "preguntar" }
```

## Las pantallas

De arriba abajo, en un teléfono. En una pantalla ancha, lo mismo con más espacio.

### Pantalla 1: Pegar el aviso

![Pegar el aviso](screens/es-1.svg)

- Título: ¿Qué mandó la escuela?
- Campo: Aviso → El jueves 11 de marzo la salida será…
- Campo: Se mandó el → 8 de marzo de 2027
- Botón principal: Buscar las fechas
- Botón secundario: Usar una foto

### Pantalla 2: Revisar

![Revisar](screens/es-2.svg)

- Título: 3 fechas
- Fila: Salida temprano → jue 11, 12:30
- Cita: «El jueves 11 de marzo la salida será a las 12:30.»
- Fila: Feria → vie 12
- Fila destacada: Pregunta: ¿martes 16 o miércoles 17?
- Botón principal: Aprobar 2

### Pantalla 3: Al calendario

![Al calendario](screens/es-3.svg)

- Título: Listas
- Fila: Salida temprano → jue 11
- Fila: Feria: camiseta blanca, agua → vie 12
- Botón principal: Guardar en mi calendario
- Botón secundario: Copiar como texto
- Nota pequeña: Te avisa la tarde anterior.

## Casos difíciles

- Una actividad de varios días: Un solo evento, del primer día al último.
- La escuela corrige una fecha: El evento conserva su identificador y cambia de día; avisa que hay que borrar el anterior si el calendario no lo actualiza.
- Dos hijos en grupos distintos: Una etiqueta corta por tarjeta («Grupo 2»), sin nombres.

## La prueba final

Haz esto: Aviso inventado del 8 de marzo de 2027: «El jueves 11 de marzo la salida será a las 12:30. El viernes 12 es la feria: traer camiseta blanca y una botella de agua. Reunión de familias: martes 17 de marzo, 18:00.»

Debe salir esto: Debe dar dos fechas listas y una para preguntar: el 17 de marzo de 2027 es miércoles.

## Lo que hay que decidir

- ¿Las fechas de tu escuela van día/mes o mes/día?
- ¿Cuándo quieres el recordatorio: la tarde anterior o esa mañana?

## Fuera de la primera versión

- Conectarse al correo o al chat del grupo.
- Escribir directo en el calendario.

## Piezas libres que ayudan

- [tesseract.js](https://github.com/naptha/tesseract.js) (Apache-2.0): leer la foto

Este plan se puede usar, cambiar y compartir libremente.
