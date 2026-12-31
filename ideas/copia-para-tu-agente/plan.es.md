Quiero que construyas esto conmigo. Abajo está el plan completo.

1. Lee todo el plan antes de escribir código. Después dime en pocas líneas qué vas a hacer y hazme solo las preguntas de «Lo que hay que decidir», si las hay. Como máximo tres.
2. Construye las partes en orden, una por una. Al terminar cada una, haz su comprobación y muéstrame el resultado antes de seguir.
3. Sigue las reglas tal como están. No agregues funciones que el plan no pide.
4. Hazlo como una página web sencilla que funcione en el teléfono y en la computadora, con letra grande y botones fáciles de tocar. Si el plan pide otra cosa, sigue el plan. Si solo puedes darme texto, dame los archivos completos y dime cómo abrirlos.
5. Al final haz la prueba del plan y dime con honestidad qué quedó sin hacer o sin comprobar.

---

# Plan: Dale una copia, nunca tus originales

## Para qué sirve

Para que un agente de IA ordene tus fotos o facturas sin que un error toque lo único que tienes.

## Partes

Van en el orden en que conviene construirlas. Las marcadas como opcionales se pueden quitar.

### Parte 1: Mirar la carpeta

Cuenta los archivos y busca enlaces que llevan a otra parte, sin cambiar nada.

Reglas:
- La carpeta original se abre solo para leer.

Comprobación: Si una carpeta tiene un enlace a otra, avisa y no lo sigue.

### Parte 2: Hacer la copia

Copia lo necesario a una carpeta nueva, «para el agente».

Reglas:
- Los archivos con claves o contraseñas se quedan fuera, y dice cuáles.

Comprobación: El número de archivos copiados cuadra con la cuenta.

### Parte 3: Un respaldo que sí se abre

Guarda otra copia en una memoria USB y restaura una muestra para compararla.

Reglas:
- Se compara el contenido con una suma de verificación, no solo el tamaño.

Comprobación: 20 de 20 archivos salen iguales, o no dice «Lista».

### Parte 4: Tres listas de reglas

Lo que hace solo, lo que pregunta y lo que nunca hace, en un texto para darle al agente.

Comprobación: «Nunca: borrar para siempre ni salir de esta carpeta» ya viene incluido.

### Parte 5: Ver qué cambió

Opcional. Al terminar, compara la copia con el original: nuevos, movidos, cambiados y borrados. Necesita: Un respaldo que sí se abre.

Reglas:
- Nada regresa solo a los originales.

Comprobación: Un archivo renombrado sale como movido, no como borrado y nuevo.

## Lo que siempre se cumple

- Nunca escribe, mueve ni borra en la carpeta original.
- No dice «Lista» si quedó un enlace o el respaldo no se probó.

## Los datos

```
El trabajo: { original, copia, respaldo, archivos: [{ ruta, suma }], enlaces: [], reglas }
```

## Las pantallas

De arriba abajo, en un teléfono. En una pantalla ancha, lo mismo con más espacio.

### Pantalla 1: La carpeta

![La carpeta](screens/es-1.svg)

- Título: 1,240 fotos
- Fila: Se copian → 1,240
- Fila destacada: «viaje» lleva a otra carpeta: no se copia.
- Botón principal: Hacer la copia

### Pantalla 2: Lista

![Lista](screens/es-2.svg)

- Título: Respaldo probado
- Fila: Iguales → 20 de 20
- Fila destacada: Desconecta la memoria USB.
- Fila: Pregunta antes de → mover más de 20
- Botón principal: Copiar las reglas

## Casos difíciles

- No cabe en el disco: Lo calcula antes de empezar y dice cuánto falta.

## La prueba final

Haz esto: Una carpeta de prueba con 30 archivos y un enlace, «viaje», a otra carpeta.

Debe salir esto: Se copian 30, avisa del enlace y los originales conservan la misma suma de verificación.

## Lo que hay que decidir

- ¿Qué sistema usas (Windows, Mac o Linux)?

Este plan se puede usar, cambiar y compartir libremente.
