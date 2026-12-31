Quiero que construyas esto conmigo. Abajo está el plan completo.

1. Lee todo el plan antes de escribir código. Después dime en pocas líneas qué vas a hacer y hazme solo las preguntas de «Lo que hay que decidir», si las hay. Como máximo tres.
2. Construye las partes en orden, una por una. Al terminar cada una, haz su comprobación y muéstrame el resultado antes de seguir.
3. Sigue las reglas tal como están. No agregues funciones que el plan no pide.
4. Hazlo como una página web sencilla que funcione en el teléfono y en la computadora, con letra grande y botones fáciles de tocar. Si el plan pide otra cosa, sigue el plan. Si solo puedes darme texto, dame los archivos completos y dime cómo abrirlos.
5. Al final haz la prueba del plan y dime con honestidad qué quedó sin hacer o sin comprobar.

---

# Plan: Tarjetas que se firman entre todos

## Para qué sirve

Para felicitar o despedir a alguien con una tarjeta firmada a mano por varias personas.

## Partes

Van en el orden en que conviene construirlas. Las marcadas como opcionales se pueden quitar.

### Parte 1: Hacer la tarjeta

Un diseño o una foto, con el título escrito encima.

Reglas:
- El título se ajusta a su lugar y no deja un «de» solo al final del renglón.

Comprobación: Un título de 30 letras y uno de 5 se ven bien.

### Parte 2: Firmar

Con el dedo, el lápiz o el mouse. Varios colores, tres grosores, borrador y deshacer.

Reglas:
- La página no se mueve mientras se firma y la línea sale suave.
- Se guardan los trazos, no una imagen: así se ven nítidos en cualquier tamaño.

Comprobación: Una firma rápida sale sin picos ni saltos.

### Parte 3: Ponerla en su sitio

Moverla, girarla y cambiar su tamaño. Propone un lugar libre.

Reglas:
- Cada quien toca solo lo suyo.

Comprobación: La quinta firma no cae encima de las otras.

### Parte 4: Adornos

Opcional. Unos pocos dibujos que van con la tarjeta. Necesita: Ponerla en su sitio.

Comprobación: Un adorno se quita junto con su firma.

### Parte 5: Mandar un enlace

Opcional. Cada persona firma desde su teléfono, sin cuenta. Necesita: Ponerla en su sitio.

Reglas:
- Esta parte necesita un servidor y una base de datos pequeña. Pide a la IA el costo antes de empezar.
- El enlace para firmar y el enlace para administrar son distintos y no se pueden adivinar.
- Se dice qué se guarda y por cuánto tiempo, y quien la hizo puede borrarla.

Comprobación: Dos personas firman a la vez y quedan las dos firmas.

### Parte 6: No perder lo hecho

Opcional. La firma a medias espera un día en el teléfono. Necesita: Firmar.

Comprobación: Se cierra la página sin querer y el dibujo sigue ahí.

### Parte 7: Cerrarla y guardarla

Nadie más firma y queda una imagen nítida para mandar.

Comprobación: La imagen se ve igual que la pantalla.

## Lo que siempre se cumple

- Nadie necesita una cuenta para firmar.
- Quien hizo la tarjeta puede quitar una firma.

## Los datos

```
Una tarjeta: { diseno, titulo, cerrada, firmas: [{ quien, trazos: [{ color, grueso, puntos }], x, y, giro, tamano }] }
```

## Las pantallas

De arriba abajo, en un teléfono. En una pantalla ancha, lo mismo con más espacio.

### Pantalla 1: Hacerla

![Hacerla](screens/es-1.svg)

- Título: Elige una tarjeta
- Imagen: Un pastel con tu título encima
- Campo: Dice → Feliz cumpleaños, Vera
- Opciones para elegir una: Pastel (elegida), Mesa, Foto
- Botón principal: Seguir

### Pantalla 2: Firmar

![Firmar](screens/es-2.svg)

- Título: Firma con el dedo
- Imagen: Tu firma
- Opciones para elegir una: Azul (elegida), Rojo, Verde
- Botón secundario: Deshacer
- Botón principal: Ponerla en la tarjeta

### Pantalla 3: La final

![La final](screens/es-3.svg)

- Título: 3 firmas
- Imagen: La tarjeta con todas las firmas
- Botón principal: Compartir
- Botón secundario: Cerrar la tarjeta

## Casos difíciles

- Alguien escribe algo que no debe: Quien hizo la tarjeta lo quita antes de cerrarla.
- Alguien no puede dibujar: Escribe su nombre y sale con letra manuscrita.

## La prueba final

Haz esto: Firman 3 personas, quitas una firma y cierras la tarjeta.

Debe salir esto: Quedan 2 firmas, ya no deja firmar y la imagen guardada se ve igual.

## Lo que hay que decidir

- ¿Firman todos en un mismo teléfono o cada quien en el suyo? Lo segundo necesita un servidor.

## Fuera de la primera versión

- Imprimir y mandar por correo.

Este plan se puede usar, cambiar y compartir libremente.
