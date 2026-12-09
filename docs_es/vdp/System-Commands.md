# Comandos del sistema VDP

`VDU 23, 0` está reservado para los comandos enviados al VDP. Estos son, en su mayoría, exclusivos del Agon y se utilizan para acceder a algunas de las funciones más sofisticadas del VDP.

Algunos de los comandos se utilizan para funciones del sistema operativo y, por lo general, las aplicaciones de usuario no necesitarán utilizarlos, mientras que otros permiten acceder a funciones que las aplicaciones sí querrán utilizar.

Ten en cuenta que no todas las versiones del VDP admiten el conjunto completo de comandos.  En la siguiente lista se utilizan los siguientes símbolos para indicar qué versiones del VDP admiten cada comando:

 \* Requiere VDP 1.03 o superior<BR>
 \** Requiere VDP 1.04 o superior<BR>
 § Requiere Console8 VDP 2.3.0 o superior<BR>
 §§ Requiere Console8 VDP 2.4.0 o superior<BR>
 §§§ Requiere Console8 VDP 2.6.0 o superior<BR>
 §§§§ Requiere Console8 VDP 2.7.0 o superior<BR>
 §§§§§ Requiere Console8 VDP 2.8.0 o superior<BR>
 §§§§§§ Requiere Console8 VDP 2.9.0 o superior<BR>
 §§§§§§§ Requiere Console8 VDP 2.12.0 o superior<BR>
 §§§§§§§§ Requiere Console8 VDP 2.14.0 o superior<BR>

