# Cómo la hicimos: Tarjetas que firman todos

El [plan](plan.es.md) dice qué construir. Esta guía dice cómo funciona la nuestra por dentro, para que tú o tu IA hagan una que aguante cuando la firman 30 personas. No trae código, y nuestras imágenes no están incluidas: las tuyas salen de tus propias fotos o dibujos.

## Empieza sin servidor

Si todos firman en el mismo teléfono o tableta, que pasa de mano en mano en la fiesta, no necesitas servidor, cuentas ni base de datos. Haz primero las partes 1 a 4, 6 y 7 del plan y úsala así. Agrega el enlace solo si la gente está lejos.

## La tarjeta

Un diseño de tarjeta son cinco cosas:

1. **Una imagen** vertical, de al menos 1080 píxeles de ancho. Lo mejor es una foto tomada justo desde arriba o de frente: un pastel, un yeso, una maleta, un balón.
2. **Dónde se puede firmar.** Un rectángulo, o varios si el objeto tiene varias zonas, como unos globos. Déjalo un poco dentro del borde.
3. **Dónde va el título**, su color y su largo máximo. Los nuestros van de 24 a 40 letras.
4. **Cinco colores de tinta** que se lean bien sobre esa imagen. Pruébalos en su parte más clara y en la más oscura.
5. **Cuántas firmas caben.** En las nuestras, entre 36 y 60, y 8 en la mesa con platos.

Mide cada lugar en una hoja de 1080 unidades, no en píxeles de la pantalla. Así la tarjeta se ve igual en cualquier teléfono y la imagen final puede salir más grande sin perder calidad.

Para otra versión de la misma tarjeta, cambia la imagen y las tintas, pero no los lugares. Así se puede cambiar de versión con firmas ya puestas.

## La firma

- **Guarda la línea, no una imagen.** Un trazo es una lista de números enteros: x, y, grosor, x, y, grosor. Basta una hoja de 1000 unidades de ancho. Ocupa poco y se ve nítida a cualquier tamaño.
- **Que parezca tinta.** Mientras más rápido va el dedo, más delgada la línea. Suaviza los puntos antes de dibujar.
- **Usa todos los puntos que da el teléfono.** Entre dos cuadros el dedo pasa por varios lugares. En el navegador eso es `getCoalescedEvents()`. Sin eso, una firma rápida sale con esquinas.
- **Que la página no se mueva**, pero solo en la zona de firmar, con `touch-action: none`.
- **Pon topes:** los nuestros son 200 trazos y 2400 puntos por firma.
- **El borrador** parte los trazos en dos. No pinta encima, porque debajo está la imagen.
- **Para quien no puede dibujar,** deja que teclee su nombre y conviértelo en dibujo. Manda el dibujo, no el nombre tecleado.

## Encontrar un sitio libre

Antes de ofrecer un lugar, prueba varias posiciones dentro del rectángulo, giradas unos grados, y quédate con la que menos tape a las demás. Después la persona la mueve, la gira y le cambia el tamaño. Si alguien ocupa ese sitio mientras tanto y la persona no había movido la suya, busca otro.

Ofrece a cada quien la tinta menos usada hasta ahora. Si no, casi todos dejan la primera y la tarjeta queda de un solo color.

## Con enlace: dos enlaces, nunca uno

Si cada quien firma desde su teléfono, necesitas un servidor pequeño y una base de datos con dos tablas: tarjetas y firmas.

- **El enlace para firmar** se manda a todos. Quien lo tiene ve la tarjeta y la firma.
- **El enlace para administrar** se queda con quien la hizo. Cierra la tarjeta, quita una firma o borra todo.

Los dos llevan al menos 128 bits al azar, unas 22 letras y números. Hazlos con el generador seguro del sistema (`crypto.getRandomValues`), nunca con un contador, una fecha o `Math.random`. De uno no se puede sacar el otro. Guarda solo la huella (SHA-256) del de administrar, para que una base de datos filtrada no le dé el control a nadie.

Ponlos después de un `#` en la dirección. El navegador no le manda esa parte al servidor, así que no queda en sus registros. La página la lee y la manda en el cuerpo de la petición.

Nosotros usamos una cuenta en vez del segundo enlace, porque nuestro sitio ya tiene cuentas. Sin cuentas, usa el segundo enlace y dile a la persona que lo guarde: quien lo pierde no lo recupera.

