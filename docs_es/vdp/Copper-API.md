# La API «Copper»

A partir de la versión 2.12.0, el VDP admite un conjunto de funciones inspiradas en los efectos «Copper» del Commodore Amiga. Para habilitar la API Copper, es necesario activar un indicador de función, lo cual se puede hacer utilizando `VDU 23, 0, &F8, &310; 0;`

Estos efectos funcionan en los modos de pantalla que utilizan una paleta para generar su salida de vídeo, es decir, los modos de 2, 4 y 16 colores.  No son compatibles con los modos de 64 colores, ya que estos tienen una paleta de salida fija.

Mediante el uso de esta API, es posible mostrar potencialmente los 64 colores que el Agon es capaz de generar en una sola pantalla cuando se encuentra en un modo de 2, 4 o 16 colores.

En su nivel más básico, esta API permite que diferentes áreas de la pantalla se muestren en distintos colores.  Esta técnica permite que los modos de pantalla de mayor resolución —que, de otro modo, se verían limitados a mostrar solo unos pocos colores— puedan mostrar una gama más amplia de colores.  Una versión de esta técnica se utilizó por primera vez en máquinas como el BBC Micro, en juegos como Revs y Elite.  Revs, por ejemplo, la utilizó para que el salpicadero del coche de carreras empleara una gama de colores diferente a la de la carretera, y para que la carretera utilizara una gama de colores diferente a la del cielo.  En total, Revs muestra 7 colores diferentes en pantalla a la vez, a pesar de que el modo de pantalla que utilizaba solo admitía 4 colores.

Cuando se combina con el mecanismo de callback VSYNC recientemente introducido, es posible cambiar automáticamente la lista de señales en cada fotograma, lo que permite conseguir una amplia gama de efectos. Esto se puede hacer completamente en el VDP sin que el programa principal tenga que enviar ningún comando adicional una vez que se ha configurado todo.  Por ejemplo, esto se puede utilizar para añadir compatibilidad con el flasheo de colores (similar al modo 2 del BBC Micro) o efectos de paleta animados que eran populares en el Amiga.

## Cómo funciona

En los modos de pantalla basados en paletas, el búfer de fotogramas de la pantalla se convierte sobre la marcha, mientras se lleva a cabo el escaneo VGA, fila por fila, en la señal de salida VGA.  Hasta la versión VDP 2.11.0, inclusive, solo se utilizaba una única paleta para la salida de la señal.  A partir de la versión VDP 2.12.0, la API de Copper permite definir varias paletas y establecer una «lista de señales» para determinar qué paletas deben utilizarse en el escaneo para las diferentes filas de la pantalla.

Básicamente, todas las operaciones de dibujo en modos de pantalla basados en paletas se realizan utilizando la paleta principal, la paleta con ID 0.  Las operaciones existentes de cambio de paleta solo afectarán a la paleta principal.

La API de Copper admite ID de paleta de 16 bits, por lo que, en principio, se podrían definir hasta 65 536 paletas.  Sin embargo, en la práctica nunca se deben definir tantas. Estas paletas se asignan en la memoria interna del VDP, por lo que existen límites prácticos en cuanto al número de paletas que se pueden definir.

Al cambiar el modo de pantalla, la lista de señales se restablece y todas las paletas se borran, quedando solo la paleta predeterminada.

## Comandos de la API de Copper

### Comando 0: Crear una paleta

`VDU 23, 0, &C4, 0, <paletteID>;`

Este comando crea una nueva paleta con el ID especificado.  La paleta será inicialmente una copia de la paleta 0.

Nota: este comando puede fallar si el VDP se queda sin memoria interna.

### Comando 1: Eliminar una paleta

`VDU 23, 0, &C4, 1, <paletteID>;`

Elimina la paleta con el ID especificado. Si la paleta se está utilizando actualmente en la lista de señales, se eliminará de dicha lista y sus entradas se sustituirán por las de la paleta 0.

Ejecutar este comando con el ID de paleta 0 no tendrá ningún efecto.

Si ejecutas este comando con el ID de paleta 65535, se eliminarán todas las paletas.

### Comando 2: Establecer una entrada de paleta

`VDU 23, 0, &C4, 2, <paletteID>; <index>, <red>, <green>, <blue>`

Cambia la entrada de la paleta especificada al valor RGB indicado.

