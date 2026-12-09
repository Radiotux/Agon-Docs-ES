API de audio mejorada de VDP
======================

**Nota: Esta función está implementada en las versiones 1.04 y posteriores de VDP.**

Agon-VDP admite comandos de audio mediante `VDU 23,0,&85`, seguido de datos adicionales que especifican el comando exacto requerido.

El primer byte indica, _por lo general_, el canal, y el segundo byte, el comando.

El número y el significado de los parámetros varían en función del comando.  Algunos parámetros son bytes, otros son valores de 16 bits enviados como dos bytes en orden little-endian.  En la documentación que figura a continuación, los valores de 16 bits se muestran como `value1; value2;`, según la sintaxis de BBC BASIC, y los bytes como `value1, value2, value3, ...`.

Los ejemplos se presentan en BBC BASIC.

Una fuente habitual de errores al enviar comandos al VDP desde BASIC a través de comandos VDU es olvidarse de utilizar un `;` después de un número para indicar que se debe enviar un valor de 16 bits. Si observas un comportamiento inesperado en tu código BASIC, esa es la causa más probable del problema.

Cuando se procesa un comando, el VDP puede enviar un mensaje de respuesta a MOS con el estado de dicho comando.  (Por lo general, un valor de retorno de `1` indica éxito, y `0`, fallo, pero hay algunas excepciones a esto, sobre todo el comando Status. No todos los comandos de audio devuelven un estado.)  Cuando el MOS recibe un valor de estado de un comando de audio, establece el bit de audio de las banderas de protocolo del VDP para indicar que se ha recibido un mensaje de audio.  También establece dos [valores de las variables de estado del sistema ](../mos/API.md#sysvars), `sysvar_audioChannel` y `sysvar_audioSuccess` con los resultados del comando.  `sysvar_audioChannel` es el número de canal, y `sysvar_audioSuccess` proporciona el estado de ese comando.  Estos valores pueden leerse mediante una llamada a la API `mos_sysvars` o una llamada [OSBYTE desde BASIC, tal y como se documenta aquí](../BBC-BASIC-for-Agon.md#accessing-the-mos-sysvars).

Cabe señalar que MOS no borra automáticamente las banderas del protocolo VDP, por lo que es responsabilidad de la aplicación borrar el bit de audio de dichas banderas antes de enviar un comando.  En la actualidad no hay forma de hacerlo directamente desde BBC BASIC.

El conjunto completo de comandos de audio compatibles con el Agon-VDP es el siguiente:

## Comando 0: Reproducir nota

`VDU 23, 0, &85, channel, 0, volume, frequency; duration;`

Si el canal no está ya ocupado, este comando reproducirá una nota en el canal especificado.

El volumen es un valor comprendido entre 0 y 127, donde 0 significa silencio y 127, volumen máximo.  Los valores superiores a 127 se tratarán como 127.

La frecuencia es un valor de 16 bits que especifica, en Hz, la frecuencia de la nota que se va a reproducir.

La duración es un valor de 16 bits que especifica, en milisegundos, la duración de la nota que se va a reproducir.  Si se especifica un valor de -1 (65535), la nota se reproducirá indefinidamente hasta que el canal se silencie al establecer su volumen en cero.  Si se especifica un valor de cero, la nota se reproducirá durante la duración de las fases de ataque y decaimiento de cualquier envolvente de volumen establecida en el canal.  Además, si se utiliza una duración de cero en un canal que se ha configurado para reproducir una muestra, esta se reproducirá durante toda su duración. (Nota: se trata de la duración de la muestra en el momento en que se invocó el comando de reproducción. La transmisión de más datos para la muestra no ampliará la duración de la nota.)

Devuelve 1 si la nota se ha puesto en cola correctamente para su reproducción, o 0 si el canal ya estaba en uso.

Nota: intentar reproducir una nota en un canal inactivo devolverá 1, pero la nota no se reproducirá. El canal debe estar activo (véase el comando «status») antes de que se pueda reproducir una nota en él.

## Comando 1: Estado

`VDU 23, 0, &85, channel, 1`

Devuelve una máscara de bits que indica el estado del canal especificado, o 255 si el canal no es válido o ha sido desactivado.  La máscara de bits es la siguiente:

| Bit | Nombre | Significado |
| --- | ---- | ------- |
| 0 | Activo | Cuando está activado, indica que el canal está en uso (tiene una forma de onda activa) |
| 1 | Reproduciendo | Indica que el canal está reproduciendo activamente una nota y, por lo tanto, rechazará las solicitudes para reproducir una nueva nota |
| 2 | Indefinida | Se activa si el canal está reproduciendo una nota de duración indefinida |
| 3 | Tiene envolvente de volumen | Se activa si el canal tiene una envolvente de volumen |
| 4 | Tiene envolvente de frecuencia | Se activa si el canal tiene una envolvente de frecuencia |

Los bits 5-7 están reservados para uso futuro y, en el caso de los canales habilitados, actualmente siempre serán cero.

Por ejemplo, al llamar a este comando en un canal que está reproduciendo una nota sin envolventes configuradas, se devolverá un valor de 3 (00000011).  Un canal con una envolvente de volumen configurada, cuya reproducción se encuentre en la fase de «liberación» de la envolvente —y que, por lo tanto, esté libre para reproducir una nueva nota—, devolverá un valor de 9 (00001001).  Un canal completamente silencioso sin envolventes configuradas devuelve 0, mientras que un canal silencioso que tenga una envolvente de frecuencia configurada devolverá 16 (00010000).


## Comando 2: Ajustar volumen

`VDU 23, 0, &85, channel, 2, volume`

Establece el volumen del canal especificado. El volumen es un valor comprendido entre 0 y 127, donde 0 significa silencio y 127, volumen máximo. Los valores superiores a 127 se tratarán como 127 (con una excepción que se describe más adelante).

Si se especifica un canal de -1 (o 255), se ajustará el nivel de volumen global del sistema de sonido. (Requiere Console8 VDP 2.5.0 o posterior).

El uso de este comando proporciona un control más directo sobre un canal que el comando «play note».  Se puede utilizar para ajustar el volumen de un canal que ya está reproduciendo una nota.

Establecer un nivel de volumen distinto de cero en un canal que está en silencio y no está reproduciendo ninguna nota hará que el canal reproduzca una nota al volumen especificado durante un tiempo indefinido.  La nota se reproducirá a la frecuencia que se haya establecido por última vez en el canal.

Si se establece el volumen en cero en un canal que está reproduciendo una nota, el canal se silenciará. El hecho de que esto también interrumpa la reproducción de la nota dependerá de la versión de VDP que se esté utilizando y de cómo se haya configurado el canal.

Hasta la versión 2.4.0 del VDP de Console8, establecer el volumen en cero siempre interrumpirá la reproducción de la nota en un canal.

A partir de la versión 2.5.0 del VDP de Console8, en los canales que estén reproduciendo una muestra que no haya llegado al final de la reproducción, ajustar el volumen a cero permitirá que dicha muestra siga reproduciéndose.  Si se intenta reproducir una nueva nota en ese canal, la muestra se reiniciará.  Cambiar la muestra interrumpirá la reproducción.  Para garantizar la detención de la reproducción de la muestra, establece la duración en cero.  El comportamiento de los canales que utilizan otros tipos de forma de onda no cambia.

Devuelve el nivel de volumen establecido o -1 (255) para indicar un error.  Si se intenta establecer el volumen en -1 (o 255) en Console8 VDP 2.5.0 o posterior, _no_ se intentará cambiar el volumen, sino que simplemente se devolverá el nivel de volumen actual.

Antes de Console8 VDP 2.5.0, este comando no devolvía ningún estado.

### Caso especial: envolvente de volumen

Si el canal está reproduciendo activamente una nota con una envolvente de volumen establecida en el canal, al ajustar el volumen de un canal a cero, en lugar de silenciar el canal inmediatamente, se permitirá que la envolvente de volumen se complete (entre en su fase de «liberación») antes de que el canal quede silenciado.  Un canal con una envolvente de volumen en su fase de «liberación» no se considera que esté reproduciendo activamente una nota, por lo que, durante esta fase, ajustar el volumen a cero silenciará inmediatamente el canal.

Al ejecutar este comando en un canal que tiene una envolvente de volumen activa, se ajusta el nivel de volumen base que se aplica a dicha envolvente.  Para obtener más información, consulta la documentación del comando de envolvente de volumen.


## Comando 3: Establecer frecuencia

`VDU 23, 0, &85, channel, 3, frequency;`

Establece la frecuencia del canal especificado. La frecuencia es un valor de 16 bits que especifica, en Hz, la frecuencia de la nota que se va a reproducir.

El uso de este comando proporciona un control más directo sobre un canal que el comando «play note».  Se puede utilizar para ajustar la frecuencia de un canal que ya está reproduciendo una nota.

Devuelve 1 en caso de éxito y 0 en caso de fallo.

Antes de la versión 2.5.0 de Console8 VDP, este comando no devolvía ningún estado.

### Caso especial: Envolvente de frecuencia

Si el canal tiene configurada una envolvente de frecuencia, al ajustar el valor de la frecuencia mientras se reproduce una nota se ajustará el nivel de frecuencia base que se aplica a dicha envolvente. Para obtener más información, consulta la documentación del comando de envolvente de frecuencia.

### Caso especial: Reproducción de muestras

Ajustar la frecuencia de un canal que está reproduciendo una muestra solo dará lugar a que se ajuste la frecuencia de reproducción si la muestra se ha configurado como sintonizable. Por defecto, las muestras no son sintonizables, por lo que ajustar la frecuencia de un canal que reproduce una muestra no tendrá ningún efecto. Para más información, consulta la documentación del comando «sample».


## Comando 4: Establecer forma de onda

`VDU 23, 0, &85, channel, 4, waveformOrSample, [bufferId;]`

Establece el tipo de forma de onda que debe utilizar un canal. El valor `waveformOrSample` es un solo byte que se trata como un valor con signo.

El uso de un valor negativo para la forma de onda indica que, en su lugar, se debe utilizar una muestra. Para obtener más información, consulta la documentación del comando «sample».

Por defecto, un canal está configurado para utilizar la forma de onda 0 (onda cuadrada).

Los valores válidos para la forma de onda son los siguientes:

| Valor | Forma de onda |
| ----- | -------- |
| 0 | Onda cuadrada |
| 1 | Onda triangular |
| 2 | Onda en diente de sierra |
| 3 | Onda sinusoidal |
| 4 | Ruido (ruido blanco simple sin soporte de frecuencia) |
| 5 | Ruido VIC (emula un VIC6561; admite frecuencia) |
| 8 | Muestra (especificando un identificador de buffer de 16 bits para los datos de la muestra) |

Al especificar un tipo de forma de onda `8` para una muestra, el identificador de buffer de la muestra debe enviarse como el siguiente valor de 16 bits.  Para que el comando funcione, debe existir una muestra creada para el identificador de buffer indicado; de lo contrario, el comando fallará. Del mismo modo, si se proporciona un valor de forma de onda negativo para indicar una muestra, esta debe haberse creado para el número de muestra indicado para que el comando funcione.

Por defecto, una muestra ignorará el valor de frecuencia establecido en el canal o en el comando «play note», a menos que la muestra se haya configurado explícitamente como sintonizable.  Las muestras también, por defecto, se reproducirán en bucle automáticamente si la nota reproducida es más larga que la propia muestra, o si se reproduce durante un tiempo indefinido.  La muestra seguirá reproduciéndose en bucle hasta que se detenga la nota.  Este comportamiento se puede modificar con los comandos que se describen a continuación.

Devuelve 1 en caso de éxito y 0 en caso de fallo.

Antes de la versión 2.5.0 de Console8 VDP, este comando no devolvía ningún estado.


## Comando 5: Gestión de muestras

`VDU 23, 0, &85, channelOrSample, 5, sampleCommand, [parameters]`

Estos comandos se utilizan para gestionar las muestras en el VDP, que pueden asignarse a un canal como forma de onda para su reproducción.

Los datos de las muestras se almacenan en buffers del VDP y pueden manipularse mediante la [API de comandos de buffer](Buffered-Commands-API.md).

Cuando se utiliza un número negativo en lugar del número de canal, el comando hace referencia directamente a una muestra, en lugar de a un canal.  Las muestras a las que se hace referencia de esta manera se almacenan, por defecto, en buffers en el rango 64256-64383 (`&FB00`-`&FB7F`).  Para asignar un número de muestra negativo a un rango de buffer, hay que invertirlo, restarle 1 y, a continuación, sumárselo a 64256.  Esto significa que el número de muestra -1 se almacena en el buffer 64256, el -2 en el buffer 64257, y así sucesivamente. No obstante, se puede utilizar cualquier buffer para los datos de muestra, mediante los comandos que se enumeran a continuación y que hacen referencia explícita a un identificador de buffer.

Los comandos de muestra devolverán un 1 si el comando se procesa correctamente, o un 0 para indicar un error.

Los comandos de muestra 5, 3 y superiores se añadieron en la versión 2.2.0 de Console8 VDP.

### Comando 5, 0: Cargar muestra

`VDU 23, 0, &85, sample, 5, 0, length; lengthHighByte, <sampleData>`

Este comando se utiliza para transferir una muestra al VDP para su posterior reproducción.

Dado que los datos de muestra pueden ser largos, en lugar de utilizar este comando, se recomienda cargar los datos de muestra en un buffer del VDP en varios bloques mediante la [API de comandos con buffer](Buffered-Commands-API.md) y, a continuación, utilizar el comando 5, 2 (documentado más adelante) para indicar que los datos del buffer son una muestra de sonido.  Este enfoque también permite utilizar diferentes formatos de datos de muestra.

Al utilizar este comando, se supone que los datos de muestra son muestras PCM con signo de 8 bits a 16 kHz.  Los datos de muestra se envían como una serie de bytes de la longitud indicada.

La longitud proporcionada a este comando es un valor de 24 bits, enviado en orden «little-endian».  Se ha documentado anteriormente como un valor de 16 bits seguido de un valor de 8 bits por simplicidad y/o compatibilidad con BBC BASIC.  El uso de una longitud de 24 bits nos ofrece la flexibilidad necesaria para admitir muestras de más de 64 kB.

Si se especifica un número de muestra que ya se ha utilizado, la muestra existente se sobrescribirá con los nuevos datos de muestra, borrando todos los datos contenidos en el buffer correspondiente. Si la muestra existente se hubiera asignado a un canal para su reproducción, esta se detendrá y el canal se configurará para utilizar la forma de onda predeterminada (onda cuadrada).

A continuación se muestra un ejemplo sencillo de cómo enviar una muestra al VDP utilizando este comando:

```
 10 REM Load a sample into the VDP
 20 infile=OPENIN "sample.raw"
 30 length=EXT#infile
 40 REM Send sample info to the VDP for sample -1
 50 VDU 23, 0, &85, -1, 5, 0, length MOD 256, length DIV 256, length DIV 65536
 60 REM Send sample data to the VDP
 70 REPEAT
 80   VDU BGET#infile
 90 UNTIL EOF#infile
100 CLOSE#infile
110 REM Set channel 1 to use sample -1
120 VDU 23, 0, &85, 1, 4, -1
130 REM Play sample on channel 1
140 SOUND 1, -10, 10, length / 50
```

Nota: Este ejemplo puede resultar muy lento, ya que envía los datos de la muestra byte a byte, tardando algo más de 1 s en enviar 2 kb de datos.  Durante este tiempo, el ordenador no responderá y no será posible mostrar en pantalla ningún tipo de indicación de progreso, ya que cualquier comando de este tipo `PRINT` se interpretará como parte de los datos de la muestra.  Lamentablemente, en la actualidad no hay forma de enviar datos en bloque al VDP desde BBC BASIC, ni de leer fragmentos de archivos en la memoria de una sola vez.  Para una transferencia más rápida de datos de muestra, tendrás que escribir un programa en lenguaje ensamblador y utilizar las API de acceso a archivos de MOS y el vector RST #18 para enviar bloques de datos más grandes al VDP.

La [API de comandos con buffer del VDP](Buffered-Commands-API.md) ofrece un ejemplo alternativo de envío de datos de muestra al VDP que permite informar del progreso mientras se carga la muestra.

Como se ha señalado anteriormente, este comando devolverá 1 en caso de éxito o 0 en caso de fallo.  En caso de fallo, el VDP ignorará y descartará los datos de muestra que se le estén enviando.

El fallo puede producirse si se ha proporcionado un número de muestra no válido o si el VDP no ha podido asignar memoria suficiente para almacenar la muestra.

### Comando 5, 1: Borrar muestra

`VDU 23, 0, &85, sample, 5, 1`

Elimina el número de muestra indicado del VDP. Si la muestra se hubiera asignado a un canal para su reproducción, esta se detendrá y el canal se configurará para utilizar la forma de onda predeterminada (onda cuadrada).

La eliminación del buffer subyacente mediante la API de comandos de búfer también eliminará la muestra del VDP.

Este comando devolverá 1 en caso de éxito o 0 en caso de fallo.

### Comando 5, 2: Crear una muestra a partir de un buffer

`VDU 23, 0, &85, channel, 5, 2, bufferId; format, [sampleRate;]`

Este comando se utiliza para indicar que los datos del buffer especificado son una muestra de sonido.  El número de canal se ignorará a efectos de este comando, pero se utilizará en el resultado devuelto.

El ID del buffer es un valor de 16 bits que indica el número de buffer que se debe utilizar para la muestra.  El buffer debe haberse creado mediante la [API de comandos de buffer](Buffered-Commands-API.md) antes de llamar a este comando.

El formato es un único byte que indica el formato de los datos de la muestra.  Se admiten los siguientes formatos:

| Valor | Descripción |
| ----- | ----------- |
| 0     | 8 bits con signo |
| 1     | 8 bits sin signo |

El valor de formato también puede tener bits modificadores activados para modificar el comportamiento de la muestra.  Se admiten los siguientes bits modificadores:

| Valor | Descripción |
| ----- | ----------- |
| 8     | la frecuencia de muestreo se envía en los siguientes 16 bits |
| 16    | la muestra es sintonizable |

La frecuencia de muestreo por defecto para las muestras en el VDP es de 16 kHz (en realidad, 16,384 kHz para ser precisos).

Si se indica que la muestra es sintonizable, se establecerá por defecto con una frecuencia base de 523 Hz (C5, o el Do por encima del Do central).  Esto se puede ajustar mediante el comando 5 de ajuste de frecuencia de la muestra, 3, que se describe más adelante.  Si no se indica que la muestra sea ajustable, esta ignorará el valor de frecuencia establecido en el canal o en el comando «play note».

Una vez creada una muestra de esta forma, se puede seleccionar para su uso en un canal mediante el siguiente comando:

```
VDU 23, 0, &85, channel, 4, 8, bufferId;
```

Ten en cuenta que, si se invoca este comando utilizando un «bufferId» que ya se haya creado como muestra, se sobrescribirá la definición de la muestra existente.  Esto puede utilizarse, por ejemplo, para restablecer los parámetros de una muestra.  Si la muestra existente se hubiera asignado a un canal para su reproducción, esta se detendrá y el canal se configurará para utilizar la forma de onda predeterminada (onda cuadrada).

Este comando devolverá 1 en caso de éxito o 0 en caso de fallo.  El número de canal de la respuesta se corresponderá con el número de canal indicado en este comando.

En la versión 2.2.0 de Console8 VDP se añadió la compatibilidad con el cambio de frecuencias de muestreo y con muestras sintonizables.

### Comando 5, 3: Establecer la frecuencia base de la muestra

`VDU 23, 0, &85, sample, 5, 3, frequency;`

Establece la frecuencia base de la muestra indicada, lo que permite sintonizar la reproducción de la muestra a diferentes frecuencias.  El valor de frecuencia de 16 bits especificado indica el valor de frecuencia en Hz que se considera que representan los datos de la muestra.

Si no se ha especificado la frecuencia de una muestra (o se ha establecido en cero), el sistema de reproducción de muestras ignorará el valor de frecuencia establecido en el canal o en el comando de reproducción de nota.  Establecer una frecuencia base permite ajustar la frecuencia de reproducción.

Este comando devolverá 1 en caso de éxito o 0 en caso de fallo.

Este comando se añadió en la versión 2.2.0 de Console8 VDP.

### Comando 5, 4: Establecer la frecuencia de una muestra por ID de buffer

`VDU 23, 0, &85, channel, 5, 4, bufferId; frequency;`

Establece la frecuencia base de la muestra identificada por el bufferId proporcionado. Este comando funciona, en la práctica, igual que el comando 5, 3, pero permite especificar la muestra mediante el ID del buffer en lugar del número de muestra.

Al igual que con el comando 5, 2, el número de canal solo se utilizará para el valor de retorno y, por lo demás, se ignorará.

Este comando devolverá 1 en caso de éxito o 0 en caso de fallo.

Este comando se añadió en la versión 2.2.0 de Console8 VDP.

### Comando 5, 5: Establecer el punto de inicio de la repetición de la muestra

`VDU 23, 0, &85, sample, 5, 5, repeatStart; repeatStartHighByte`

Establece el punto de inicio de la repetición de la muestra. El punto de inicio de la repetición es un valor de 24 bits que indica el desplazamiento en bytes desde el inicio de los datos de la muestra hasta el punto en el que la muestra debe comenzar a repetirse. (Consulte la nota correspondiente al comando 5, 0 para saber por qué se trata de un valor de 24 bits.)

Por defecto, las muestras se repetirán desde el inicio de los datos de la muestra.  Establecer un punto de inicio de repetición permite especificar un punto dentro de los datos de la muestra a partir del cual debe repetirse la muestra.  Si se establece el punto de inicio de repetición en cero, la muestra se repetirá desde el inicio de los datos de la muestra.  Si se establece el punto de inicio de repetición en un valor que supere el final de los datos de la muestra, la muestra nunca se repetirá.

Este comando devolverá 1 si se ejecuta correctamente o 0 si falla.

Este comando se añadió en la versión 2.2.0 de Console8 VDP.

### Comandos 5 y 6: Establecer el punto de inicio de la repetición de la muestra por ID de buffer

`VDU 23, 0, &85, channel, 5, 6, bufferId; repeatStart; repeatStartHighByte`

Funciona igual que el comando 5, 5, pero, al igual que el comando 5, 4, permite especificar la muestra por ID de buffer en lugar de por número de muestra.

Este comando devolverá 1 si se ejecuta correctamente o 0 en caso de fallo.

Este comando se añadió en la versión 2.2.0 de Console8 VDP.

### Comando 5, 7: Establecer la longitud de la repetición de la muestra

`VDU 23, 0, &85, sample, 5, 7, repeatLength; repeatLengthHighByte`

Establece la duración de la repetición de la muestra. La duración de la repetición es un valor de 24 bits que indica la longitud en bytes de la repetición de la muestra. (Consulte la nota correspondiente al comando 5, 0 para saber por qué se trata de un valor de 24 bits).

El valor predeterminado de la longitud de repetición de una muestra es `-1`, lo que indica que la muestra debe repetirse hasta el final de los datos de la muestra; por lo tanto, de forma predeterminada, las muestras se repetirán.  (Se puede enviar una longitud de -1 con este comando como `&FFFF; &FF` para los datos de longitud.)

Establecer una longitud de repetición explícita permite especificar una longitud dentro de los datos de la muestra para que esta se repita.  Si se establece una longitud igual a cero, o un valor que supere el final de los datos de la muestra, la muestra nunca se repetirá.

Este comando devolverá 1 en caso de éxito o 0 en caso de fallo.

Este comando se añadió en la versión 2.2.0 de Console8 VDP.

### Comando 5, 8: Establecer la longitud de repetición de la muestra por ID de buffer

`VDU 23, 0, &85, channel, 5, 8, bufferId; repeatLength; repeatLengthHighByte`

Funciona igual que el comando 5, 7, pero, al igual que el comando 5, 4, permite especificar la muestra mediante el ID del buffer en lugar del número de muestra.

Este comando devolverá 1 si se ejecuta correctamente o 0 en caso de fallo.

Este comando se añadió en la versión 2.2.0 de Console8 VDP.


## Comando 6: Envolvente de volumen

`VDU 23, 0, &85, channel, 6, type, [parameters]`

Estos comandos se utilizan para establecer una envolvente de volumen en un canal.

Cuando se ha establecido una envolvente de volumen en un canal, el nivel de volumen de dicho canal se ajustará a lo largo del tiempo de acuerdo con la envolvente. Esto puede utilizarse para crear una gran variedad de efectos.

El nivel de volumen establecido mediante el comando «play note» o el comando «set volume» se utiliza como nivel de volumen base o objetivo para la envolvente.  A continuación, la envolvente ajustará el nivel de volumen a partir de este nivel base.

Cuando se ha aplicado una envolvente de volumen a un canal, se aplicará a todas las notas reproducidas en ese canal hasta que se modifique o se elimine la envolvente, tal y como ocurriría en un sintetizador.

Las envolventes de volumen incluyen el concepto de fase de «release». Cuando un canal que reproduce una nota se encuentra en la fase de «release», es posible que el canal siga emitiendo sonido, pero ya no se considera ocupado, por lo que queda libre para utilizarse con otra nota.

Cabe señalar que las envolventes de volumen son compatibles con la reproducción de muestras. Si un canal está configurado para reproducir una muestra y tiene una envolvente de volumen establecida, esta se aplicará a la reproducción de la muestra. Sin embargo, dado que la fase de «liberación» de una envolvente de volumen no se considera parte de la duración de una nota, esto significa que hay que prestar cierta atención a la duración de las notas al reproducir muestras.  Se recomienda utilizar envolventes sin fase de liberación (es decir, con una duración de liberación de `0`) o restar la duración de la fase de liberación de la duración de la nota al reproducir una muestra.  De lo contrario, si se aplica la duración completa de la muestra al reproducir una nota, la muestra comenzaría a repetirse al inicio de la fase de «release».

Con todos los tipos de envolvente de volumen, hay que tener en cuenta que el nivel de volumen máximo que admite el sistema de sonido es 127, por lo que los volúmenes se recortarán a ese nivel.

Devuelve 1 en caso de éxito y 0 en caso de fallo.

Antes de la versión 2.5.0 de Console8 VDP, este comando no devolvía ningún estado.

Se admiten los siguientes tipos de envolvente:

### Tipo 0: Ninguno

`VDU 23, 0, &85, channel, 6, 0`

Desactiva la envolvente de volumen en el canal indicado.

### Tipo 1: ADSR

`VDU 23, 0, &85, channel, 6, 1, attack; decay; sustain, release;`

Configura la envolvente de volumen del canal especificado para que utilice una envolvente ADSR.

Los valores de ataque, caída y liberación son números de 16 bits que indican la duración de esa fase en milisegundos. El valor de sostenido es un número de 8 bits que indica el nivel en el que se debe mantener, el cual actúa como modificador del nivel objetivo.

Este es un tipo de envolvente muy común en muchos sintetizadores.  Se compone de cuatro fases:

* Ataque: el nivel de volumen aumenta de 0 al nivel de volumen objetivo durante el número de milisegundos especificado.
* Decay: el nivel de volumen desciende desde el nivel de sustain hasta el nivel de release en el número de milisegundos especificado.
* Sustain: el nivel de volumen se mantiene en el nivel de sustain hasta que se suelta la nota.
* Release: el nivel de volumen desciende desde el nivel de sustain hasta 0 en el número de milisegundos especificado.

El nivel de volumen durante la fase de sostenido se calcula mediante la siguiente fórmula sencilla:
```
sustainLevel = (targetLevel * sustain) / 127
```

Al reproducir una nota en un canal que tenga configurada una envolvente ADSR, la duración de la nota se gestiona de forma ligeramente diferente. Una nota siempre se reproducirá durante, como mínimo, las fases de ataque y decaimiento. Por lo tanto, al llamar a «play note» con una duración de cero hará, por lo tanto, que la nota suene durante las fases de ataque y caída.  Solo se entrará en la fase de sostenido si la duración de la nota es mayor que la de las fases de ataque y caída.  Se entrará en la fase de liberación cuando haya transcurrido la duración de la nota o cuando hayan finalizado las fases de ataque y caída, lo que sea más largo.

A continuación se muestra un ejemplo de cómo configurar una envolvente ADSR en un canal:

```
 10 REM Set channel 1 to use an ADSR envelope
 20 VDU 23, 0, &85, 1, 6, 1, 400; 100; 100, 2000;
 30 REM Play a note on channel 1
 40 VDU 23, 0, &85, 1, 0, 60, 440; 1500;
```

En este ejemplo definimos una envolvente ADSR y, a continuación, reproducimos una nota.  Utilizamos el comando `VDU`` command to play the note, rather than the `SOUND` únicamente para mayor claridad.

La envolvente ADSR configurada aquí tiene una fase de ataque de 400 ms, una fase de caída de 100 ms, un nivel de sostenido relativo de 100 y una fase de liberación de 2000 ms.  La nota que estamos reproduciendo es un «La» (440 Hz) con una duración de 1500 ms y un volumen base/objetivo de 60.

Lo que se oye cuando se ejecuta este código es una nota que comienza suave y, a lo largo de 0,4 s, va aumentando gradualmente de volumen hasta alcanzar el volumen objetivo de 60 ; esta es la fase de ataque.  A continuación, en los siguientes 0,1 s, la nota reduce rápidamente su volumen hasta el nivel de sostenido de 47 (calculado mediante (60 * 100) / 127); esta es la fase de decaimiento.  A continuación, la nota se mantiene a este nivel de volumen durante 1 s más, momento en el que han transcurrido un total de 1500 ms (la duración de la nota que enviamos al comando «play note»); esta es la fase de sostenido.  Por último, la nota reduce gradualmente su volumen a lo largo de 2 s hasta que se silencia; esta es la fase de liberación.

Como se ha señalado en otra parte, durante esta fase de liberación se considera que el canal está libre, por lo que puede utilizarse para reproducir otra nota. La reproducción de otra nota causará una interrupción en la fase de liberación y la nueva nota se reproducirá inmediatamente.

### Tipo 2: ADSR multifásico

`VDU 23, 0, &85, channel, 6, 2, attackCount, [level, duration;]*, sustainCount, [level, duration;]*, releaseCount, [level, duration;]*`

\* Estos datos de subfases son opcionales, dependen del valor de «count» precedente y se repetirán tantas veces como sea necesario para ajustarse al «count».

Este comando configurará una envolvente de volumen que admite múltiples subfases para cada una de las fases de ataque/decaimiento, sostenido y liberación.  Conceptualmente, este comando es similar a la envolvente ADSR de tipo 1, más sencilla, pero permite dividir cada fase en subfases para un mayor control.

Se trata de un comando de longitud variable, cuyo formato exacto y número de parámetros vienen determinados por el propio comando.

Cada subfase consta de dos datos: un nivel de volumen objetivo y la duración de dicha subfase en el formato `level, duration;`.  La duración es un valor de 16 bits que establece la longitud en ms de esa subfase. El nivel de volumen objetivo, que forma parte de los datos de la envolvente, es un número comprendido entre 0 y 255 y especifica un nivel relativo centrado en torno a 127.  El nivel objetivo real, que debe alcanzarse al final de esa subfase, se calcula de la siguiente manera:
```
actualTarget = (noteVolume * targetLevel) / 127
```
(Esta es la misma fórmula que utiliza la envolvente ADSR de tipo 1 para calcular el nivel de volumen en su fase de sustain).

A diferencia de una envolvente ADSR de tipo 1, este tipo de envolvente considera que el «ataque» y el «decaimiento» forman parte de la misma fase de la envolvente.  Se pueden simular fases de «ataque» y «decaimiento» diferenciadas estableciendo subfases independientes para cada una de ellas dentro de la fase de ataque/decaimiento.

Especificar cero subfases de ataque/decaimiento equivale a especificar una única subfase de ataque con un nivel de volumen objetivo de 127 y una duración de 0 ms.

Dado que la fase de «sostenido» de una envolvente de volumen se extiende hasta que la duración de la nota haya finalizado, se le presta una atención especial. Se aplicarán las siguientes reglas:

* si no se definen fases de sostenido, el nivel de sostenido coincidirá con el nivel objetivo final de la fase de ataque/decaimiento
* si las subfases de sostenido solo constan de entradas de duración cero, la envolvente distribuirá automáticamente y de manera uniforme la duración restante de la nota entre estas subfases
* si alguna subfase contiene una duración, la fase de sostenido recorrerá estas subfases en bucle
    * la mezcla de subfases de duración cero provocará saltos bruscos en el nivel de volumen

Las envolventes con fases de sostenido en bucle siempre completarán un ciclo de bucle antes de pasar a la fase de liberación. Esto significa que, en la práctica, una nota prolonga automáticamente su duración.  Sin embargo, el sistema de audio considerará que la nota ha finalizado una vez que se haya alcanzado la duración, incluso si la nota se encuentra a mitad de un bucle de «sostenido», lo que permite una interrupción de la reproducción para iniciar una nueva nota.

Una vez completada la fase de sustain, la envolvente procesará las subfases de release.  Por lo general, la subfase final de release suele apuntar a un nivel de volumen de 0 para lograr el silencio, aunque esto no es obligatorio.

TODO: añadir algunos ejemplos

La compatibilidad con este tipo de envolvente se añadió en Agon Console8 VDP 2.5.0.


## Comando 7: Envolvente de frecuencia

`VDU 23, 0, &85, channel, 7, type, [parameters]`

Estos comandos se utilizan para establecer una envolvente de frecuencia en un canal.

Cuando se ha establecido una envolvente de frecuencia en un canal, la frecuencia de este se ajustará con el tiempo según la envolvente.  Esto puede utilizarse para crear una gran variedad de efectos.

La frecuencia indicada mediante el comando «play note» o el comando «set frequency» se utiliza como frecuencia base o de referencia para la envolvente.  A continuación, la envolvente ajustará la frecuencia a partir de esta frecuencia base.

Cuando se ha aplicado una envolvente de frecuencia a un canal, se aplicará a todas las notas tocadas en ese canal hasta que se modifique o se elimine la envolvente, tal y como ocurriría en un sintetizador.

Devuelve 1 si se ejecuta correctamente y 0 en caso de fallo.

Antes de la versión 2.5.0 de Console8 VDP, este comando no devolvía ningún estado.

Se admiten los siguientes tipos de envolvente:

### Tipo 0: Ninguno

`VDU 23, 0, &85, channel, 7, 0`

Desactiva la envolvente de frecuencia en el canal indicado.

### Tipo 1: Envolvente de frecuencia escalonada

`VDU 23, 0, &85, channel, 7, 1, phaseCount, controlByte, stepLength; [phase1Adjustment; phase1NumberOfSteps; phase2Adjustment; phase2NumberOfSteps; ...]`

El diseño de la envolvente de frecuencia escalonada se basa en la envolvente de tono que forma parte del comando `ENVELOPE` en BBC BASIC.

El número de fases se establece mediante el parámetro `phaseCount`.

El parámetro `controlByte` es una máscara de bits que controla el funcionamiento de la envolvente. Se definen los siguientes bits:

| Bit | Nombre | Significado |
| --- | ---- | ------- |
| 0 | Repeticiones | Si está activado, la envolvente se repetirá indefinidamente mientras la nota siga sonando.  Si no está activado, la envolvente solo se aplicará una vez. |
| 1 | Acumulativo | Si se ha activado «Repeticiones», la envolvente se aplicará de forma acumulativa en cada repetición de la misma.  Si está desactivado, se utilizará la frecuencia base en cada iteración a través de la envolvente. |
| 2 | Restricción | Si se activa, el generador de frecuencia de la envolvente quedará restringido a devolver valores dentro del rango 0-65535.  Si la frecuencia se sale de este rango, la envolvente establecerá una frecuencia nula.  Cuando no está activado, se permite que la frecuencia calculada se salga de este rango, y la frecuencia real establecida se tratará como `MOD 65536`. |

Actualmente no hay otros bits definidos, y están reservados para uso futuro, por lo que deben establecerse en cero.

El parámetro `stepLength` es un número de 16 bits que indica la duración de cada paso en milisegundos.

Cada fase se define mediante dos parámetros.  En primer lugar, hay un valor de ajuste, expresado como un número de 16 bits.  Esta es la cantidad en la que se ajustará la frecuencia en cada paso de la fase.  En segundo lugar, hay un número de pasos para la fase, expresado como un número de 16 bits.

(A modo de comparación, el comando `ENVELOPE` del BBC Micro tenía un diseño fijo de tres fases, todos los valores de tiempo se expresaban en centisegundos y se repetían automáticamente a menos que se estableciera el bit superior del valor de la duración del paso. La envolvente de tono no se podía aplicar de forma acumulativa.  Las envolventes de dos fases se conseguían estableciendo en cero el número de pasos de la segunda fase.)

El siguiente ejemplo establece una envolvente de frecuencia escalonada en el canal 1:

```
 10 REM Set channel 1 to use a stepped frequency envelope
 20 VDU 23, 0, &85, 1, 7, 1, 2, 1, 30; 40; 6; -30; 4;
 30 REM Play a note on channel 1
 40 SOUND 1, -10, 100, 30
```

Esto reproducirá un sonido sencillo similar a una «sirena» que sube y baja, y que se repite durante toda la duración de la nota (1,5 s).

La envolvente aquí descrita tiene dos fases, y cada paso tiene una duración de 30 ms.  La primera fase tiene un ajuste de 40 y 6 pasos.  La segunda fase tiene un ajuste de -30, y 4 pasos.  Por lo tanto, la envolvente comenzará en la frecuencia base y, a continuación, aumentará 40 Hz cada 30 ms durante 6 pasos.  Después, disminuirá 30 Hz cada 30 ms durante 4 pasos.  A continuación, la envolvente se repetirá desde el principio.

Podemos cambiar el valor del byte de control a 3, tal y como se indica a continuación, para obtener un efecto diferente:
```
 20 VDU 23, 0, &85, 1, 7, 1, 2, 3, 30; 40; 6; -30; 4;
```

Quizá hayas notado que, con la envolvente tal y como está definida, estamos aumentando en un total de 240 Hz y, a continuación, disminuyendo en un total de 120 Hz...

Con este nuevo valor del byte de control, en cada bucle sucesivo a través de la envolvente de frecuencia, la nota se volverá cada vez más aguda.


## Comando 8: Activar canal

`VDU 23, 0, &85, channel, 8`

Este comando activará el canal indicado.

Por defecto, un Agon Light se inicia con tres canales activados, numerados del 0 al 2.  Este comando se puede utilizar para activar canales adicionales, hasta un máximo de 32.

Ten en cuenta que no es necesario habilitar los canales en orden.  Por ejemplo, puedes habilitar el canal 31 sin haber habilitado primero los canales del 0 al 30.

Intentar habilitar un canal que ya está habilitado no tendrá ningún efecto.

Cabe señalar que habilitar un canal tiene un coste, por lo que se recomienda habilitar únicamente los canales que realmente se vayan a utilizar.  No se ha probado el rendimiento del VDP con un gran número de canales habilitados.

Devuelve 1 en caso de éxito y 0 en caso de fallo.

Antes de la versión 2.5.0 de Console8 VDP, este comando no devolvía ningún estado.


## Comando 9: Desactivar canal

`VDU 23, 0, &85, channel, 9`

Este comando desactivará el canal indicado.

El canal se desactiva inmediatamente.  Cualquier sonido que se estuviera reproduciendo se detiene al instante.

Intentar desactivar un canal que ya está desactivado no tendrá ningún efecto.

Al volver a activar un canal desactivado, obtendrás un canal nuevo, sin que se conserven los ajustes anteriores de dicho canal.

Devuelve 1 si se realiza correctamente y 0 en caso de fallo.

Antes de la versión 2.5.0 de Console8 VDP, este comando no devolvía ningún estado.


## Comando 10: Restablecer canal

`VDU 23, 0, &85, channel, 10`

Este comando restablecerá el canal especificado.

Esto equivale a desactivar y, a continuación, volver a activar el canal.

Al igual que con el comando de desactivación, cualquier sonido que se estuviera reproduciendo se detiene al instante.

Tras un reinicio, el canal se encontrará en el mismo estado en el que estaba cuando se activó por primera vez.  Esto incluye los ajustes de frecuencia, volumen y envolvente.  Reiniciar un canal es una forma rápida de detener el sonido en un canal y borrar cualquier envolvente que se haya podido configurar.

Devuelve 1 si se ejecuta correctamente y 0 en caso de fallo.

Antes de la versión 2.5.0 de Console8 VDP, este comando no devolvía ningún estado.


## Comando 11: Ir a la posición

`VDU 23, 0, &85, channel, 11, position; positionHighByte`

En los canales que están reproduciendo una muestra, este comando se desplazará a la posición indicada dentro de los datos de la muestra.  Nota: se trata de un desplazamiento en bytes desde el inicio de los datos de la muestra, y no de un desplazamiento temporal.

Devuelve 1 si se ejecuta correctamente y 0 en caso de fallo.

Antes de la versión 2.5.0 de Console8 VDP, este comando no devolvía ningún estado.

Este comando se añadió en la versión 2.2.0 de Console8 VDP.


## Comando 12: Establecer duración

`VDU 23, 0, &85, channel, 12, duration; durationHighByte`

Ajusta la duración (en ms) de cualquier nota que se esté reproduciendo actualmente en un canal. Si un canal aún no está reproduciendo ninguna nota, se reproducirá una nueva nota durante la duración indicada. La nueva nota se reproducirá con la última frecuencia y volumen establecidos para el canal.

Este comando se puede utilizar para reproducir notas durante un tiempo superior al que se puede especificar en el comando «play note», lo que puede resultar útil para reproducir muestras de sonido largas.

Cuando se utiliza en un canal que ya está reproduciendo una nota, si la duración establecida es inferior al tiempo que el canal lleva reproduciendo en ese momento, la nota se detendrá.

Si la duración se establece en -1 (65535), la nota se reproducirá indefinidamente hasta que el canal se silencie al establecer su volumen en cero o al establecer una duración inferior al tiempo que el canal lleva reproduciéndose en ese momento.

Devuelve 1 en caso de éxito y 0 en caso de fallo.

Antes de la versión 2.5.0 de Console8 VDP, este comando no devolvía ningún estado.

Este comando se añadió en la versión 2.2.0 de Console8 VDP.


## Comando 13: Establecer la frecuencia de muestreo

`VDU 23, 0, &85, channel, 13, sampleRate;`

Este comando permite ajustar la frecuencia de muestreo de un canal o del sistema de audio subyacente.

El principal uso previsto de este comando es permitir el ajuste de la frecuencia de muestreo del sistema de audio subyacente.  Esto puede utilizarse para mejorar la calidad de la reproducción de audio o para reducir el tiempo de procesamiento que necesita el VDP para reproducir audio.  Para ello, hay que especificar un número de canal de -1 (255).  La frecuencia de muestreo es un valor de 16 bits que especifica el número de muestras por segundo que se van a reproducir.

Por defecto, cuando se inicia el Agon, la frecuencia de muestreo del sistema de audio está fijada en 16 kHz (16,384 kHz para ser precisos).  Utilizar una frecuencia de muestreo más alta puede dar lugar a una calidad de audio ligeramente mejor, pero también consumirá más tiempo de procesamiento del VDP.  Las frecuencias de muestreo más altas pueden resultar útiles para la reproducción de muestras afinadas o para reproducir muestras que se hayan grabado a una frecuencia de muestreo más alta.

Al especificar un número de canal concreto, el efecto de este comando es que ese canal se comporte como si el sistema de audio subyacente funcionara a la frecuencia de muestreo indicada.  Esto puede utilizarse para ajustar el tono de un canal en relación con otros canales.  Esto significa que establecer una frecuencia de muestreo superior a la del sistema de audio subyacente hará que el tono de ese canal sea más grave que el de los demás canales, y viceversa.  Establecer un canal individual para que utilice una frecuencia de muestreo superior a la del sistema de audio subyacente no supondrá una mayor claridad para ese canal, y puede provocar una pérdida de calidad en el mismo.

Cambiar la frecuencia de muestreo del sistema de audio subyacente afectará a todos los canales y, al mismo tiempo, restablecerá la frecuencia de muestreo de todos los canales al mismo valor.  Esto significa que, si has configurado un canal concreto para que utilice una frecuencia de muestreo diferente a la del sistema de audio subyacente, dicho canal se restablecerá para que utilice la misma frecuencia de muestreo que el sistema de audio subyacente.

Al cambiar la frecuencia de muestreo del sistema de audio subyacente, la frecuencia de reproducción de las notas no se ve afectada por dicha frecuencia de muestreo, por lo que cambiarla no afectará al tono de las notas que se estén reproduciendo.

(Nota: existe un error en el sistema de audio subyacente que hace que, al cambiar la frecuencia de muestreo subyacente, cambie el tono de las notas que se estén reproduciendo en ese momento.  Si la siguiente nota reproducida en un canal tiene exactamente la misma frecuencia que la última nota, también se reproducirá con un tono incorrecto.  La reproducción de una nota con una frecuencia diferente solucionará este problema y todas las notas posteriores se reproducirán con el tono correcto.  Este problema no afecta a la reproducción de muestras.  Este error se corregirá en una futura versión.)

Devuelve 1 en caso de éxito y 0 en caso de fallo.

Antes de la versión 2.5.0 de Console8 VDP, este comando no devolvía ningún estado.

Este comando se añadió en la versión Console8 VDP 2.2.0.


## Comando 14: Establecer los parámetros de la forma de onda del canal

`VDU 23, 0, &85, channel, 14, parameter, value`

El uso exacto de este comando variará en función del tipo de forma de onda que utilice el canal.

| Parámetro | Descripción |
| --------- | ----------- |
| 0 | Ciclo de trabajo (0-255 para 0-100 %; solo aplicable a canales con una onda cuadrada configurada) |
| 2 | Volumen (0-127 para 0-100 %) |
| 3 | Frecuencia (solo los 8 bits inferiores) |
| &83 | Frecuencia (valor completo de 16 bits) |

Los bits superiores del byte de parámetro se utilizan para indicar la forma en que se interpretará el valor. Se definen los siguientes bits:

| Bit | (Hex) | Significado |
| --- | ----- | ------- |
| 7   | &80   | activado = valor de 16 bits, desactivado = valor de 8 bits |

Cuando se utiliza un valor de 16 bits, este se envía como dos bytes en orden «little-endian», es decir, con el byte menor primero.  Cuando se utiliza un valor de 8 bits, este se envía como un único byte.  Si se especifica un valor de 16 bits y solo se envía un byte, el siguiente byte enviado al VDP (que probablemente se pretendía utilizar para el siguiente comando VDU) se utilizará como byte alto del valor.

Si se proporciona un valor de 16 bits para un parámetro que solo admite un valor de 8 bits, el valor se truncará a 8 bits, es decir, se ignorarán los 8 bits más altos.

Es posible que futuras versiones de este comando admitan la configuración de otros parámetros, así como el uso de banderas (flags) en los bits superiores del byte del parámetro para indicar diferentes formas de interpretar el valor proporcionado.

(Es posible que las futuras versiones previstas de este comando admitan el ajuste del parámetro mediante un valor relativo, en lugar de uno absoluto, o que admitan el ajuste del parámetro mediante un multiplicador. Estas características aún no están disponibles.)

Devuelve 1 en caso de éxito y 0 en caso de fallo.

Este comando se añadió en la versión 2.5.0 de Console8 VDP.