Cuando la tarjeta se cierra, mándala con una tercera dirección que la muestre terminada. Un chat conserva la vista previa que vio la primera vez, así que una dirección que decía «firma esta tarjeta» lo seguiría diciendo.

## Qué guarda el servidor

| De qué | Qué se guarda |
|---|---|
| La tarjeta | Su diseño, lo que dice, cuándo se hizo, cuándo cierra, cuántos reportes tiene |
| Cada firma | Los trazos, el color, los adornos, su lugar y la hora |
| Quien firmó | Nada con su nombre. La huella de una clave al azar que está en su navegador, distinta en cada tarjeta, para que pueda quitar la suya |

No guarda nombres, correos, fotos ni direcciones. Dilo en la página, junto al botón de firmar.

## Qué revisa el servidor

No confíes en lo que llega, aunque lo mande tu propia página.

- **La hora es la del servidor.** Después del cierre no entra ninguna firma. Una tarjeta cerrada no se abre otra vez, pero cada quien puede quitar la suya.
- **Una firma por navegador y tarjeta.** Que lo haga cumplir la base de datos, con una regla que no deje repetir ese par.
- **Revisar y guardar van en una sola operación.** «¿Está abierta, hay lugar, está libre ese sitio?» y guardar tienen que pasar juntos. Si preguntas primero y guardas después, dos personas a la vez pueden tomar el mismo sitio.
- **Todo dentro de sus medidas:** el diseño existe, el color existe, cada número es entero y cabe en la hoja, la firma cae en el rectángulo y no es tan grande como la tarjeta ni tan pequeña que no se vea.
- **Tamaño:** 60 KB por petición como máximo. Cuéntalos mientras lees.
- **El título:** sin caracteres de control y dentro de su largo máximo. Ponlo en la página como texto, nunca como HTML.

## Topes contra el abuso

Estos son los nuestros. Una fiesta comparte el wifi, así que no pongas muy bajo el de firmas por conexión.

| Qué | Tope |
|---|---|
| Tarjetas que hace una persona | 10 al día, 60 guardadas |
| Firmas por tarjeta | De 36 a 60, según el diseño |
| Firmas desde la misma conexión | 60 por hora |
| Adornos por firma | 6 |

Para contar por conexión sin guardar direcciones: mezcla la dirección con un número al azar que cambia cada día y guarda solo la huella. Borra el número y las huellas a los dos días. Así nadie puede saber qué dirección era.

Lo que esto no evita: alguien con el enlace puede borrar los datos de su navegador y firmar otra vez. Por eso quien hizo la tarjeta puede quitar cualquier firma.

## Los reportes

Un enlace puede acabar en malas manos. Pon en la página un botón «Reportar esta tarjeta» que cuente como máximo uno por conexión al día. Decide antes de publicarla quién revisa los reportes y cada cuánto. Ocultar una tarjeta debe poder hacerse en un solo paso y sin borrarla, por si fue un error.

## Cuándo se borra

- Un año después de cerrar, o a los 30 días si nadie firmó.
- En el momento, si lo pide quien la hizo.
- La limpieza puede hacerse cada vez que alguien crea una tarjeta nueva. No necesitas un proceso aparte.

Muestra la fecha en la tarjeta terminada y ofrece guardar la imagen.

## Cuando falla la señal

- Una firma a medias espera un día en ese teléfono.
- Sin señal, se queda en su sitio y se manda otra vez a los 2, 4 y 8 segundos, y en cuanto vuelve la conexión.
- Si el servidor contesta «ya firmaste» después de un corte, el primer intento sí entró: dala por buena.

## Pruébala antes de mandarla

1. Firma rápido con el dedo en un teléfono de verdad. Sin esquinas, y la página no se mueve.
2. Abre el enlace dentro de una app de mensajes, no solo en el navegador. Mucha gente la verá ahí.
3. Dos teléfonos firman a la vez. Quedan las dos firmas, en sitios distintos.
4. Cierra la tarjeta en un teléfono mientras otro firma. Al que llegó tarde se le avisa y no se guarda nada.
5. Cambia una letra del enlace. Debe decir que la tarjeta no existe, sin más detalles.
6. Intenta cerrar la tarjeta con el enlace de firmar. No debe ser posible.
7. Borra la tarjeta y revisa la base de datos: no deben estar ni la tarjeta ni sus firmas.

Esta guía se puede usar, cambiar y compartir gratis.