Los comandos comprendidos entre &80 y &89 devolverán sus datos al eZ80 a través del [protocolo serie VDP](#vdp-serial-protocol).

Nota:

- Antes de la versión MOS 1.03, los comandos del subconjunto que admitía se indexaban a partir de &00, no de &80. Por ejemplo, `VDU 23, 0, &02` para solicitar la posición del cursor.  Los comandos del rango &00-&7F se utilizaban en los sistemas Acorn para controlar el hardware del monitor; por lo tanto, para evitar conflictos y permitir la posibilidad de admitir algunos de esos comandos, los comandos de Agon se reindexaron a partir de &80.


## `VDU 23, 0, &0A, n`: Establecer la línea de inicio y el aspecto del cursor de texto §§§§

Este comando define la línea de inicio (o fila) del cursor de texto y su apariencia.  Los bits 0-4 definen la línea de inicio del cursor, y los bits 5-6 definen la apariencia del cursor.  El significado de los bits de apariencia es el siguiente:

| Bit 6 | Bit 5 | Significado |
| ----- | ----- | ------- |
| 0 | 0 | Fijo |
| 0 | 1 | Apagado |
| 1 | 0 | Parpadeo rápido |
| 1 | 1 | Parpadeo lento |

Por defecto, la línea de inicio es cero y el aspecto del cursor es un parpadeo lento.

Este comando funciona junto con `VDU 23, 0, &0B, n`, `VDU 23, 0, &8A, n`, y `VDU 23, 0, &8B, n` para definir cómo se dibujará el cursor en pantalla.

La línea de inicio del cursor debe ser inferior a la altura actual de la fuente (que actualmente es de 8 píxeles y no se puede ajustar).

La compatibilidad con este comando se introdujo en Console8 VDP 2.7.0.  Su comportamiento es compatible con los comandos equivalentes del Acorn BBC Micro y RISC OS.


## `VDU 23, 0, &0B, n`: Establecer la línea final del cursor de texto §§§§

Esto define la línea final del cursor de texto. El cursor que se muestre se dibujará desde la línea inicial hasta la línea final. La línea final debe ser mayor que la línea inicial y menor que la altura actual de la fuente.

Junto con la línea inicial, este comando define el tamaño vertical del cursor.

Si las líneas de inicio y fin son iguales, el cursor se dibujará como una línea horizontal. Si el valor de la línea de fin es menor que el de la línea de inicio, el cursor no se dibujará. Si se especifica un valor mayor que la altura actual de la fuente, el cursor se dibujará hasta el final de dicha altura.


## `VDU 23, 0, &80, n`: Sondeo general {#vdu-23-0-80}

Este comando devolverá `n` a MOS (véase [Protocolo serie VDP](#vdp-serial-protocol))

Este comando lo utilizan MOS y el VDP para sincronizarse entre sí durante el proceso de arranque del sistema.  No está pensado para ser utilizado por aplicaciones.

## `VDU 23, 0, &81, n`: Establecer la configuración regional del teclado

Establece el teclado en una configuración regional o formato determinado. Se admiten las siguientes configuraciones regionales:

| Configuración regional | Descripción |
| ------ | ----------- |
| 0 | Reino Unido |
| 1 | EE. UU. |
| 2 | Alemán |
| 3 | Italiano |
| 4 | Español |
| 5 | Francés |
| 6 | Belga |
| 7 | Noruego |
| 8 | Japonés ** |
| 9 | Internacional de EE. UU. ** |
| 10 | Internacional de EE. UU. (alternativo) ** |
| 11 | Suizo-alemán ** |
| 12 | Suizo-francés ** |
| 13 | Danés ** |
| 14 | Sueco ** |
| 15 | Portugués ** |
| 16 | Portugués brasileño § |
| 17 | Dvorak § |

Cualquier otro valor se interpretará como Reino Unido.

## `VDU 23, 0, &82`: Solicitar la posición del cursor de texto

Este comando devolverá la posición actual del cursor de texto a MOS. Una vez devuelta la posición del cursor, los datos de la posición del cursor de texto dentro de las [variables de estado del sistema de MOS](../mos/API.md#sysvars) se actualizarán para reflejar la posición actual del cursor.

## `VDU 23, 0, &83, x; y;`: Obtener el código ASCII del carácter en la posición x, y {#vdu-23-0-83}

Este comando devuelve a MOS el código ASCII del carácter situado en la posición de carácter indicada.  Existe un comando correspondiente, `VDU 23, 0, &93, x; y;`, que funciona en el sistema de coordenadas gráficas.

Este comando funciona comparando los píxeles de la pantalla en la posición indicada con la fuente seleccionada actualmente, utilizando el color de texto seleccionado en ese momento.  Esto significa que puede que no siempre sea preciso o que no siempre funcione correctamente.  Redefinir los caracteres de la fuente del sistema después de que se hayan dibujado, cambiar la fuente, modificar las definiciones de los caracteres dentro de la fuente seleccionada o cambiar el color del texto puede provocar que este comando falle.

Este comando no reconocerá los caracteres que se hayan asignado a mapas de bits mediante `VDU 23, 0, &92, char, bitmapId;`.

A partir de VDP 2.15, al llamar a este comando se establecerá la variable de sistema ["último carácter leído"](./VDP-Variables.md#last-char)] en el carácter que se haya leído, o se establecerá en cero si no se ha podido leer el carácter.

## `VDU 23, 0, &84, x; y;`: Obtener el color del píxel en la coordenada gráfica x, y {#vdu-23-0-84}

Este comando devolverá a MOS el color del píxel situado en la posición de coordenadas gráficas indicada. La variable de sistema correspondiente [variables del sistema MOS](../mos/API.md#sysvars) se actualizarán para reflejar el color del píxel leído.

A partir de la versión 2.15 del VDP, al llamar a este comando se establecerán las diversas variables del VDP denominadas ["último color"](./VDP-Variables.md#last-colour) en las coordenadas utilizadas para este comando y en el color que se ha leído.  Establecerá los valores de color en cero si no se ha podido leer el píxel.  También se activará un evento de «píxel leído», lo que permitirá que las [callbacks](./Buffered-Commands-API.md#command-80) puedan modificar los datos que se envían a MOS.

## `VDU 23, 0, &85, channel, command, <args>`: Comandos de audio

Envía un comando a la [API de audio mejorada del VDP](Enhanced-Audio-API.md) **

Antes de la versión 1.04 del VDP, este comando solo podía realizar lo que ahora es el comando de audio cero, que reproduce una nota en un canal.

## `VDU 23, 0, &86`: Obtener las dimensiones de la pantalla y la información del modo

Devuelve las dimensiones de la pantalla a MOS indicando al VDP que envíe un paquete de información del modo. Por lo general, las aplicaciones no deberían necesitar llamar a esta función, ya que esta información se envía automáticamente a MOS cuando se cambia el modo de pantalla. El paquete de información del modo incluye los siguientes datos:
* Altura y anchura de la pantalla en píxeles
* Altura y anchura del área de visualización en caracteres
* Modo de vídeo
* Profundidad de color

## `VDU 23, 0, &87`: Control del RTC *

Este comando controla el reloj en tiempo real (RTC) del VDP de Agon.

- `VDU 23, 0, &87, 0`: Leer el RTC
    - se enviará un paquete de datos a MOS con los datos actuales del RTC, y las [variables del sistema de MOS](../mos/API.md#sysvars) se actualizarán en consecuencia

- `VDU 23, 0, &87, 1, y, m, d, h, m, s`: Configurar el RTC
    - configura el RTC con el año, mes, día, hora, minuto y segundo especificados
    - el valor del año se utiliza como un valor de 8 bits con signo y se interpreta como un desplazamiento respecto a 1980
    - si el año resultante es anterior a 1970, el comando se ignorará

## `VDU 23, 0, &88, delay; rate; led`: Control del teclado *

Este comando controla el retardo de repetición del teclado, la frecuencia de repetición y el estado del LED.

Solo se admiten valores de retardo entre 250 y 1000, que representan el tiempo en milisegundos antes de que la tecla comience a repetirse.

El valor de la frecuencia representa el tiempo entre repeticiones de teclas y se expresa en milisegundos. Se admiten valores entre 33 y 500.

El valor del LED es una máscara de bits que controla el estado de los LED del teclado.  Se definen los siguientes bits:

| Bit | Nombre | Significado |
| --- | ---- | ------- |
| 0 | Bloq Despl. | Si está activado, el LED de Bloq Despl. se encenderá. Si está desactivado, se apagará. |
| 1 | Bloq Mayús | Si está activado, el LED de Bloq Mayús se encenderá. Si está desactivado, se apagará. |
| 2 | Bloq Num | Si está activado, el LED de Bloq Num se encenderá. Si está desactivado, permanecerá apagado. |

## `VDU 23, 0, &89, command, [<args>]`: Control del ratón **

Los comandos que comienzan por `VDU 23, 0, &89` están reservados para el control del ratón y se implementan a partir de la versión VDP 1.04.

### `VDU 23, 0, &89, 0`: Activar el ratón {#enable-mouse}

Activa el ratón.

Si este comando se ejecuta correctamente, se mostrará en pantalla el cursor del ratón seleccionado actualmente, y los movimientos del ratón darán lugar al envío de información de actualización del ratón a MOS. Al habilitar el ratón por primera vez, se mostrará el cursor predeterminado.

Si no hay ningún ratón conectado, este comando no tendrá ningún efecto.

### `VDU 23, 0, &89, 1`: Desactivar el ratón

Desactiva el cursor del ratón y deja de enviar paquetes de datos del ratón a MOS.

### `VDU 23, 0, &89, 2`: Restablecer el ratón {#reset-mouse}

Restablece el sistema del ratón, recuperando la configuración predeterminada.

Nota: este comando no restablece el cursor del ratón seleccionado.  Si el reinicio se realiza correctamente, el ratón se activará y se mostrará el cursor del ratón.

### `VDU 23, 0, &89, 3, cursorId;`: Seleccionar un cursor de ratón {#select-mouse-cursor}

Cambia el cursor del ratón por el ID de cursor indicado.

Nota: Este comando solo funcionará si el ratón se ha [activado](#enable-mouse) correctamente.

Si intentas seleccionar un ID de cursor no válido (es decir, un cursor que no existe), el cursor del ratón se ocultará, pero el sistema recordará el cursor seleccionado anteriormente.  El cursor anterior volverá a mostrarse si ejecutas el comando [enable](#enable-mouse) o [reset](#reset-mouse).  Dado que el sistema admite [cursores definidos por el usuario](./Bitmaps-API.md#mouse-cursor), para ocultar explícitamente el cursor del ratón debes utilizar un ID de cursor de `65535`.

Hay varios cursores de ratón del sistema disponibles para su uso.  Estos se han heredado de FabGL y están numerados del 0 al 18.  La columna «Cursor» de la tabla siguiente muestra el nombre de FabGL para cada cursor.

| ID | Cursor | Descripción |
| -- | ------ | ----------- |
| 0  | PointerAmigaLike | Puntero de ratón de 11x11, similar al de Amiga, en color (por defecto) |
| 1  | PointerSimpleReduced | Puntero de ratón de 10x15 |
| 2  | PointerSimple | Puntero de ratón de 11x19 |
| 3  | PointerShadowed | Puntero de ratón con sombra de 11x19 |
| 4  | Pointer | Puntero de ratón de 12x17 |
| 5  | Pen | Lápiz de 16x16 |
| 6  | Cross1 | Cruz de 9x9 |
| 7  | Cross2 | Cruz de 11x11 |
| 8  | Point | Punto de 5x5 |
| 9  | LeftArrow | Flecha izquierda de 11x11 |
| 10 | RightArrow | Flecha derecha de 11x11 |
| 11 | FlechaAbajo | 11x11 flecha abajo |
| 12 | FlechaArriba | 11x11 flecha arriba |
| 13 | Mover | 19x19 mover |
| 14 | Cambiar tamaño 1 | 12x12 cambiar tamaño orientación 1 |
| 15 | Cambiar tamaño 2 | 12x12 cambiar tamaño orientación 2 |
| 16 | Cambiar tamaño 3 | 11x17 cambiar tamaño orientación 3 |
| 17 | Cambiar tamaño 4 | Cambiar tamaño 17x11, orientación 4 |
| 18 | Introducción de texto | Introducción de texto 7x15 |

Se pueden añadir cursores adicionales utilizando [`VDU 23, 27, &40, hotX, hotY`](./Bitmaps-API.md#mouse-cursor), lo que te permitirá crear un cursor de ratón personalizado utilizando un mapa de bits. Una vez definido tu nuevo cursor, podrás seleccionarlo mediante este comando. Ten en cuenta que los cursores de ratón integrados en el sistema no se pueden anular.

Aunque este comando solo funcionará si el ratón se ha [activado](#enable-mouse) correctamente, es posible mostrar un cursor de ratón sin que haya un ratón conectado o activado configurando la [variable VDP](./VDP-Variables.md#mouse-vars) equivalente con el ID del cursor deseado.

A partir de la versión 2.15.0 de VDP, los cursores del ratón se dibujan mediante el sistema de sprites de hardware. Esto mejora considerablemente su rendimiento y apariencia, por lo que siempre se dibujarán a todo color, independientemente del modo de pantalla que se utilice.  Sin embargo, esto significa que los cursores del ratón solo pueden utilizar mapas de bits en formato RGBA8888 o RGBA2222, por lo que los mapas de bits monocromáticos o de máscara ya no son compatibles con los cursores del ratón.

### `VDU 23, 0, &89, 4, x; y;`: Establecer la posición del cursor del ratón

Mueve explícitamente el cursor del ratón a una posición determinada en la pantalla.

Este comando funciona tanto si el ratón está activado como si no, e incluso funcionará si el ratón no es visible.

### `VDU 23, 0, &89, 5, x1; y1; x2; y2;`: Reservado

Este comando está reservado para uso futuro.  Aún no está implementado.

(Cuando se implemente, establecerá el área del ratón, lo que restringirá el cursor del ratón a una zona determinada de la pantalla.  El cursor del ratón no podrá salir de esta zona.)

### `VDU 23, 0, &89, 6, sampleRate`: Establecer la frecuencia de muestreo del ratón

Establece la frecuencia a la que se muestrearán los datos del ratón.  La frecuencia indicada es el número de muestras por segundo.  La frecuencia predeterminada es 60.

Las frecuencias de muestreo válidas son 10, 20, 40, 60, 80, 100 y 200 (muestras/seg.).  Se ignorarán cualquier otro valor.

### `VDU 23, 0, &89, 7, resolution`: Establecer la resolución del ratón

Establece la resolución del ratón. Se admiten valores en el rango de 0 a 3, o 255 (-1) para seleccionar la resolución predeterminada. La resolución predeterminada es 2.

Se admiten las siguientes resoluciones:

| Valor | Resolución |
| ----- | ---------- |
| 0 | 1 recuento por mm (25 ppp) |
| 1 | 2 recuentos por mm (50 ppp) |
| 2 | 4 recuentos por mm (100 ppp) (predeterminada) |
| 3 | 8 recuentos por mm (200 ppp) |

### `VDU 23, 0, &89, 8, scaling`: Establecer el factor de escala del ratón

Establece el factor de escala del ratón.  Solo se admiten los valores `1` y `2` para indicar una escala de 1:1 o 1:2.  Además, se puede enviar el valor `0` para indicar la escala «predeterminada», que es 1:1.

### `VDU 23, 0, &89, 9, acceleration;`: Configurar la aceleración del ratón

Esto establece el factor de aceleración del ratón en un valor de 16 bits. Si se establece el valor en `0`, se utilizará la aceleración por defecto, que es 180. El rango recomendado para este valor es de 0 a 2000.

### `VDU 23, 0, &89, 10, wheelAcceleration; wheelAccHighByte`: Configurar la aceleración de la rueda del ratón (admite un valor de 24 bits)

Establece el factor de aceleración de la rueda en un valor de 24 bits. Si se establece el valor en `0`, se utilizará la aceleración predeterminada, que es 60000. El rango recomendado para este parámetro es de 0 a 100000.

### Paquetes de datos del ratón

Los paquetes de datos del ratón se envían en respuesta a todos los comandos anteriores y, si el ratón está habilitado, cada vez que se mueve.  Esto garantiza que los datos del ratón se actualicen constantemente en [MOS sysvars](../mos/API.md#sysvars).


## `VDU 23, 0, &8A, n`: Establecer la columna inicial del cursor §§§§

Este comando define la columna de píxeles inicial del cursor de texto. El cursor mostrado se dibujará desde la columna inicial hasta la columna final. La columna inicial puede establecerse en cualquier valor, pero para que el cursor sea visible debe ser menor que el ancho actual de la fuente. El valor por defecto es 0.

Los sistemas Acorn no permitían ajustar directamente el número de columnas utilizadas por el cursor, por lo que este comando no es compatible con dichos sistemas y constituye una extensión específica de Agon.

Este comando define la columna final (en píxeles) del cursor. El cursor que se muestre se dibujará desde la columna inicial hasta la columna final. La columna final puede establecerse en cualquier valor, pero para que el cursor sea visible debe ser mayor que la columna inicial y menor que el ancho de la fuente actual.  El valor por defecto es 255, lo que, junto con el valor por defecto de la columna inicial, garantiza que el cursor ocupe todo el ancho de la fuente seleccionada actualmente.

Junto con la columna inicial, este comando define el ancho del cursor.

Si los valores de las columnas inicial y final son iguales, el cursor se dibujará como una línea vertical.  Si se especifica un valor mayor que el ancho de la fuente actual, el cursor se dibujará hasta el final del ancho de la fuente.

Los sistemas Acorn no admitían el ajuste directo del número de columnas utilizadas por el cursor, por lo que este comando no es compatible con dichos sistemas y constituye una extensión específica de Agon.

Este comando desplazará el cursor de texto el número de píxeles indicado en las direcciones X e Y.  El objetivo principal de este comando es permitir pequeños ajustes en la posición del cursor de texto para facilitar funciones de dibujo de texto como los superíndices, los subíndices y el kerning manual.

Se respetará el comportamiento normal de desplazamiento y ajuste del cursor, en función del comportamiento del cursor establecido actualmente.

## `VDU 23, 0, &90, n, b1, b2, b3, b4, b5, b6, b7, b8`: Redefinir el carácter n (0-255) con 8 bytes de datos § {#vdu-23-0-90}

Este comando funciona de forma idéntica a `VDU 23, n, b1, b2, b3, b4, b5, b6, b7, b8`, pero permite redefinir también los caracteres del 0 al 31.

Nota: a partir de Console8 VDP 2.8.0, este comando solo funcionará si la fuente seleccionada actualmente es la fuente del sistema.

## `VDU 23, 0, &91`: Restablecer todos los caracteres de la fuente del sistema a su definición original § {#vdu-23-0-91}

Este comando restablecerá todos los caracteres de la fuente del sistema a sus definiciones originales.

## `VDU 23, 0, &92, char, bitmapId;`: Asignar el carácter «char» al ID de mapa de bits que se va a mostrar §§ {#vdu-23-0-92}

Este comando asigna un carácter a un mapa de bits. El ID de mapa de bits proporcionado debe corresponder a un mapa de bits válido en un ID de buffer de 16 bits. El objetivo de este comando es permitir un dibujo rápido y eficiente de mapas de bits en la pantalla, al permitir que se dibujen como caracteres.

Se puede utilizar cualquier número de carácter, incluidos los del rango 0-31 o el rango alfabético habitual. Esto podría utilizarse, por ejemplo, para crear una fuente de color personalizada.  Alternativamente, podría utilizarse con caracteres del rango 128-255 para definir un conjunto de mosaicos gráficos personalizado, similar a PETSCII pero en color.

Cuando se ha asignado un carácter para que utilice un mapa de bits, este se utilizará en lugar de dicho carácter y se dibujará en la posición actual del cursor de texto, situando la esquina inferior izquierda del mapa de bits en la posición del cursor. A continuación, la posición del cursor se desplazará hacia la derecha un ancho de carácter, y _no_ un ancho del mapa de bits.

Este último punto es importante.  Significa que, si utilizas un mapa de bits más grande que un carácter, el siguiente carácter se superpondrá al mapa de bits.  Del mismo modo, los mapas de bits más altos que un carácter sobrescribirán la línea de texto situada encima del cursor actual.  Esto puede utilizarse para crear algunos efectos interesantes, pero también puede ser una fuente de errores visuales si no se tiene cuidado.  Si utilizas mapas de bits de gran tamaño, puede resultar útil emplear la función `VDU 9` para avanzar un carácter adicional.

Los mapas de bits asignados a caracteres de esta forma se trazan utilizando el modo de pintura GCOL de primer plano actual.

## `VDU 23, 0, &93, x; y;`: Obtener el código ASCII del carácter en la posición gráfica x, y §§§§§ {#vdu-23-0-93}

Este comando devuelve a MOS el código ASCII del carácter situado en la posición gráfica indicada. Este comando es similar a `VDU 23, 0, &83, x; y;`, pero utiliza las coordenadas del sistema de coordenadas gráficas seleccionado actualmente. La posición corresponde a la esquina superior izquierda del carácter.

Este comando funciona comparando los píxeles de la pantalla en la posición indicada con la fuente seleccionada actualmente, utilizando el color de texto seleccionado en ese momento.  Esto significa que puede que no siempre sea preciso o que no siempre funcione correctamente.  Redefinir los caracteres de la fuente del sistema después de que se hayan dibujado, cambiar la fuente, modificar las definiciones de los caracteres dentro de la fuente seleccionada o cambiar el color del texto puede provocar que este comando falle.

Este comando no reconocerá los caracteres que se hayan asignado a mapas de bits mediante `VDU 23, 0, &92, char, bitmapId;`.

## `VDU 23, 0, &94, n`: Lee la entrada n de la paleta de colores (devuelve un paquete de datos de color de píxel) §§ {#vdu-23-0-94}

Este comando devolverá a MOS el color de la entrada de la paleta indicada. Estos datos se envían mediante un paquete de datos de «píxel de pantalla». La variable de sistema MOS correspondiente [MOS sysvars](../mos/API.md#sysvars)] relacionada con el color del píxel de pantalla se actualizará para reflejar la entrada de la paleta leída.

El sistema VDP de Agon admite una paleta de 64 colores, por lo que los valores comprendidos entre 0 y 63 devolverán datos sobre esa entrada de la paleta. También se admiten los siguientes valores especiales:

| Valor | Descripción |
| ----- | ----------- |
| 128 | El color de primer plano actual del texto |
| 129 | El color de fondo actual del texto |
| 130 | El color de primer plano actual de los gráficos |
| 131 | El color de fondo actual de los gráficos |

No se reconocerá ningún otro valor de color y no se enviará ninguna respuesta.

Cabe señalar que, antes de la versión 2.7 de Console8 VDP.0, al leer las entradas de la paleta para los colores actuales del texto y los gráficos, el paquete de datos devuelto reflejaba el número de color `n` enviado a este comando, en lugar de responder con el número de color real de la paleta correspondiente a ese color.  A partir de Console8 VDP 2.7.0 se devuelve el número de color real de la paleta.

A partir de la versión VDP 2.15, al llamar a este comando se establecerá la variables VDP del [último color](./VDP-Variables.md#last-colour) al color que se haya leído, o las establecerá en cero si no se ha podido leer el píxel.  Las variables de coordenadas X e Y del último color se establecerán en 32768.

## `VDU 23, 0, &95, <command>, [<args>]`: Comandos de gestión de fuentes §§§§§

Este comando se utiliza para gestionar las fuentes en tu sistema. Para obtener más información, consulta la [documentación de la API de fuentes](Font-API.md).

## `VDU 23, 0, &96, <flags>, <bufferId>;`: Establecer una matriz de transformación afín §§§§§§

En el momento de redactar este documento, este comando es experimental y está sujeto a cambios.  Para habilitarlo, debes activar el indicador de la función de transformación afín mediante el comando `VDU 23, 0, &F8, 1; 1;`.

Este comando indica al sistema gráfico que utilice una matriz de transformación afín contenida en el buffer especificado para los comandos de dibujo posteriores.  Esto permite la transformación de los gráficos al dibujarlos de diversas formas, incluyendo el escalado, la rotación y la traslación.

El campo `flags` se utiliza para indicar qué partes del sistema gráfico deben utilizar la matriz. Se admiten las siguientes banderas (flags):

| Bit | Nombre | Descripción |
| --- | ---- | ----------- |
| 0   | Mapa de bits | Aplica la matriz a los comandos de dibujo de mapas de bits |
| 1-7 | Reservado | Reservado para uso futuro |

El campo `bufferId` indica qué buffer contiene los datos de la matriz que se van a utilizar. Se supone que la matriz es una matriz de 3x3 con valores de punto flotante de 32 bits, almacenados en orden de bytes «little-endian».  Dado que la creación y manipulación de datos de coma flotante no está soportada en el eZ80, se proporcionan varias opciones como parte de la [API de comandos en buffer](Buffered-Commands-API.md) para permitir la creación y manipulación de estas matrices.

El conjunto `bufferId` se utiliza como referencia para la matriz.  Si existe una matriz en el buffer, se utilizará una copia de la misma para todas las operaciones de dibujo aplicables cuando se realicen; de lo contrario, las operaciones de dibujo se llevarán a cabo como si no se hubiera establecido ninguna matriz.  Si se modifica una matriz después de haberla establecido, se utilizará la nueva matriz para las operaciones de dibujo posteriores.

Al establecer `bufferId` en 65535 (o -1), se borrará la matriz y las operaciones de dibujo posteriores no se transformarán.

Ten en cuenta que, cuando se configura una transformación afín para aplicarse al dibujar mapas de bits, la transformación siempre se aplica como si la esquina superior izquierda del mapa de bits fuera el «punto de origen» de la transformación. Por lo tanto, si se configura una transformación afín para que solo realice una rotación, el mapa de bits girará alrededor de su esquina superior izquierda. Esto puede resultar ligeramente contrario a lo esperado cuando se utilizan coordenadas del sistema operativo, ya que al trazar un mapa de bits con el comando PLOT se especifica la ubicación de la esquina inferior izquierda del mapa de bits.  Por lo tanto, al utilizar coordenadas del sistema operativo, el punto de origen de la transformación pasa a ser el lugar donde habría estado el píxel superior izquierdo.

## `VDU 23, 0, &98, n`: Activar y desactivar las teclas de control §§§

Activa y desactiva las teclas de control, donde 1 = activado (por defecto) y 0 = desactivado.

Cuando las teclas de control están activadas, al pulsar la tecla Control junto con diversas letras del teclado, este activará comandos VDU en el VDP, donde el comando VDU se corresponde con el número de esa letra en el alfabeto.  Por ejemplo, al pulsar `CTRL`+`N` se ejecutará el comando VDU `VDU 14` en el VDP y se activará el «modo por páginas», ya que la N es la decimocuarta letra.

Hasta la versión Console8 VDP 2.4.0, inclusive, solo se admitían `CTRL`+`N` y `CTRL`+`O`, que enviaban `VDU 14` y `VDU 15` respectivamente, activando y desactivando el «modo por páginas».  Console8 VDP 2.5.0 añadió compatibilidad con varias letras más, concretamente `B`, `C`, `F`, `G`, `L`, `N` y `O`. También se admiten `CTRL`+`P`, pero en lugar de ejecutar un VDU 16, encenderá y apagará la impresora, de forma compatible con el comportamiento de BBC BASIC para Windows.  (Debido a la forma en que interactúan el VDP y el eZ80, es poco probable que se añadan más teclas de control en el futuro.)

Cuando las teclas de control están desactivadas, el teclado no activará comandos VDU en el VDP.

Independientemente de si el VDP ha realizado alguna acción con una tecla de control, o de si están habilitadas o no, la información de las teclas siempre se enviará a MOS.

Hasta la versión 2.6.0 de Console8 VDP, este comportamiento de las teclas de control en el VDP siempre estaba activado y no se podía desactivar.

A partir de la versión 2.6.0 de Console8 VDP, las teclas de control se pueden desactivar, lo que puede ayudar a garantizar que no se produzcan comportamientos inesperados en el VDP al utilizar aplicaciones que se ejecutan en MOS y que también puedan querer utilizar estas combinaciones de teclas de control.

## `VDU 23, 0, &99, virtualKey`: Solicitar datos actualizados del teclado para una tecla §§§§§§§

Este comando enviará un paquete de datos de código de tecla actualizado a MOS con el estado actual de la tecla indicada, utilizando un código de tecla virtual VDP/FabGL.  Normalmente no debería ser necesario utilizar este comando, ya que los paquetes de datos del teclado se envían automáticamente cada vez que se pulsa o se suelta una tecla.

(MOS 3.0 utiliza este comando durante el arranque para determinar si la tecla Mayús izquierda está pulsada, lo que indica que el archivo de arranque no debe ejecutarse desde la tarjeta SD.)

## `VDU 23,0, &9A`: Activar temporalmente el modo paginado §§§§§§§§ {#vdu-23-0-9a}

Este comando activa temporalmente el «modo paginado» del VDP, como si se hubiera enviado un comando `VDU 14`.  El modo paginado temporal permanece activo hasta un fotograma después de que el VDP ya no tenga ningún comando VDU que procesar, momento en el que el modo paginado vuelve a su configuración anterior.

Este comando resulta útil para aplicaciones que necesitan habilitar temporalmente el modo paginado, pero no desean cambiar de forma permanente la configuración del modo paginado del VDP.  Por ejemplo, MOS 3.0 utiliza este comando para garantizar que los comandos «star», que pueden generar una gran cantidad de texto en pantalla, se paginen automáticamente.

## `VDU 23, 0, &9B, bufferId;`: Imprime el contenido de un buffer en pantalla §§§§§§ {#vdu-23-0-9b}

Si se encuentra un buffer con el valor especificado en `bufferId`, este comando mostrará el contenido del buffer en pantalla utilizando únicamente los valores de los caracteres sin procesar. De este modo se omite el procesamiento de los comandos VDU, por lo que no se admiten caracteres de control y se mostrarán tal cual.

## `VDU 23, 0, &9C`: Establecer el área de visualización de texto utilizando coordenadas gráficas §§§§§

Establece el área de visualización de texto utilizando el rectángulo descrito por las dos últimas coordenadas proporcionadas mediante los comandos PLOT. Este comando tiene una finalidad similar a la de `VDU 28`, pero utiliza coordenadas gráficas en lugar de coordenadas de texto, y no requiere que las coordenadas se envíen como parte del comando.  Esto permite una mayor flexibilidad a la hora de definir el área de visualización.

Aunque las posiciones del cursor gráfico pueden estar en cualquier lugar del espacio de coordenadas, el área de visualización del texto se limitará a aparecer dentro de la pantalla y se recortará a la misma.  Si el área de visualización resultante tiene anchura o altura nula (porque las coordenadas estaban fuera de la pantalla) , el comando no tendrá ningún efecto.  Este comportamiento difiere del de `VDU 28`, que rechazaría el comando si alguna de las coordenadas proporcionadas estuviera fuera de la pantalla.

## `VDU 23, 0, &9D`: Establece el área de visualización gráfica utilizando coordenadas gráficas §§§§§

Establece la ventana gráfica utilizando el rectángulo descrito por las dos últimas coordenadas proporcionadas mediante los comandos PLOT. Este comando tiene una finalidad similar a la de `VDU 24`, pero utiliza coordenadas de la pila de coordenadas gráficas, lo que permite una mayor flexibilidad a la hora de definir la ventana gráfica. Esto puede, por ejemplo, utilizarse para definir una nueva ventana de visualización en coordenadas relativas al origen gráfico actual.

Al igual que en `VDU 23, 0, &9C`, la ventana de visualización se recortará a la pantalla si se encuentra fuera de ella.  Este comportamiento difiere del de `VDU 24`, que rechazaría el comando si alguna de las coordenadas proporcionadas estuviera fuera de la pantalla.

## `VDU 23, 0, &9E`: Establecer el origen gráfico utilizando coordenadas gráficas §§§§§

Establece el origen gráfico en la última coordenada proporcionada mediante los comandos PLOT.  Este comando tiene una finalidad similar a la de `VDU 29`, pero utiliza coordenadas de la pila de coordenadas gráficas, lo que permite una mayor flexibilidad a la hora de definir el origen.  Esto puede, por ejemplo, utilizarse para definir un nuevo origen en coordenadas relativas al origen actual.

## `VDU 23, 0, &9F`: Desplazar el origen gráfico y las ventanas de visualización §§§§§

Desplaza el origen gráfico a la posición actual del cursor gráfico y, además, desplaza las ventanas de visualización de texto y gráficos definidas actualmente en la misma distancia relativa que se ha desplazado el origen.

Al igual que con `VDU 23, 0, &9C` y `VDU 23, 0, &9D`, las ventanas de visualización de texto y gráficos resultantes se recortarán al área de la pantalla.  Esto significa que este comando no es reversible; es decir, si se desplaza el origen a la posición `100,100` y, a continuación, lo desplaza a `-100,-100`, las ventanas de visualización no volverán a sus tamaños originales, ya que se habrán reducido durante el proceso.

## `VDU 23, 0, &A0, <bufferId>, <command>, [<args>]`: API de comandos almacenados en buffer **

Envía un comando a la [API de comandos almacenados en buffer del VDP](Buffered-Commands-API.md)

## `VDU 23, 0, &A1`: Actualizar el VDP (para uso exclusivo de la herramienta Agon-flash) **

La herramienta agon-flash utiliza este comando para actualizar el firmware del VDP.  No debe ser utilizado por ningún otro software.

## `VDU 23, 0, &C0, n`: Activar y desactivar el escalado lógico de pantalla *

Activa y desactiva el escalado lógico de pantalla, donde 1 = activado y 0 = desactivado.

Cuando el escalado lógico está desactivado, el sistema gráfico dejará de utilizar el sistema de coordenadas lógicas 1280x1024 y, en su lugar, utilizará coordenadas de píxeles. El punto de origen de la pantalla en 0,0 pasará a ser la esquina superior izquierda de la pantalla, y el eje Y discurrirá hacia abajo en la pantalla en lugar de hacia arriba.

Para obtener más información, consulta la [documentación sobre modos de pantalla](Screen-Modes.md).

## `VDU 23, 0, &C1, n`: Activar o desactivar los modos heredados **

Activa o desactiva los modos de pantalla heredados, donde 1 = activado y 0 = desactivado.

De forma predeterminada, los modos de pantalla originales 0-4 no están disponibles y se sustituyen por nuevos modos más compatibles con los monitores modernos.  Para garantizar la compatibilidad con software más antiguo, escrito para sistemas Agon que ejecutan versiones anteriores del firmware del VDP, este comando se puede utilizar para volver a esos modos de pantalla originales (heredados).

Para obtener más información, consulta la [documentación sobre modos de pantalla](Screen-Modes.md).

## `VDU 23, 0, &C2, <command>, [<args>]`: Motor de mosaicos §§§§§§§

Envía un comando al motor de mosaicos.

Para obtener más información, consulta la [documentación del motor de mosaicos](Tile-Engine.md).


## `VDU 23, 0, &C3`: Intercambiar el buffer de pantalla y/o esperar a VSYNC **

Intercambia el buffer de pantalla (solo en modos con doble buffer) o espera a VSYNC (en todos los modos).

Este comando intercambiará el buffer de pantalla, si el modo de pantalla actual es de doble búfer, y lo hará en el próximo VSYNC.  Si el modo de pantalla actual no es de doble buffer, este comando esperará a la siguiente señal VSYNC antes de volver.  Esto puede utilizarse para sincronizar la pantalla con la frecuencia de refresco vertical del monitor.

Esperar a VSYNC puede resultar útil para garantizar una animación gráfica fluida, ya que evitará el «tearing» de la pantalla.

(En BASIC, al ejecutar un comando `*FX 19` se realizará una espera similar a la de VSYNC, pero en el lado del sistema correspondiente al eZ80, sin que se cambie el buffer de pantalla.)

## `VDU 23, 0, &C4, command, [<args>]`: Funciones «Copper» §§§§§§§

Envía un comando a la [API Copper del VDP](Copper-API.md).  Esto permite crear diferentes paletas y cambiarlas sobre la marcha durante el escaneo de la pantalla.

Estas funciones se introdujeron en la versión 2.12.0 del VDP.  Por el momento, para acceder a estas API es necesario activar un indicador de características mediante `VDU 23, 0, &F8, &310; 0;`.  El conjunto exacto de características proporcionado puede estar sujeto a cambios en futuras versiones del firmware del VDP.

## `VDU 23, 0, &C8, <command>, [<args>]`: API de gestión de contexto §§§§§

Envía un comando a la [API de gestión de contexto](Context-Management-API.md). Esto permite gestionar el contexto gráfico actual, que incluye la fuente actual, los colores del texto y de los gráficos, y el modo de pintura GCOL actual.

La API de gestión de contexto permite guardar y restaurar todo el estado gráfico actual, lo que puede resultar útil para aplicaciones que necesitan cambiar temporalmente el estado gráfico, pero que luego deben restaurarlo a su estado original.  Como parte de este proceso, el estado actual se puede guardar en una pila (stack) y restaurarse más tarde.  Además, se pueden seleccionar pilas de contexto completamente independientes.

## `VDU 23, 0, &CA`: Vaciar los comandos de dibujo actuales §§§§§

Por motivos de rendimiento, todos los comandos de dibujo (tanto para gráficos como para texto) recibidos por el VDP se colocan en realidad en una cola y no se dibujan inmediatamente en la pantalla.  Este comando forzará el procesamiento y la visualización en pantalla de todos los comandos de dibujo pendientes.

Este comando resulta útil para algunas operaciones avanzadas, como la redefinición sobre la marcha de los datos de caracteres en una fuente personalizada, lo que garantiza que todos los caracteres se dibujen antes de que se redefina la fuente.

La mayoría de las aplicaciones no necesitarán utilizar este comando, ya que el VDP vaciará automáticamente la cola de dibujo cuando reciba un comando que requiera la actualización de la pantalla, como la lectura de un píxel de la pantalla.

## `VDU 23, 0, &F2, n`: Establecer la longitud del patrón de puntos y rayas §§§§

Este comando establece la longitud del patrón de puntos y rayas utilizado para dibujar líneas con códigos de trazado de línea punteada.  La longitud predeterminada es 8, y se puede establecer en cualquier valor entre 1 y 64.  Si se establece una longitud de 0, se restablecerá la longitud predeterminada, y restablecerá el patrón al predeterminado.

El patrón de línea se puede establecer utilizando `VDU 23, 6, n1, n2, n3, n4, n5, n6, n7, n8`, donde `n1` es el primer byte del patrón, `n2` es el segundo byte, y así sucesivamente.  Los bits se utilizan empezando por el más significativo.

La compatibilidad con este comando se añadió en Console8 VDP 2.7.0.

## `VDU 23, 0, &F8, variableId; value;`: Establecer una variable VDP §§§§§§ {#vdp-var-set}

Este comando se utiliza para establecer una [variable VDP](VDP-Variables.md).  Las variables VDP se utilizan para controlar diversas características del VDP, incluida la activación de nuevas funcionalidades que quizá aún no estén del todo listas para su uso general y/o cuenten con una API que pueda cambiar en el futuro.  También pueden permitir modificar diversos aspectos del comportamiento del VDP.

El `variableId` es el ID de la variable que se va a establecer, y el `value` es el valor que se le debe asignar.  El significado del valor `value` asignado a una variable concreta dependerá del indicador que se esté configurando.  Siempre se debe proporcionar un valor, incluso si la variable no requiere que se le asigne un valor.

Para obtener más detalles sobre las variables que se pueden configurar, consulta la [documentación sobre variables del VDP](VDP-Variables.md).

## `VDU 23, 0, &F9, variableId;`: Borrar una variable VDP §§§§§§

Este comando se utiliza para borrar una variable VDP, eliminándola del almacén de variables, siempre que sea posible.

La mayoría de las variables VDP que reflejan la información del estado del sistema no se pueden borrar, y este comando ignorará los intentos de borrarlas.

## `VDU 23, 0, &FE, n`: Modo consola **

Activa y desactiva el «modo consola», donde 1 = activado y 0 = desactivado (por defecto).

Este modo está pensado principalmente para su uso con herramientas de depuración.  Reflejará los bytes de los comandos de la VDU a través de un terminal serie conectado al puerto USB del VDP e intentará pasar las entradas del teclado del terminal serie de vuelta a través del VDP al MOS.

Este modo no está pensado para uso general.  Si buscas una forma de enviar datos al terminal serie conectado, entonces `VDU 2` es una mejor opción.


## `VDU 23, 0, &FF`: Cambiar a o reanudar el «modo terminal»

Este comando activa el «modo terminal», lo que modifica el comportamiento del VDP para que se asemeje más al de un terminal tradicional. Esto resulta útil para ejecutar CP/M en lugar de MOS en el eZ80, u otro software que esté diseñado para ejecutarse en un terminal.

Cuando el modo terminal está activado, los comandos VDU ya no se reconocen ni se procesan, la entrada desde el teclado en BBC BASIC/MOS ya no es compatible y el protocolo VDP queda prácticamente suspendido.  En su lugar, el VDP actúa como un terminal «tonto» y envía todas las entradas del teclado al UART0 del eZ80. El eZ80 puede entonces procesar estas entradas como considere oportuno.

Por defecto se emula un terminal VT100, pero esto se puede cambiar enviando las secuencias de escape adecuadas al VDP.  La compatibilidad con terminales se ha heredado de FabGL, por lo que sus [secuencias de escape personalizadas](http://www.fabglib.org/special_term_escapes.html) pueden utilizarse para modificar el comportamiento del terminal.

A partir de la versión 2.2.0 del VDP de Console8, se admiten las siguientes secuencias de escape adicionales:

| Secuencia | Descripción |
| -------- | ----------- |
| `ESC + "_#Q!$"` | Salir/finalizar el modo de terminal |
| `ESC + "_#S!$"` | Suspender el modo de terminal |

Al salir del modo de terminal, el VDP vuelve a su funcionamiento normal y se reanuda el protocolo VDP. El modo de pantalla se restablecerá al modo que estaba activo antes de que se activara el modo de terminal.

La suspensión del modo de terminal restablece temporalmente el procesamiento de comandos de la VDU.  (El funcionamiento del teclado no cambia.)  Esto podría resultar útil para utilizar comandos de la VDU con el fin de realizar operaciones de dibujo.  Para reanudar el modo de terminal, se debe enviar de nuevo `VDU 23, 0, &FF`.



## Protocolo serie del VDP

Los datos enviados desde el VDP al UART0 del eZ80 se transmiten como un paquete con el siguiente formato:

- `cmd`: El tipo de paquete, con el bit 7 activado
- `len`: Número de bytes de datos
- `data`: Los bytes de datos

Las palabras tienen 16 bits y se envían en formato little-endian

En general, como programador que utiliza un Agon, no deberías tener que preocuparte por el formato ni el contenido de ninguno de estos paquetes, ya que MOS se encarga de gestionarlos. Al recibir uno de estos paquetes, MOS establecerá [las variables de estado del sistema (sysvars)](../mos/API.md#sysvars) en consecuencia.  También puede establecer un bit en la variable de estado del byte de protocolo VDP (sysvar) correspondiente al tipo de paquete de datos recibido.

Si estás ejecutando un comando en el que necesitas esperar una respuesta del VDP, tendrás que esperar a que se establezca el bit correspondiente en el byte de protocolo VDP.  Antes de enviar un comando al VDP, debes borrar el bit relacionado con el comando que vas a enviar.  Una vez procesado el comando, el VDP volverá a activar el bit.  Si el bit no está activado, es posible que se haya producido un error al procesar el comando.

Paquetes:

- `0x00, value`: Sondeo general
- `0x01, keycode, modifiers, vkey, keydown`: Estado del teclado
- `0x02, x, y`: Posición del cursor
- `0x03, char`: Carácter leído de la pantalla
- `0x04, r, g, b, index`: Color de píxel leído de la pantalla
- `0x05, channel, status`: Estado del comando de audio (véase [API de audio mejorada de VDP](Enhanced-Audio-API.md))
- `0x06, width; height; cols, rows, colours`: Dimensiones de la pantalla: «width» y «height» son palabras
- `0x07, year, month, day, dayOfYear, dayOfWeek, hour, minute, second`: Datos del RTC *
- `0x08, delay, rate, led`: Estado del teclado: «delay» y «rate» son palabras
- `0x09, x; y; buttons, wheelDelta, deltaX; deltaY;`: Estado del ratón: «x», «y», «deltaX» y «deltaY» son palabras

\* A partir de la versión 1.04 del VDP, los datos del RTC se envían en un formato comprimido y se almacenan en las [MOS sysvars](../mos/API.md#sysvars) en este formato comprimido.  Antes de la versión 1.04 del VDP, el valor de `dayOfYear` podía ser incorrecto, ya que no se puede garantizar que quepa en un byte.

Bits de indicador del protocolo MOS VDP:

| Bit | Descripción |
| --- | ----------- |
| 0 | Posición del cursor |
| 1 | Carácter leído de la pantalla |
| 2 | Datos del punto (color de píxel) leídos de la pantalla |
| 3 | Estado del audio |
| 4 | Información del modo / Dimensiones de la pantalla |
| 5 | Datos del RTC |
| 6 | Estado del ratón |

### Eventos del protocolo VDP

A partir de la versión VDP 2.15.0, [events](./Buffered-Commands-API.md#command-80) se activarán en el VDP antes y después de que se envíe cada paquete, y los valores enviados en los paquetes del protocolo VDP reflejarán las [VDP variables](VDP-Variables.md) que contienen la misma información.  Esto permite a los programas, potencialmente, interceptar y modificar estos datos antes de que se envíen a MOS mediante secuencias de comandos almacenadas en buffer, o incluso impedir que se envíen los paquetes del protocolo VDP.


### Datos de los paquetes del teclado

Cuando se pulsa una tecla, se envía un paquete con los siguientes datos:

- cmd: 0x01
- keycode: El valor ASCII de la tecla pulsada
- modifiers: Un byte con los siguientes bits activados (1 = pulsado):

```
0. CTRL
1. SHIFT
2. ALT LEFT
3. ALT RIGHT
4. CAPS LOCK
5. NUM LOCK
6. SCROLL LOCK
7. GUI
```

A partir de VDP 1.03, también se devuelven los siguientes datos de tecla:

- vkey: el código de tecla virtual FabGL/vdp-gl
- keydown: 1 si la tecla está pulsada, 0 si está suelta