El valor del índice es el índice de la entrada de la paleta que se va a modificar.  Este valor se reiniciará si es mayor que el número de entradas de la paleta.  Un modo de pantalla de 16 colores tiene entradas numeradas del 0 al 15, un modo de pantalla de 4 colores tiene entradas numeradas del 0 al 3 y un modo de pantalla de 2 colores tiene entradas numeradas del 0 al 1.  Si se intenta establecer una entrada de paleta en el índice 17, se establecerá la entrada en el índice 1, y así sucesivamente.

Los valores de color para este comando son valores de 8 bits, siendo 0 el más oscuro y 255 el más claro, es decir, en formato RGB888, conforme a la norma VDU 19.

Si este comando se utiliza con un identificador de paleta que aún no existe, intentará crear una nueva paleta con el identificador especificado.

### Comando 3: Establecer/Actualizar la lista de señales

`VDU 23, 0, &C4, 3, <bufferId>;`

Este comando se utiliza para establecer la lista de señales. La lista de origen debe almacenarse en un buffer, y el identificador del buffer se pasa como argumento a este comando. Solo se utiliza el primer bloque del buffer.

Una lista de señales se puede actualizar en cualquier momento, y la nueva lista de señales surtirá efecto de forma inmediata.

Se puede utilizar la [API de comandos en buffer](Buffered-Commands-API.md) para crear un buffer y rellenarlo con una lista de señales.

Una lista de señales de origen es un conjunto de pares de valores de 16 bits almacenados en un buffer, donde el primer valor es el recuento de filas y el segundo valor es el identificador de la paleta que se utilizará para esas filas.  Por lo tanto, una entrada individual tiene una longitud de 4 bytes.  Los valores de 16 bytes deben almacenarse en el buffer en formato little-endian.

Una lista de señales de origen puede tener cualquier longitud; las entradas se leen secuencialmente desde el buffer de origen. Si el número total de filas de la lista de señales es inferior al número de filas de la pantalla, se utilizará la última paleta de la lista de señales para las filas restantes.  Si la lista tiene más entradas que filas en la pantalla, se ignorarán los elementos sobrantes de la lista de señales.

La lista de señales de salida permanecerá vigente hasta que sea sustituida por una nueva lista de señales o hasta que se reinicie. Por lo tanto, una vez establecida la lista de señales, puedes hacer lo que quieras con el buffer.

Al establecer una lista de señales, ajustar el buffer de origen para que contenga valores diferentes y, a continuación, volver a establecer la lista de señales, se puede lograr una amplia gama de efectos.  Cuando se combinan con el mecanismo de devolución de llamada VSYNC, estos efectos pueden ejecutarse completamente dentro del VDP sin necesidad de involucrar al programa principal.

### Comando 4: Restablecer la lista de señales

`VDU 23, 0, &C4, 4`

Este comando restablece la lista de señales a su estado predeterminado, en el que se utiliza la paleta predeterminada para todas las filas.

## Uso de Copper para mostrar los 64 colores

Como se ha señalado anteriormente, la API de Copper permite definir varias paletas y establecer una lista de señales para determinar qué paletas deben utilizarse en la salida de imagen para las diferentes filas de la pantalla.  Esto permite, por tanto, acceder a los 64 colores en modos de pantalla que, de otro modo, solo mostrarían 2, 4 o 16 colores.

Todas las operaciones de dibujo en el búfer de fotogramas se realizan con normalidad, utilizando únicamente la paleta principal para las consultas de color.

Si deseas mostrar una imagen de mapa de bits en un modo de pantalla de 16 colores de forma similar al modo «Hold and Modify» de Amiga, puedes utilizar la API de Copper para configurar una lista de señales que muestre los 64 colores en la pantalla.  Sin embargo, los datos del mapa de bits se dibujarán como si la paleta principal fuera la única en uso.  Por lo tanto, tendrás que preparar tu mapa de bits utilizando valores de píxel que se correspondan con las entradas de la paleta principal y, a continuación, preparar paletas y una lista de señales para cambiar los colores durante el escaneo.

## Interacciones con los sprites

Los sprites de software se dibujan en el framebuffer utilizando la paleta principal, por lo que su aspecto en pantalla se verá afectado por la lista de señales.

Los sprites de hardware, por su parte, no se dibujan en el búfer de fotogramas, por lo que no se ven afectados por la lista de señales. Se muestran en sus colores naturales utilizando los 64 colores disponibles del Agon.
