# Fuente integrada del sistema Agon

La fuente integrada se basa en la página de códigos 1252 de Windows, también conocida como «windows-1252». La fuente incluye varias modificaciones, entre ellas caracteres adicionales que se añadieron para admitir los símbolos del teletexto. Los caracteres del rango 0-31 y 127 no se pueden mostrar directamente, ya que tienen un significado como caracteres de control para el VDP. Para acceder a ellos, es necesario utilizar los códigos especiales que se describen a continuación. Los símbolos que ocupan el rango 0-31 solo se incluyen a partir de la versión VDP 2.15 y están alineados con la versión «gráfica ampliada» de la página de códigos, de nuevo con algunas modificaciones menores. Los palos de las cartas se añadieron para aprovechar los caracteres que ya estaban disponibles en las ampliaciones del teletexto.

## Visualización y reprogramación de los caracteres no imprimibles del rango 0-31 y 127
Los caracteres del rango 0-31 y 127 se consideran caracteres de control y, cuando se imprimen directamente, todos tienen un significado para el VDP que le hace realizar acciones concretas, como [Comandos VDU](./VDU-Commands.md). Para visualizar un carácter de ese rango, tendrás que «escapar» dicho carácter (a partir de la versión 2.3 del VDP) utilizando la secuencia `VDU 27` [secuencia](./VDU-Commands.md#vdu-27), o, a partir de la versión 2.9 del VDP, utilizar el «buffer de impresión» `VDU 23, 0, &9B, bufferId;` [método](./System-Commands.md#vdu-23-0-9b), que mostrará sin procesar todos los símbolos del buffer, incluyendo el tratamiento de todos los caracteres de control como imprimibles según se definen en la fuente actual.

Del mismo modo, la reprogramación individual de caracteres en el rango 0-31 no se puede realizar mediante la secuencia habitual `VDU 23, char_no, b1, b2, b3, b4, b5, b6, b7, b8`; sin embargo, a partir de la versión 2.3 del VDP, se pueden redefinir individualmente utilizando la secuencia `VDU 23, 0, &90, n, b1, b2, b3, b4, b5, b6, b7, b8` [secuencia](./System-Commands.md#vdu-23-0-90). Estos caracteres también pueden reprogramarse sustituyendo toda la fuente, tal y como se describe en las secuencias de [Gestión de fuentes](./Font-API.md#vdu-23-0-95-font-management) que figuran a continuación.

## Conjunto de caracteres de la fuente del sistema
La fuente predeterminada del sistema es de 8 píxeles por 8 píxeles; por lo tanto, todos los caracteres de la tabla siguiente caben en una cuadrícula de 8x8 píxeles.

![mapa de fuentes](../images/agon_default_font.png)

# VDU 23, 0 y 95: Gestión de fuentes

A partir de Console8 VDP 2.8.0, el VDP dispone ahora de una API que permite cargar diferentes fuentes en el VDP y utilizarlas en tu Agon.  Por el momento, el VDP solo admite fuentes monoespaciadas, cada una de ellas en un único tamaño.  Es posible que en futuras versiones de esta API se introduzca la compatibilidad con fuentes de ancho variable y la visualización de texto en diferentes tamaños.

Al igual que con otras API, los datos de las fuentes se almacenan en buffers que se envían al VDP mediante la [API de comandos en búfer](Buffered-Commands-API.md).

Por lo general, al seleccionar una fuente para utilizarla, tendrás que cargar los datos de la fuente en un buffer del VDP y, a continuación, indicar que dicho buffer contiene una fuente.  Una vez hecho esto, la fuente se puede seleccionar y utilizar para dibujar texto en la pantalla.  La fuente del sistema siempre estará disponible y se puede utilizar seleccionando la fuente -1 (65535).

Puedes definir tantas fuentes diferentes en el VDP como bufferes tengas disponibles, y puedes cambiar entre ellas según sea necesario.  La selección de la fuente está vinculada al cursor seleccionado actualmente, por lo que puedes elegir fuentes diferentes para el cursor gráfico y el cursor de texto.

Los comandos de la API de fuentes son los siguientes:

### `VDU 23, 0, &95, 0, bufferId; flags`: Seleccionar fuente

Selecciona una fuente para dibujar texto.

El `bufferId` aquí debe hacer referencia a un buffer que se haya cargado en el VDP y se haya marcado como fuente mediante `VDU 23, 0, &95, 1, <args>`, tal y como se describe a continuación, o a -1 (65535) para la fuente del sistema.

El parámetro `flags` es un campo de bits que se puede utilizar para especificar opciones para la fuente. Se admiten las siguientes banderas (flags):

| Bit | Descripción |
| --- | ----------- |
| 0   | Ajusta la posición del cursor para garantizar que la línea de base del texto quede alineada |
| 1-7 | Reservado para uso futuro |

Si deseas cambiar la fuente dentro de una línea de texto, debes utilizar la configuración de banderas `1`.  De este modo, se utilizarán los datos de la fuente para garantizar que la posición del cursor se desplace de forma que la línea de base del texto permanezca alineada.

Al cambiar la fuente al inicio de una nueva línea, debes utilizar la configuración de indicadores `0`; de lo contrario, el texto podría solaparse con la línea anterior.

### `VDU 23, 0, &95, 1, bufferId; width, height, ascent, flags`: Crear fuente a partir de un buffer

Este comando se utiliza para marcar un buffer como contenedor de datos de fuente. El `bufferId` debe hacer referencia a un buffer que se haya cargado en el VDP y que contenga datos de fuente.  Los parámetros `width` y `height` indican el ancho y la altura de cada carácter de la fuente en píxeles, y `ascent` es la distancia en píxeles desde la parte superior del carácter hasta la línea de base.

El parámetro `flags` está reservado para uso futuro y debe establecerse en 0. En el futuro se utilizará para indicar fuentes de ancho variable y otras propiedades de las fuentes.

Se supone que los datos de la fuente son un bloque contiguo de datos, un carácter cada vez, con 256 definiciones de caracteres completas, desde el carácter 0 hasta el 255. El buffer pasado a este comando debe contener un único bloque de datos de un tamaño adecuado para la fuente.  Si los datos se han cargado en varias partes, deben concatenarse en un único bloque antes de llamar a este comando, utilizando los comandos adecuados de la API de comandos en buffer.

Las fuentes son monocromáticas y se supone que los datos se presentan de un carácter a la vez.  Cada carácter se almacena en un formato alineado por bytes, en el que cada fila de un carácter se almacena en un número de bytes igual a `(width + 7) / 8`, con sus píxeles organizados con el bit más significativo primero, y con tantas filas como indique el valor de `height`.  «El bit más significativo primero» significa que el píxel situado más a la izquierda del carácter se almacena en el bit más significativo del primer byte, por lo que una fuente de 6 píxeles de ancho se almacenaría en los bits 7-2, ignorándose los bits 1 y 0 al renderizar la fuente.

### `VDU 23, 0, &95, 2, bufferId; field, value;`: Establecer o ajustar la propiedad de una fuente

Permite establecer o ajustar las propiedades de una fuente que se haya creado mediante `VDU 23, 0, &95, 1, <args>`.  El parámetro `bufferId` debe hacer referencia a un buffer que haya sido marcado como contenedor de datos de fuente.

El parámetro `field` indica la propiedad que se va a establecer, y el parámetro `value` es el valor al que se va a establecer.  Aunque el `value` debe enviarse como un valor de 16 bits, la mayoría de los campos solo utilizarán los 8 bits menos significativos del valor enviado.  Se admiten los siguientes campos:

| Campo | Descripción |
| ----- | ----------- |
| 0 | ancho |
| 1 | altura |
| 2 | ascendente |
| 3 | banderas (flags) |
| 4 | buffer para punteros de caracteres (para fuentes de ancho variable) * |
| 5 | tamaño en puntos (por defecto, 0) * |
| 6 | sangría interior (por defecto, 0) * |
| 7 | sangría exterior (por defecto, 0) * |
| 8 | grosor (por defecto 400) * |
| 9 | conjunto de caracteres (por defecto 255) * |
| 10    | página de códigos (por defecto 1252) * |

Los campos 0-4 se corresponden directamente con los parámetros pasados a `VDU 23, 0, &95, 1, <args>`.

\* Ten en cuenta que, a partir de la versión 2.8.0 de VDP, aunque se pueden establecer datos para estos campos, su configuración no afectará a la representación de la fuente. Están reservados para uso futuro.

### `VDU 23, 0, &95, 3, bufferId; [<args>]`: Reservado

Esta función está reservada para uso futuro y no debe utilizarse por el momento.

(La intención es que se utilice para establecer el nombre de la fuente.)

### `VDU 23, 0, &95, 4, bufferId;`: Borrar/Eliminar fuente

Elimina una fuente que se haya creado mediante `VDU 23, 0, &95, 1, <args>`.  El parámetro `bufferId` debe hacer referencia a un buffer que se haya marcado como contenedor de datos de fuente.

Nota: Esto no elimina el buffer en sí, solo la definición de la fuente.  Los datos permanecen intactos en el buffer y pueden reutilizarse para crear una nueva fuente si se desea.

### `VDU 23, 0, &95, 5, bufferId;`: Copiar la fuente del sistema a un buffer

Copia los datos de la fuente del sistema a un buffer y crea una nueva definición de fuente para ella.

El buffer indicado en `bufferId` se borrará primero y, a continuación, se copiarán en él los datos de la fuente del sistema.  A continuación, el buffer se marcará como contenedor de datos de fuente y podrá utilizarse como fuente del mismo modo que cualquier otra.

Este comando te permitirá realizar múltiples copias de la fuente del sistema, que luego podrán modificarse de forma independiente entre sí utilizando la API de comandos de buffer.

