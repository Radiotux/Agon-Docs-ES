API de comandos almacenados en búfer del VDP
=========================

La API de comandos almacenados en búfer del VDP es una API de bajo nivel que permite crear búferes en el VDP. Estos búferes pueden utilizarse para secuencias de comandos que se ejecutarán posteriormente, para almacenar datos, así como para guardar mapas de bits, muestras de sonido y fuentes.

Mediante el uso de estas API, es posible tanto enviar comandos al VDP en forma de «paquetes» , como disponer de «funciones» o «procedimientos almacenados» que se pueden guardar en el VDP y ejecutar posteriormente.

Estos comandos se recogen en `VDU 23, 0, &A0, bufferId; command, [<arguments>]`.

Los ejemplos que se muestran a continuación están escritos en BBC BASIC.

Una fuente habitual de errores al enviar comandos al VDP desde BASIC mediante instrucciones VDU es olvidarse de utilizar un `;` después de un número para indicar que se debe enviar un valor de 16 bits. Si observas un comportamiento inesperado en tu código BASIC, esa es la causa más probable del problema.

Todos los comandos deben especificar un identificador de buffer como un entero de 16 bits.  Hay 65 534 buffers disponibles para uso general, con un identificador de buffer (el número 65 535) reservado para funciones especiales, que suele interpretarse como «buffer actual». Al igual que con el resto de comandos del VDP, estos valores de 16 bits se envían como dos bytes en orden little-endian, y se documentan según la sintaxis de BBC BASIC, como por ejemplo `bufferId;`.

Al reiniciar, todos los buffers estarán vacíos. Sin embargo, no se debe dar por sentado que los buffers estén vacíos al ejecutar el programa, ya que otros programas podrían haberlos utilizado previamente.  De hecho, es un caso de uso válido disponer de un programa «cargador» diseñado para ejecutarse antes que otro programa, con el fin de preparar un conjunto de buffers para que los utilice ese segundo programa.  Por lo tanto, es recomendable borrar los buffers antes de utilizarlos.

Un único buffer puede contener varios bloques.  Este enfoque permite que un buffer se vaya llenando gradualmente con el tiempo y que se envíen varios comandos al el VDP en un único paquete.  Esto puede resultar útil para enviar grandes cantidades de datos al VDP, como un mapa de bits de gran tamaño o una muestra de sonido, o para utilizar bloques más pequeños que contengan secuencias de comandos con el fin de hacer referencia más fácilmente a un comando individual (o incluso a fragmentos de secuencias de comandos).  Al dividir los datos de gran tamaño en paquetes más pequeños, es posible evitar que la pantalla permanezca bloqueada durante largos periodos de tiempo, lo que permite mostrar al usuario un indicador visual del progreso.

Muchos de los comandos admiten un desplazamiento dentro de un buffer.  Un desplazamiento suele ser un valor de 16 bits; sin embargo, dado que los buffers pueden superar los 64 kb, se ofrece un modo de desplazamiento «avanzado». Este modo avanzado permite especificar desplazamientos como valores de 24 bits y también proporciona un mecanismo para hacer referencia a bloques individuales dentro de un buffer. Cuando se utiliza este modo, el desplazamiento se envía como 3 bytes en orden little-endian. Si el bit más significativo de un desplazamiento avanzado está activado, esto indica que, _después_ del valor del desplazamiento, habrá un número de bloque de 16 bits, y que los 23bits restantes del valor de desplazamiento se aplicarán como desplazamiento dentro del bloque indicado.  El uso de desplazamientos de bloque puede resultar útil para modificar comandos dentro de los buffers, ya que facilita considerablemente la identificación de la ubicación de los parámetros dentro de los comandos.

En este momento, la API de comandos en búfer del VDP no envía ningún mensaje a MOS para indicar el estado de un comando, ni admite ningún mecanismo para enviar el contenido de los buffers a MOS. Es probable que esto cambie en el futuro, pero para ello será necesario modificar Agon-mos.

## Comando 0: Escribir un bloque en un buffer {#command-0}

`VDU 23, 0 &A0, bufferId; 0, length; <buffer-data>`

Este comando se utiliza para almacenar un bloque de datos (una secuencia de bytes) en un buffer del VDP.  La naturaleza exacta de estos datos puede variar.  Podría tratarse de una secuencia de comandos VDU que se puedan ejecutar más tarde, un mapa de bits, una muestra de sonido o simplemente una secuencia de bytes.  Cuando se utiliza para una secuencia de comandos VDU, esto permite, en la práctica, crear funciones o procedimientos almacenados.

Este es el comando más habitual para enviar datos al VDP.  Normalmente, se llamará primero al [comando 2](#command-2) para asegurarse de que el buffer está vacío y, a continuación, se realizarán una serie de llamadas a este comando para enviar datos al el buffer.  También se puede utilizar este comando para guardar una secuencia de comandos en un buffer para su posterior ejecución mediante [comando 1](#command-1).

Nota: no es necesario «crear un buffer» antes de escribir bloques en él; los buffers se crean automáticamente cuando se escribe el primer bloque en ellos.

El `bufferId` es un entero de 16 bits que identifica el buffer en el que se va a escribir.  Escribir varias veces en el mismo ID de buffer añadirá nuevos bloques a ese buffer.  Esto permite que un buffer se vaya a lo largo del tiempo, lo que, en esencia, permite enviar un comando al VDP en varios paquetes independientes.

Aunque la longitud de un bloque individual añadido mediante este comando está limitada a 65 535 bytes (ya que es el valor máximo que se puede enviar en un número de 16 bits), el tamaño total de un buffer, o de un bloque dentro de un buffer, _no_ está limitado a este tamaño, ya que se pueden añadir varios bloques a un buffer y los bloques se pueden [consolidar](#command-14).  Dado el tiempo que se tarda en enviar datos al VDP, es recomendable enviarlos en fragmentos más pequeños, como 1 kb de datos o menos cada vez.

Dado que la escritura en un único identificador de buffer es acumulativa con este comando, hay que asegurarse de que el buffer esté vacío antes de escribir en él.

Al construir una secuencia compleja de comandos, suele ser recomendable utilizar varios bloques dentro de un buffer.  Normalmente, esto resulta más fácil de programar, ya que, de lo contrario, calcular exactamente cuántos bytes tiene una secuencia de comandos puede resultar muy complicado.  También resulta más sencillo modificar secuencias de comandos divididas en varios bloques.

Como se ha mencionado anteriormente, es recomendable enviar grandes cantidades de datos, como mapas de bits o muestras de sonido, en fragmentos más pequeños.  Entre cada paquete de datos enviado a un buffer, el usuario puede realizar otras operaciones, como actualizar la pantalla para indicar el progreso.  Esto permite llevar a cabo operaciones de larga duración sin bloquear la pantalla, así como transferir al VDP cantidades de datos mayores de las que, de otro modo, serían viables dadas las limitaciones del eZ80.

Si se utiliza un ID de buffer de 65535 , este comando se ignorará y los datos se descartarán.  Esto se debe a que este ID de buffer está reservado para funciones especiales.

### Uso de búferes para mapas de bits {#bitmap-buffers}

Aunque es recomendable enviar mapas de bits en varios bloques, estos no pueden _utilizarse_ si están repartidos en varios bloques. Para utilizar un mapa de bits, sus datos deben estar en un único bloque contiguo, lo cual se consigue mediante el comando [consolidar bloques](#command-14).

Una vez que se dispone de un bloque listo para ser utilizado como mapa de bits, hay que seleccionar el buffer y, a continuación, crear un mapa de bits para ese buffer utilizando la API de mapas de bits y sprites.  Esto se hace con los siguientes comandos:

```
VDU 23, 27, &20, bufferId;              : REM Select bitmap (using a buffer ID)
VDU 23, 27, &21, width; height; format  : REM Create bitmap from buffer
```

Se puede encontrar información más detallada sobre las llamadas a la API de mapas de bits y sprites en la [documentación sobre mapas de bits y sprites](Bitmaps-API.md).

Hasta que no se haya realizado la se haya realizado la llamada «create bitmap», el buffer no se puede utilizar como mapa de bits. Esto se debe a que el sistema necesita conocer las dimensiones del mapa de bits, así como el formato de los datos. Por lo general, esto solo es necesario hacerlo una vez. El formato se indica como un valor de 8 bits, y se admiten los siguientes valores:

| Valor | Tipo     | Descripción |
| ----- | -------- | ----------- |
| 0     | RGBA8888 | RGBA, 8 bits por canal, con los bytes ordenados secuencialmente para rojo, verde, azul y alfa |
| 1     | RGBA2222 | RGBA, 2 bits por canal, con los bits ordenados de mayor a menor como alfa, azul, verde y rojo |
| 2     | Mono/Máscara | Monocromo, 1 bit por píxel |

Debes tener en cuenta que algunos [comandos de la API de mapas de bits](Bitmaps-API.md) utilizan un número de 8 bits para hacer referencia a los mapas de bits.  Estos se asignan automáticamente a buffers numerados en el rango 64000-64255 (`&FA00`-`&FAFF`).  Para calcular el número de buffers de un mapa de bits basta con sumar 64 000.

Se ha añadido otra llamada adicional a la API de mapas de bits y sprites, que permite añadir a los sprites mapas de bits a los que se hace referencia mediante un identificador de buffer.  Esto se realiza con el siguiente comando:

```
VDU 23, 27, &26, bufferId;              : REM Add bitmap to the current sprite
```

Por lo demás, este comando funciona de forma idéntica a `VDU 23, 27, 6`.

Cabe señalar que es posible modificar el buffer en el que se almacena un mapa de bits utilizando los comandos «ajustar contenido del buffer» y «invertir contenido» (`5` y `24`, respectivamente).  Esto te permite, por ejemplo, cambiar los colores de un mapa de bits o voltear una imagen horizontal o verticalmente.  Esto funcionará incluso con mapas de bits que se estén utilizando dentro de sprites.

El uso de comandos dirigidos a un buffer que crea nuevos bloques después de que un buffer haya sido designado como mapa de bits, como este comando, ["consolidar"](#command-14) o ["split"](#command-15), invalidará el mapa de bits y lo dejará fuera de uso.

### Uso de buffers para muestras de sonido

Al igual que con los mapas de bits, es recomendable enviar las muestras al VDP en varios bloques por las mismas razones.

A diferencia de los mapas de bits, el sistema de sonido puede reproducir muestras que se extienden a lo largo de varios bloques, por lo que no es necesario consolidar los buffers.  Como consecuencia de ello, el sistema de reproducción de muestras también es más tolerante con las modificaciones que se realicen en el buffer después de que se haya creado una muestra a partir de él, incluso si la muestra se está reproduciendo en ese momento.  Cabe señalar que dividir un buffer puede provocar un comportamiento inesperado si la muestra se está reproduciendo, como saltar a otras partes de la muestra.

Se puede encontrar información completa sobre el sistema de sonido en la [documentación de la API de audio](Enhanced-Audio-API.md).

Una vez que se dispone de un buffer que contiene uno o varios bloques listos para ser utilizados en una muestra de sonido, debe utilizarse el siguiente comando para indicar que se debe crear una muestra a partir de ese buffer:

```
VDU 23, 0, &85, 0, 5, 2, bufferId; format
```

El parámetro `format` es un valor de 8 bits que indica el formato de los datos de la muestra. Se admiten los siguientes valores:

| Valor | Descripción |
| ----- | ----------- |
| 0     | 8 bits con signo, 16 kHz |
| 1     | 8 bits sin signo, 16 kHz |

Una vez creada una muestra de esta forma, se puede seleccionar para su uso en un canal mediante el siguiente comando:

```
VDU 23, 0, &85, channel, 4, 8, bufferId;
```

Las muestras cargadas mediante el comando existente «cargar muestra» (`VDU 23, 0, &85, sampleNumber, 5, 0, length; lengthHighByte, <sample data>`) también se almacenan automáticamente en buffers.  Un número de muestra en este sistema está comprendido entre -1 y -128, pero se almacenan en el rango 64256-64383 (`&FB00`-`&FB7F`).  Para asignar un número a un rango de buffer, hay que invertirlo, restarle 1 y, a continuación, sumarle 64256.  Esto significa que el número de muestra -1 se almacena en el buffer 64256, el -2 en el buffer 64257, y así sucesivamente.

### Uso de buffers para secuencias de comandos

Los buffers resultan especialmente útiles para almacenar secuencias de comandos VDU que pueden ejecutarse más tarde.  Se puede considerar que un buffer lleno de comandos es una «función» o un «procedimiento almacenado» al que se puede recurrir más adelante.  Esto puede suponer importantes ventajas en cuanto al rendimiento, ya que invocar un buffer de comandos es mucho más rápido que enviar los mismos comandos desde el MOS al VDP cada vez que se necesitan.

Almacenar comandos es tan sencillo como enviar `VDU 23, 0, &A0, bufferId; 0, length;` y, a continuación, ejecutar los comandos de la VDU que se deseen almacenar como de costumbre.  En lugar de que esos comandos se ejecuten inmediatamente, se guardarán en el buffer.

La principal dificultad a la hora de almacenar secuencias de comandos en buffers radica en calcular el parámetro `length`, ya que los comandos de la VDU pueden variar en longitud.  Si se utiliza un valor de `length` demasiado corto, algunos bytes no se almacenarán en el buffer, por lo que el último comando podría quedar incompleto, y esos bytes serán interpretados como comandos por el procesador principal de comandos de la VDU, lo que probablemente provocará un comportamiento inesperado.  Por el contrario, un valor de `length` demasiado largo implica que los bytes de los comandos posteriores —que se pretendía enviar al procesador de comandos del VDP— se almacenarán en el buffer hasta que este se llene, lo que, de nuevo, provocará un comportamiento inesperado.

Hay dos estrategias que pueden ayudar en este caso.

En primer lugar, dividir secuencias de comandos complicadas en varios bloques puede facilitar el cálculo de la longitud de cada bloque.  Es mucho más sencillo contar los bytes utilizados por un pequeño número de comandos que calcular la longitud total de una secuencia larga de comandos.  Al ejecutar un buffer, no hay pérdida de rendimiento entre tener un único bloque largo de comandos o varios bloques más pequeños.  Este enfoque también puede facilitar la modificación posterior de las secuencias de comandos, ya que basta con cambiar un único bloque en lugar de tener que volver a calcular la longitud de toda la secuencia.  Sin embargo, sigue siendo bastante fácil equivocarse al contar el número de bytes de un bloque, por lo que hay que tener cuidado.

En segundo lugar, en lugar de calcular con exactitud cuántos bytes se necesitan para la secuencia que se desea guardar en un bloque, se puede optar por una longitud estimada que sea mayor de lo que realmente se necesita.  Tras enviar la secuencia de comandos que deseas guardar, para asegurarte de que el bloque quede definitivamente lleno, puedes enviar [comandos nulos](./VDU-Commands.md#vdu-0) (`VDU 0`, que ocupan `0` bytes) adicionales para rellenar el bloque hasta la longitud requerida.  Por precaución, el simple hecho de enviar tantos bytes cero como la longitud del bloque que hayas especificado garantiza de forma segura que el bloque se llene.  El procesador de comandos del VDP ignora esencialmente los bytes cero adicionales más allá de los que se almacenan en el bloque, y al ejecutar el bloque, los bytes cero adicionales almacenados también se ignorarán.

## Comando 1: Llamar a un buffer {#command-1}

`VDU 23, 0, &A0, bufferId; 1`

Este comando intentará ejecutar todos los comandos almacenados en el buffer con el ID indicado. Si el buffer no existe o está vacío, este comando no hará nada.

Básicamente, este comando pasa el contenido del buffer al procesador de comandos VDU del VDP y los ejecuta como si se hubieran enviado directamente al VDP.

Tal y como se ha señalado en el comando 0, es posible ir llenando un buffer con el tiempo enviando varios comandos para escribir en el mismo ID de buffer.  Al llamar a un buffer con varios bloques, estos se ejecutan en orden.

Hay que tener cuidado al utilizar este comando dentro de un buffer, ya que es posible crear un bucle infinito.  Por ejemplo, si un buffer contiene un comando para llamarse a sí mismo, esto dará lugar a un bucle infinito.  Esto provocará que el VDP se cuelgue, y la única forma de recuperarse de ello es reiniciar el VDP.

El uso de un `bufferId` de -1 (65535) hará que se ejecute el buffer actual. Esto puede resultar útil para crear bucles dentro de un buffer. Se ignorará si se utiliza fuera de una secuencia de comandos almacenada en buffer.

## Comando 2: Borrar un buffer {#command-2}

`VDU 23, 0 &A0, bufferId; 2`

Este comando borrará el buffer con el ID indicado. Si el buffer no existe, este comando no hará nada.

Ten en cuenta que esto borra todos los bloques enviados a un buffer mediante el comando 0, no solo el último. Es decir, si has ido acumulando datos en un buffer a lo largo del tiempo enviando varios comandos para escribir en el mismo ID de buffer, este comando borrará todos esos comandos.

Si se ejecuta este comando con un valor de `bufferId` igual a -1 (65535), se borrarán todos los buffers.

## Comando 3: Crear un buffer en el que se pueda escribir {#create-buffer}

`VDU 23, 0 &A0, bufferId; 3, length;`

Nota: es muy poco habitual que quieras utilizar este comando.  En general, lo mejor es crear nuevos buffers mediante el comando [write buffer](#command-0).  No es necesario utilizar este comando para crear un buffer antes de usar el comando [write buffer](#command-0); hacerlo suele provocar errores, ya que acabarás teniendo _dos_ bloques en el buffer, el primero de los cuales estará vacío.  El uso de este comando para crear un buffer en el que almacenar datos de referencia puede sustituirse en gran medida mediante el uso de [Variables VDP](./VDP-Variables.md).

Este comando creará un nuevo buffer en el que se puede escribir con el ID indicado. Si ya existe un buffer con ese ID, este comando no hará nada; por lo tanto, es posible que quieras [borrar el buffer](#command-2) primero antes de utilizar este comando.  Este comando se diseñó principalmente para crear un buffer que se pueda utilizar para capturar la salida mediante el comando ["set output stream"](#command-4), o para almacenar datos que puedan utilizarse en otros comandos.

Si deseas utilizar este comando para crear un buffer en el que almacenar datos del programa, tras ejecutarlo lo habitual es utilizar la operación «set» del comando ["buffer adjust"](#command-5) para modificar el contenido del buffer.  Dado que el comando [buffer adjust](#command-5) no requiere un «buffer grabable», esto no es recomendable; por lo general, resulta más sencillo utilizar el comando 0 para escribir un bloque de datos en un buffer.

Este nuevo buffer será un único bloque vacío en el momento de su creación, que contendrá ceros.

El parámetro `length` es un entero de 16 bits que especifica el tamaño máximo del buffer.  Este es el número máximo de bytes que se pueden almacenar en el buffer.

Tras crear un buffer con este comando, es posible utilizar el comando [escribir buffer](#command-0) para escribir más bloques en el buffer, aunque _probablemente_ no sea recomendable.

Si se utiliza este comando con un valor de `bufferId` igual a `65535` (-1) y `0` se ignorará, ya que estos valores tienen un significado especial para los buffers grabables.  Véase [comando 4](#command-4).

## Comando 4: Establecer el flujo de salida en un buffer {#command-4}

`VDU 23, 0 &A0, bufferId; 4`

No utilices este comando. Es casi seguro que no haga lo que quieres o esperas.

Nota: La intención original de este comando era proporcionar una forma de que las secuencias de comandos almacenadas en el buffer pudieran acceder a la información de estado del VDP.  En general, esto ya no es necesario, ya que casi toda esta funcionalidad está ahora disponible a través de [Variables VDP](./VDP-Variables.md) de una forma mucho más fácil de usar.  Otro uso alternativo de este comando era impedir que los paquetes del protocolo VDP se enviaran a MOS; en VDP 2.15 se puede suprimir el siguiente paquete del protocolo VDP configurando la variable VDP `&103`, lo cual es un enfoque mucho más seguro.

Este comando modifica el «flujo de salida» actual del VDP, lo que permite que los paquetes de datos del [protocolo VDP](./System-Commands.md#vdp-serial-protocol) se envíen a un buffer o se impida su envío, en lugar de enviarlos al MOS.

El flujo de salida predeterminado para el procesador de comandos principal de la VDU es el canal de comunicaciones desde el VDP al MOS que se ejecuta en el eZ80.

Los cambios realizados con este comando se aplican al flujo de comandos actual y a cualquier otra secuencia de comandos almacenada en el buffer que se invoque desde dentro de dicha secuencia.  Una vez que la secuencia de comandos almacenada en el buffer haya finalizado, el flujo de salida se restablecerá a su valor original.  (Ten en cuenta que, desde la versión 2.8 hasta la 2.14 del VDP, un error impedía que se observara este comportamiento, y cualquier cambio en el flujo de salida se aplicaba de forma global y permanente.  Esto se ha corregido en la versión 2.15 del VDP.)

El búfer de destino debe ser un búfer en el que se pueda escribir, creado con [comando 3](#create-buffer), o uno de los dos identificadores de búfer especiales. Si el búfer no existe, o si el primer bloque del búfer de destino no es escribible, este comando no realizará ninguna acción.

En realidad, esta es una forma poco adecuada de capturar información sobre el estado del VDP, ya que no se tiene control total sobre cuándo se envían los paquetes del protocolo VDP.

Los dos identificadores de buffer especiales son:

- `65535` (-1): Esto elimina/desconecta el flujo de salida.  Cualquier interacción posterior que provoque el envío de paquetes del protocolo VDP hará que dichas respuestas se descarten o se ignoren.
    * Esto incluye tanto las respuestas a los comandos de la VDU como las interacciones del usuario, tales como los eventos de actualización del teclado o del ratón.
- `0`: Esto restablecerá el flujo de salida a su valor original para el flujo de comandos actual.  Normalmente, será el canal de comunicaciones del VDP al MOS que se ejecuta en el eZ80, pero puede que no sea así si se ha realizado una llamada anidada.
    * Nota: Desde la versión 2.8 hasta la 2.14 del VDP, establecer el flujo de salida en 0 siempre restablecía el flujo de salida al canal de comunicación del MOS.  Se trataba de un error que se ha corregido en la versión 2.15 del VDP.

Cabe señalar que solo se puede escribir en los buffers grabables hasta que se haya ; una vez que esto ocurra, no se escribirán más datos en el buffer.  Actualmente no es posible «rebobinar» un flujo de salida.  Si utilizas el comando para capturar paquetes del protocolo VDP, debes asegurarte de que el buffer sea lo suficientemente grande como para capturar todos los datos que se espera que se escriban en él.  La única forma actual de «rebobinar» un flujo de salida es borrar el buffer y crear uno nuevo, para luego volver a llamar a «set output stream» con el buffer recién creado.

Este comando debe utilizarse con precaución, ya que puede provocar un comportamiento inesperado si se utiliza incorrectamente.  Se recomienda encarecidamente utilizar este comando únicamente desde dentro de una secuencia de comandos con buffer.  Si lo utilizas fuera de una secuencia de comandos almacenada en buffer, es importante recordar restablecer el canal de salida original utilizando `VDU 23, 0, &A0, 0; 4`.  Si no lo haces, el VDP dejará de comunicarse con el MOS, por lo que no se transmitirá información básica como las pulsaciones de teclas, lo que provocará que tu Agon se cuelgue.

A partir de la versión 2.15, cuando este comando se utilice fuera de una secuencia de comandos almacenada en el buffer, el cambio será temporal, lo que te protegerá del bloqueo que acabamos de describir.  Tan pronto como el VDP detecte que el flujo de comandos actual ha finalizado (es decir, no hay comandos pendientes y se ha realizado una actualización de pantalla), el flujo de salida se restablecerá para comunicarse con MOS.  Esto puede resultar útil para realizar algunas operaciones que establecerán [Variables VDP](./VDP-Variables.md) sin tener que preocuparse de que también envíen datos de vuelta a MOS.

## Comando 5: Ajustar el contenido del buffer {#command-5}

`VDU 23, 0, &A0, bufferId; 5, operation, offset; [count;] <operand>, [arguments]`

Este comando ajustará el contenido de un buffer, en una posición determinada.  La naturaleza exacta del ajuste dependerá de la operación utilizada.

Si se pasa un `bufferId` de -1 (65535) a este comando, se ajustará el contenido del buffer actual.  Esto solo funcionará si este comando se utiliza dentro de una secuencia de comandos almacenada en el buffer; de lo contrario, el comando no hará nada.

El conjunto básico de operaciones de ajuste es el siguiente:

| Operación | Descripción |
| --------- | ----------- |
| 0 | NOT |
| 1 | Negación |
| 2 | Establecer valor |
| 3 | Suma |
| 4 | Suma con acarreo |
| 5 | AND |
| 6 | OR |
| 7 | XOR |

Todas estas operaciones modificarán un byte situado en el desplazamiento indicado del buffer.  La única excepción es la operación «Suma con acarreo», que además almacenará el valor del «acarre» en el byte situado en el desplazamiento _siguiente_.  A excepción de NOT y Negar, cada comando requiere que se especifique un valor de operando.

Para invertir los bits de un byte en el desplazamiento 12 del buffer 3, habría que utilizar la operación NOT, por lo que se emplearía el siguiente comando:
```
VDU 23, 0, &A0, 3; 5, 0, 12;
```

Para sumar 42 al byte situado en el desplazamiento 12 del buffer 3, habría que utilizar la operación «Suma», por lo que se emplearía el siguiente comando:
```
VDU 23, 0, &A0, 3; 5, 3, 12; 42
```

Al utilizar la suma con acarreo, el valor de acarreo se almacena en el byte situado en el desplazamiento siguiente. Por lo tanto, para sumar 42 al byte situado en el desplazamiento 12 del buffer 3 y almacenar el valor de acarreo en el byte situado en el desplazamiento 13, habría que utilizar la operación «Suma con acarreo», por lo que se emplearía el siguiente comando:
```
VDU 23, 0, &A0, 3; 5, 4, 12; 42
```

### Operaciones avanzadas

Aunque estas operaciones son útiles, no son especialmente potentes, ya que solo operan con un byte a la vez, con un valor de operando fijo, y es posible que no puedan alcanzar todos los bytes del buffer. Para solucionar esto, la API admite una serie de operaciones avanzadas.

El valor de la operación utilizado es un valor de 8 bits en el que se pueden activar determinados bits para modificar el comportamiento de la operación. Se definen los siguientes bits:

| Bit | Descripción |
| --- | ----------- |
| &10 | Utilizar desplazamientos «avanzados» |
| &20 | El operando es un valor obtenido del buffer (ID del buffer y un desplazamiento) |
| &40 | Se deben ajustar varios valores de destino |
| &80 | Se deben utilizar varios valores de operando |

Estos bits se pueden combinar entre sí para modificar el comportamiento de la operación.

Básicamente, este comando ajusta los valores del buffer en un desplazamiento determinado, un byte cada vez.  Cuando se utiliza cualquiera de las variantes «múltiples», debe proporcionarse un valor de 16 bits `count` para indicar cuántos bytes deben modificarse.

Los desplazamientos avanzados se envían como un valor de 24 bits en orden little-endian, lo que permite ajustar buffers de más de 64 kb.  Si se activa el bit más significativo de este valor de 24 bits, el valor de 16 bits que sigue inmediatamente al desplazamiento se utiliza como número de índice de bloque, y los 23 bits restantes del valor de desplazamiento se utilizan como desplazamiento dentro de ese bloque.  Cuando se ha activado el bit de modo de desplazamiento «avanzado», todos los desplazamientos asociados a este comando deben enviarse como desplazamientos avanzados.

El modo «valor obtenido del buffer» permite que el valor del operando se obtenga de un buffer.  El operando enviado como parte del comando en este caso es un par de valores de 16 bits que indican el identificador del buffer y el desplazamiento para señalar de dónde debe obtenerse el valor real del operando.  Un identificador de buffer de operando de -1 (65535) se interpretará como «este buffer» y, por lo tanto, solo puede utilizarse dentro de una secuencia de comandos con buffer. Si se utiliza el modo de desplazamiento avanzado, el valor del operando es un valor de desplazamiento avanzado.

El modo de «valores de destino múltiples» permite ajustar varios bytes a la vez.  Cuando se utiliza este modo, debe proporcionarse el valor `count` para indicar cuántos bytes deben ajustarse.  A menos que también se utilice el modo de «valores de operando múltiples», el valor del operando se aplica a todos los bytes ajustados.

El modo «múltiples valores de operando» permite utilizar varios valores de operando.  Cuando se utiliza este modo, debe proporcionarse el valor `count` para indicar cuántos valores de operando deben utilizarse.  Esto permite, por ejemplo, sumar varios bytes en un buffer.  Cuando este modo se utiliza junto con el modo de «múltiples valores de destino», el número de valores de operando debe coincidir con el número de valores de destino, y la operación se realiza byte a byte.

A continuación se muestran algunos ejemplos de operaciones avanzadas:

Invertir los bits de 7 bytes del buffer 3 a partir del desplazamiento 12:
```
VDU 23, 0, &A0, 3; 5, &40, 12; 7;
```
Esto utiliza la operación 0 (NOT) con el modificador de «múltiples valores de destino» (&40).

Suma 42 a cada uno de los 7 bytes del buffer 3 a partir del desplazamiento 12:
```
VDU 23, 0, &A0, 3; 5, &43, 12; 7; 42
```

Establece el byte en el desplazamiento 12 del cuarto bloque del buffer 3 en 42:
```
VDU 23, 0, &A0, 3; 5, &12, 12; &80, 4; 42
```
Aquí se utiliza la operación 2 (Establecer) con el modificador «desplazamientos avanzados» (&10).  Dado que BBC BASIC no entiende de forma nativa cómo enviar valores de 24 bits, se envía como el valor de 16bit `12;` seguido de un byte con su bit más significativo activado `&80` para completar el desplazamiento de 24 bits en orden little-endian.  Dado que el bit más significativo del desplazamiento está activado, esto indica que el siguiente valor de 16será un índice de bloque, `4;`.  Por último, se envía el valor que se va a escribir, `42`.

Una operación como esta podría utilizarse para establecer la posición como parte de un comando de dibujo.

Establecer el valor del buffer 3 en el desplazamiento 12 como la suma de los cinco valores 1, 2, 3, 4, 5:
```
VDU 23, 0, &A0, 3; 5, 2, 12; 0  : REM clear out the value at offset 12 (set it to 0)
VDU 23, 0, &A0, 3; 5, &83, 12; 5; 1, 2, 3, 4, 5
```

Realizar una operación de «AND» entre los 7 bytes del buffer 3 a partir del desplazamiento 12 y los 7 bytes del buffer 4 a partir del desplazamiento 42:
```
VDU 23, 0, &A0, 3; 5, &E5, 12; 7; 4; 42;
```

Dado que trabajamos en un sistema «little-endian», los enteros de más de un byte se envían con el byte menos significativo primero.  Esto significa que la operación de suma con acarreo puede utilizarse para sumar enteros de cualquier tamaño, siempre que tengan el mismo tamaño.  Para ello, deben utilizarse tanto el modo «múltiples valores de destino» como los de «múltiples valores de operando».

Los siguientes comandos sumarán un entero de 16 bits, 24 bits, 32 bits y de 40 bits, todos ellos dirigidos al valor almacenado en el buffer 3 a partir del desplazamiento 12, y todos utilizando el valor de operando 42:
```
VDU 23, 0, &A0, 3; 5, &C4, 12; 2; 42;  : REM 2 bytes; a 16-bit integer
VDU 23, 0, &A0, 3; 5, &C4, 12; 3; 42; 0  : REM 3 bytes; a 24-bit integer
VDU 23, 0, &A0, 3; 5, &C4, 12; 4; 42; 0;  : REM 4 bytes; a 32-bit integer
VDU 23, 0, &A0, 3; 5, &C4, 12; 5; 42; 0; 0  : REM 5 bytes; a 40-bit integer
```
Fíjate en cómo se rellena el valor de operando con ceros para que coincida con el tamaño del valor de destino.  `42;` se utiliza como base para enviar un valor de 16 bits, al que se añaden ceros de 8 o 16 bits para completarlo hasta el tamaño requerido.  El valor de «acumulado» se almacenará en el siguiente desplazamiento del buffer de destino tras el valor de destino completo.  Así, para un valor de 16 bits, el acumulado se almacenará en el desplazamiento 14; para un valor de 24 bits, se almacenará en el desplazamiento 15, y así sucesivamente.


## Comando 6: Llamar a un buffer de forma condicional {#command-6}

`VDU 23, 0, &A0, bufferId; 6, operation, <checkBufferId; checkOffset; | vduVariableId;> [arguments]`

Este comando llamará condicionalmente a un buffer si se cumple la operación condicional.  Este comando funciona de manera similar al comando «Ajustar el contenido del buffer».

Con este comando, un ID de buffer de 65535 (-1) se interpreta siempre como «buffer actual», por lo que solo puede utilizarse dentro de una secuencia de comandos almacenada en buffer.  Si se utiliza fuera de una secuencia de comandos almacenada en buffer, este comando no hará nada.

El conjunto básico de operaciones de condición es el siguiente:

| Operación | Descripción |
| --------- | ----------- |
| 0 | Existe (el valor es distinto de cero) |
| 1 | No existe (el valor es cero) |
| 2 | Igual |
| 3 | No igual |
| 4 | Menor que |
| 5 | Mayor que |
| 6 | Menor o igual que |
| 7 | Mayor o igual que |
| 8 | Y |
| 9 | O |

El valor que se comprueba se obtiene del ID y el desplazamiento del buffer de comprobación especificado, o de una [Variable VDP](VDP-Variables.md).  A excepción de «Existe» y «No existe», cada comando requiere que se especifique un argumento de valor de operando con el que realizar la comprobación.

El valor de operación utilizado es un valor de 8 bits que puede tener bits activados para modificar el comportamiento de la operación. Se definen los siguientes bits:

| Valor del bit | Descripción |
| --- | ----------- |
| &10 | Utilizar desplazamientos avanzados |
| &20 | El argumento del valor del operando es un valor obtenido del buffer (ID del buffer y un desplazamiento) |
| &40 | El valor que se va a comprobar es un [VDP Variable](VDP-Variables.md) * |
| &80 | Comparar valores de 16* |

\* Estos bits de indicador solo son compatibles a partir de la versión VDP 2.12.0.

Estos modificadores se pueden combinar entre sí para modificar el comportamiento de la operación.

Cuando se activa el bit `&20` en el byte de operación de condición, el valor con el que se va a comparar se obtiene de un buffer, por lo que los argumentos proporcionados deben ser un identificador de buffer y un desplazamiento (que puede ser un desplazamiento avanzado, si se activa el bit correspondiente).

Hasta la versión VDP 2.11.0, ambas incluidas, todas las comparaciones se realizaban únicamente con valores de 8 bits.  A partir de la versión VDP 2.12.0, es posible especificar que los valores a comparar sean de 16 bits activando el bit `&80` en el byte de operación; en ese caso, el argumento del valor del operando debe ser un valor de 16 bits.

Las comparaciones de valores superiores a 16 bits no son compatibles directamente.  Si necesitas comparar valores más grandes, tendrás que desglosarlos en valores más pequeños y compararlos por separado, repartiendo las comparaciones entre varios buffers.

Si el valor que se va a comprobar es una variable VDP, se deben omitir el argumento de ID del buffer de comprobación y el desplazamiento, y enviar en su lugar un ID de variable de 16 bits. Las operaciones «exists» y «not exists» para variables son una comprobación real de existencia, en lugar de comparar el valor con cero.  Para todas las demás operaciones, si la variable no existe, el resultado de la operación se considerará falso.

(Cuando el valor que se va a comprobar _no_ es una variable VDP, siempre se debe proporcionar el argumento `checkOffset;` . Al igual que con otros comandos, este puede ser un desplazamiento avanzado.)

Las operaciones `AND` y `OR` son operaciones lógicas, por lo que el valor del operando se utiliza como valor booleano.  Cualquier valor distinto de cero se considera verdadero, y el cero se considera falso.  Por lo tanto, estas operaciones resultan más útiles cuando se utilizan con valores de operando extraídos del buffer (operaciones &28, &29, &38 y &39).

A continuación se muestran algunos ejemplos de operaciones condicionales:

Llamar al buffer 7 si el valor del buffer 12 en el desplazamiento 5 existe (es distinto de cero):
```
VDU 23, 0, &A0, 7; 6, 0, 12; 5;
```

Llama al buffer 8 si el valor del buffer 12 en el desplazamiento 5 no existe (es cero):
```
VDU 23, 0, &A0, 8; 6, 1, 12; 5;
```

Combinar los dos ejemplos anteriores equivale, en la práctica, a «si el valor existe, llama al buffer 7; de lo contrario, llama al buffer 8»:
```
VDU 23, 0, &A0, 7; 6, 0, 12; 5;
VDU 23, 0, &A0, 8; 6, 1, 12; 5;
```

Llama al buffer 3 si el valor del buffer 4 en el desplazamiento 12 es igual a 42:
```
VDU 23, 0, &A0, 3; 6, 2, 4; 12; 42
```

Llama al buffer 5 si el valor del buffer 2 en el desplazamiento 7 es menor que el valor del buffer 2 en el desplazamiento 8:
```
VDU 23, 0, &A0, 5; 6, &24, 2; 7; 2; 8;
```

## Comando 7: Saltar a un buffer {#command-7}

`VDU 23, 0, &A0, bufferId; 7`

Este comando saltará al buffer con el ID indicado. Si el buffer no existe o está vacío, este comando no hará nada.

Básicamente, funciona igual que el comando de llamada (comando 1), salvo que no devuelve el control al llamante.  Por lo tanto, este comando resulta útil para crear bucles.

El uso de este comando para saltar al buffer 65535 (ID de buffer -1) se interpreta como un «salto al final del buffer actual». Esto devolverá la ejecución al llamante y puede resultar útil para salir de un bucle.

## Comando 8: Salto condicional a un buffer {#command-8}

`VDU 23, 0, &A0, bufferId; 8, operation, checkBufferId; checkOffset; [arguments]`

Este comando funciona de manera similar al comando «Llamar condicionalmente a un buffer» (comando 6), salvo que saltará al buffer si se cumple la condición.

Al igual que con el comando «Salto a un buffer» (comando 7), un salto al buffer 65535 se trata como un «salto al final del buffer actual».

## Comando 9: Salto a un desplazamiento en un buffer

`VDU 23, 0, &A0, bufferId; 9, offset; offsetHighByte, [blockNumber;]`

Este comando saltará al desplazamiento indicado en el buffer con el ID especificado. Si el buffer no existe o está vacío, este comando no realizará ninguna acción.

El desplazamiento en este comando es siempre un desplazamiento «avanzado» , expresado como un valor de 24 bits en orden little-endian.  Al igual que con otros usos de desplazamientos avanzados, si el bit más significativo está activado en el byte alto del valor del desplazamiento, también debe proporcionarse un número de bloque.

Al saltar a un desplazamiento, el uso del ID de buffer 65535 se interpreta como «salto dentro del buffer actual».  Esto puede resultar útil para crear bucles dentro de un buffer o al construir secuencias de comandos que puedan copiarse en varios buffers.

Saltar a un desplazamiento que se encuentre más allá del final del buffer equivale a saltar al final del buffer.

## Comando 10: Salto condicional a un desplazamiento en un buffer {#command-10}

`VDU 23, 0, &A0, bufferId; 10, offset; offsetHighByte, [blockNumber;] operation, <checkBufferId; checkOffset; | vduVariableId;> [arguments]`

Un salto condicional con un desplazamiento funciona de manera similar al comando «Llamada condicional a un buffer» (comando 6), excepto que saltará al desplazamiento indicado en el buffer si se cumple la condición.

Al igual que con el comando «Salto a un desplazamiento en un buffer» (comando 9), el desplazamiento en este comando es siempre un desplazamiento «avanzado» , expresado como un valor de 24 bits en orden little-endian, y se aplican las reglas habituales para los desplazamientos avanzados.  Del mismo modo, el uso del ID de buffer 65535 se interpreta como «saltar dentro del buffer actual».

## Comando 11: Llamada a un buffer con un desplazamiento

`VDU 23, 0, &A0, bufferId; 11, offset; offsetHighByte, [blockNumber;]`

Funciona igual que «Llamar a un buffer» (comando 1), salvo que también acepta un desplazamiento avanzado.

## Comando 12: Llamada condicional a un buffer con un desplazamiento

`VDU 23, 0, &A0, bufferId; 12, offset; offsetHighByte, [blockNumber;] operation, <checkBufferId; checkOffset; | vduVariableId;> [arguments]`

Funciona igual que el comando «Llamada condicional a un buffer» (comando 6), salvo que también acepta un desplazamiento avanzado. Comando 13: Copiar bloques de varios buffers a un único buffer {#command-13}

`VDU 23, 0, &A0, targetBufferId; 13, sourceBufferId1; sourceBufferId2; ... 65535;`

Este comando copiará el contenido de varios buffers a un único buffer.  Los buffers de los que se va a copiar se especifican como una lista de identificadores de buffer, terminada por un identificador de buffer de -1 (65535).  Los buffers se copian en el orden en que se especifican.

Se trata de una copia por bloques, por lo que los bloques de los buffers de origen se copian en el buffer de destino. Los bloques se copian en el orden en que aparecen en los buffers de origen.

El buffer de destino se sobrescribirá con el contenido de los buffers de origen.  Sin embargo, esto no se llevará a cabo hasta que se hayan recopilado y copiado todos los datos.  Por lo tanto, el buffer de destino puede incluirse en la lista de buffers de origen.

Si se especifica un buffer de origen que no existe, o un buffer de origen que está vacío, dicho buffer se ignorará.  Si no se especifica ningún buffer de origen, o todos los búferes de origen están vacíos, el búfer de destino se vaciará.

La lista de búferes de origen puede contener ID de búfer repetidos. Si se repite un ID de búfer, los bloques de ese búfer se copiarán varias veces en el búfer de destino.

Si no hay memoria suficiente disponible en el VDP para completar este comando, este fallará y el buffer de destino permanecerá sin cambios.

## Comando 14: Consolidar bloques en un buffer {#command-14}

`VDU 23, 0, &A0, bufferId; 14`

Toma todos los bloques del buffer y los consolida en un único bloque.  Esto resulta útil para los mapas de bits, ya que permite construir un mapa de bits a lo largo del tiempo en varios bloques y, a continuación, consolidarlo en un único bloque para utilizarlo como mapa de bits.

Si no hay memoria suficiente disponible en el VDP para completar este comando, fallará y el buffer permanecerá sin cambios.

## Comando 15: Dividir un buffer en varios bloques {#command-15}

`VDU 23, 0, &A0, bufferId; 15, blockSize;`

Divide un buffer en varios bloques.  El parámetro `blockSize` es un entero de 16bits que especifica el tamaño deseado de cada bloque.  Si los datos de origen no son un múltiplo del tamaño del bloque, el último bloque será más pequeño que el tamaño especificado.

Si este comando se utiliza en un buffer que ya está dividido en varios bloques, estos se consolidarán primero y, a continuación, se volverán a dividir según el nuevo tamaño de bloque.

Si no hay memoria suficiente disponible en el VDP para completar este comando, este fallará y el buffer permanecerá sin cambios.

## Comando 16: Dividir un buffer en varios bloques y distribuirlos entre varios búferes

`VDU 23, 0, &A0, bufferId; 16, blockSize; [targetBufferId1;] [targetBufferId2;] ... 65535;`

Divide un buffer en varios bloques, tal y como se describe en el comando 15, pero a continuación distribuye los bloques resultantes entre los búferes de destino. Los búferes de destino se especifican como una lista de identificadores de búfer, terminada por un identificador de búfer de -1 (65535).

Los bloques se distribuyen entre los buffers de destino en el orden en que se especifican, y la distribución se repetirá entre los buffers hasta que se hayan repartido todos los bloques.  Los buffers de destino se vaciarán antes de que los bloques se distribuyan entre ellos.

Esto significa que, si el buffer de origen tiene, por ejemplo, un tamaño de 100 bytes y lo dividimos utilizando un tamaño de bloque de 10 bytes, obtendremos 10 bloques.  Si a continuación distribuimos esos bloques entre 3 bufferes de destino, el primer buffer contendrá los bloques 1, 4, 7 y 10; el segundo, los bloques 2, 5 y 8; y el tercero, los bloques 3, 6 y 9.

Este comando intenta garantizar que, en caso de que no haya memoria suficiente disponible en el VDP para completar el comando, los destinos se mantengan tal y como estaban antes de ejecutar el comando.  Sin embargo, esto puede que no siempre sea posible. El primer paso de este comando consiste en consolidar el buffer de origen en un único bloque, y esto puede fallar por falta de memoria. Si eso ocurre, todos los buffers se mantendrán tal y como estaban. No obstante, tras esto, los buffers de destino se borrarán. Si no hay memoria suficiente para dividir correctamente el buffer en varios bloques, la llamada se interrumpirá y los buffers de destino quedarán vacíos.

## Comando 17: Dividir un buffer y distribuirlo entre bloques, comenzando por el ID del buffer de destino

`VDU 23, 0, &A0, bufferId; 17, blockSize; targetBufferId;`

Al igual que los dos comandos anteriores, este dividirá un buffer en varios bloques. A continuación, distribuirá los bloques entre los buffers a partir del ID del buffer de destino, incrementando dicho ID hasta que se hayan distribuido todos los bloques.

Los bloques de destino se borrarán antes de que se almacene un bloque en ellos.  Cada buffer de destino contendrá un único bloque.  La excepción a esto se da si el ID del buffer de destino alcanza el 65534, ya que no es posible almacenar un bloque en el buffer 65535.  En este caso, se colocarán varios bloques en el buffer 65534.

Con este comando, si no hay memoria suficiente disponible en el VDP para completarlo, fallará y los buffers de destino permanecerán sin cambios.

## Comando 18: Dividir un buffer en bloques por ancho

`VDU 23, 0, &A0, bufferId; 18, width; blockCount;`

Este comando divide un buffer en un número determinado de bloques; para ello, primero divide el buffer en bloques de un ancho determinado (número de bytes) y, a continuación, agrupa esos bloques en el número de bloques especificado.

Esto resulta útil para dividir un mapa de bits en varias columnas independientes, que luego pueden manipularse individualmente.  Esto puede resultar útil para trabajar con hojas de.

## Comando 19: Dividir por ancho en bloques y distribuir entre los buffers de destino

`VDU 23, 0, &A0, bufferId; 19, width; [targetBufferId1;] [targetBufferId2;] ... 65535;`

Este comando funciona esencialmente igual que el comando 18, pero el número de bloques viene determinado por el número de búferes de destino especificados.  Los bloques se distribuyen entre los búferes de destino en el orden en que se especifican, colocándose un bloque en cada uno de ellos.  Los búferes de destino se especifican como una lista de identificadores de buffer, terminada por un identificador de buffer de -1 (65535).

## Comando 20: Dividir por anchura en bloques y distribuirlos entre los bloques a partir del identificador del buffer de destino

`VDU 23, 0, &A0, bufferId; 20, width; blockCount; targetBufferId;`

Este comando funciona básicamente igual que el comando 18, pero los bloques generados se distribuyen entre los bloques a partir del ID del buffer de destino, tal y como se indica en el comando 17.

## Comando 21: Distribuir los bloques de un búfer entre varios búferes de destino

`VDU 23, 0, &A0, bufferId; 21, [targetBufferId1;] [targetBufferId2;] ... 65535;`

Distribuye los bloques de un búfer entre varios búferes de destino.  Los búferes de destino se especifican como una lista de identificadores de búfer, terminada por un identificador de búfer de -1 (65535).  Los bloques se distribuyen entre los buffers de destino en el orden en que se especifican, y la distribución se repetirá entre los buffers hasta que se hayan distribuido todos los bloques.

Cabe señalar que este comando no copia los bloques ni los mueve. A menos que el buffer de origen se haya incluido en la lista de destinos, permanecerá completamente intacto. Los bloques distribuidos entre los buffers de destino apuntarán a la misma memoria que los bloques del buffer de origen. Las operaciones para modificar los datos del buffer de origen también modificarán los datos de los buffers de destino. Sin embargo, el borrado del buffer de origen no borrará los buffers de destino.

## Comando 22: Distribuir bloques de un buffer entre los bloques que comienzan en el ID del buffer de destino

`VDU 23, 0, &A0, bufferId; 22, targetBufferId;`

Distribuye los bloques de un buffer entre los bloques que comienzan en el ID del buffer de destino.

Esto funciona esencialmente igual que el comando 21, y se aplican las mismas notas sobre la copia y el desplazamiento de bloques.  Los bloques se distribuyen de la misma manera que en los comandos 17 y 20.

## Comando 23: Invertir el orden de los bloques de un buffer

`VDU 23, 0, &A0, bufferId; 23`

Invierte el orden de los bloques de un buffer.

## Comando 24: Invertir el orden de los datos de los bloques dentro de un buffer

`VDU 23, 0, &A0, bufferId; 24, options, [valueSize;] [chunkSize;]`

Invierte el orden de los datos dentro de los bloques de un buffer.  El parámetro `options` es un valor de 8 bits en el que los bits activados en ese byte determinan el comportamiento de la operación.  Se definen los siguientes bits:

| Valor del bit | Descripción |
| --- | ----------- |
| 1   | Los valores tienen un tamaño de 16 bits |
| 2   | Los valores tienen un tamaño de 32 bits |
| 3 (1+2) | Si ambos bits de tamaño de valor están activados, entonces se debe enviar un argumento `valueSize;` como valor de 16 bits |
| 4   | Invierte los datos del tamaño elegido dentro de los fragmentos de datos, utilizando un `chunkSize;` enviado como valor de 16 bits |
| 8   | Invierte bloques |

Si no se establece ningún tamaño de valor en el byte de opciones (es decir, los dos bits inferiores son ambos cero), se supone que el tamaño del valor es de 8 bits.

Para mayor claridad, la tabla anterior muestra cómo se utilizan los bits dentro del byte `options`.  Estos se pueden combinar, por lo que utilizar un valor de `6` para las opciones indicaría valores de 32 bits (bit 2) y la inversión dentro de los fragmentos (bit 4), y un argumento `chunkSize;` debe enviarse como un valor de 16 bits.

Probablemente, la forma más sencilla de comprender de qué es capaz esta operación es repasar algunos ejemplos de cómo se puede utilizar para manipular mapas de bits.  El VDP admite dos formatos diferentes de mapas de bits en color: ya sea RGBA8888, que utiliza 4 bytes por píxel (es decir, valores de 32 bits), o RGBA2222, que utiliza un solo byte por píxel.

El ejemplo más sencillo es rotar un mapa de bits RGBA2222 180 grados, lo cual se puede hacer simplemente invirtiendo el orden de los bytes en el buffer:
```
VDU 23, 0, &A0, bufferId; 24, 0
```

Girar un mapa de bits RGBA8888 180 grados es, en principio, un poco más complejo, ya que cada píxel está compuesto por 4 bytes.  Sin embargo, con este comando sigue siendo una operación sencilla, ya que basta con invertir el orden de los valores de 32bits que componen el mapa de bits utilizando un valor de opción de `2`:
```
VDU 23, 0, &A0, bufferId; 24, 2
```

Invertir un mapa de bits respecto al eje x consiste simplemente en invertir el orden de las filas de píxeles.  Esto se puede hacer estableciendo un tamaño de valor personalizado que se corresponda con el ancho de nuestro mapa de bits.  Como se puede observar en la tabla anterior, al establecer los dos bits inferiores del byte `options`, que tendrá un valor de `3`, indicará que estamos utilizando un tamaño de valor personalizado, por lo que tendremos que añadir a continuación un argumento `valueSize;` como valor de 16.  Por lo tanto, el siguiente comando reflejará un mapa de bits RGBA2222 alrededor del eje x:
```
VDU 23, 0, &A0, bufferId; 24, 3, width;
```

Dado que un mapa de bits RGBA8888 utiliza 4 bytes por píxel, tendríamos que multiplicar nuestro ancho por 4:
```
VDU 23, 0, &A0, bufferId; 24, 3, width * 4;
```

Para reflejar un mapa de bits respecto al eje y, debemos invertir el orden de los píxeles dentro de cada fila.  Esto se consigue estableciendo el bit «invertir dentro de los bloques» en el byte de opciones.  Así pues, si enviamos un valor de opciones de `4`, tendremos que enviar un argumento `chunkSize;` para indicar el ancho de cada fila.  Por lo tanto, el siguiente comando reflejará un mapa de bits RGBA2222 respecto al eje y:
```
VDU 23, 0, &A0, bufferId; 24, 4, width;
```

Para un mapa de bits RGBA8888, debemos configurar nuestras opciones para indicar valores de 32 bits, así como un tamaño de bloque personalizado:
```
VDU 23, 0, &A0, bufferId; 24, 6, width * 4;
```

Nota: en estos dos últimos ejemplos, nuestras opciones indican que solo estamos enviando un argumento `chunkSize;`, por lo que no incluyen un argumento `valueSize;`.  Es posible combinar ambos utilizando un valor de opciones de `7`, cuyos usos se dejan como ejercicio para el lector.

## Comando 25: Copiar bloques desde varios buffers por referencia

`VDU 23, 0, &A0, targetBufferId; 25, sourceBufferId1; sourceBufferId2; ...; 65535;`

Este comando es, en esencia, una versión del [comando 13](#command-13) que copia bloques por referencia en lugar de por valor.  Los parámetros de este comando son los mismos que los del comando 13, y se aplican las mismas reglas.

Si el buffer de destino está incluido en la lista de buffers de origen, se omitirá para evitar un bucle de referencias.

Copiar por referencia significa que los bloques del buffer de destino apuntarán a la misma memoria que los bloques de los buffers de origen.  Por lo tanto, las operaciones para modificar bloques de datos en los buffers de origen también modificarán esos bloques en el buffer de destino . Borrar los buffers de origen no borrará el buffer de destino : seguirá apuntando a los bloques de datos originales.  Los bloques de datos solo se liberan de la memoria cuando ya no queda ningún buffer que haga referencia a ellos.

Los buffers que se consolidan se convierten en nuevos bloques, por lo que perderán sus enlaces con los bloques originales; así, tras una operación de «consolidación», las modificaciones en los bloques originales ya no se reflejarán en el buffer consolid.

Este comando resulta útil para construir un único buffer a partir de múltiples fuentes sin la sobrecarga que supone la copia, que puede resultar costosa.  Por ejemplo, puede resultar útil para construir un mapa de bits a partir de múltiples partes constitutivas antes de consolidarlo en un único bloque.  En un ejemplo de este tipo, si se utilizara el comando 13, primero se haría una copia del contenido de los buffers de origen y, a continuación, se consolidarían en un único bloque.  Al utilizar este comando no se realiza esa primera copia, por lo que resultaría más rápido.

Este comando también resulta útil para crear varios buffers que apunten todos a los mismos datos.

## Comando 26: Copiar bloques de varios buffers y consolidarlos

`VDU 23, 0, &A0, targetBufferId; 26, sourceBufferId1; sourceBufferId2; ...; 65535;`

Este comando es similar a realizar una operación de «copia» seguida de una operación de «consolidación», por lo que tiene un comportamiento similar al del [comando 13](#command-13) y/o al del comando 25.  Los parámetros de este comando son los mismos que los del comando 25.  Al igual que con el comando 25, no se puede incluir el buffer de destino en la lista de buffers de origen.  Si se hace, se omitirá.

Este comando sustituirá el buffer de destino por un nuevo buffer que contiene un único bloque, resultado de la consolidación de los bloques de los buffers de origen.  Si el buffer de destino ya contiene un único bloque del mismo tamaño que los , reutilizará la memoria, por lo que será más rápido que realizar por separado una operación de «copia por referencia» y otra de «consolidación».

Resulta útil para construir un único buffer a partir de múltiples fuentes, como por ejemplo para construir un mapa de bits a partir de múltiples partes constitutivas.

## Comandos 32 y 33: Crear o manipular una matriz de transformación afín en 2D o 3D

`VDU 23, 0, &A0, bufferId; 32, operation, [<format>, <arguments...>]`<br>
`VDU 23, 0, &A0, bufferId; 33, operation, [<format>, <arguments...>]`

En el momento de redactar este documento, este comando es experimental y está sujeto a cambios.  Está incluido en la versión 2.9.0 de VDP, pero para utilizar este comando es necesario habilitar la función activando el indicador de prueba de transformaciones afines.  Esto se hace mediante el comando `VDU 23, 0, &F8, 1; 1;`.  Las operaciones y los argumentos exactos que admite este comando pueden cambiar en el futuro.  El comando 33 se añadió en la versión 2.10.0 de VDP.

El objetivo de estos comandos es crear o manipular una matriz de transformación afín almacenada en un buffer.  Las transformaciones afines se utilizan para manipular puntos en 2D o 3D, y pueden emplearse para realizar operaciones como traslación, rotación, escalado y cizallamiento.  El comando 32 crea o manipula una matriz de transformación afín en 2D, y el comando 33 crea o manipula una matriz de transformación afín en 3D.  Las transformaciones afines se utilizan para manipular puntos en 2D o 3D, y pueden emplearse para realizar operaciones como traslación, rotación, escalado y sesgado.

Para utilizar esta API no es necesario comprender los fundamentos matemáticos de las transformaciones afines.  La API está diseñada para ser fácil de usar y para permitir construir transformaciones complejas a partir de operaciones sencillas.

Técnicamente, una matriz de transformación afín en 2D es una matriz de 3x3 que puede utilizarse para realizar transformaciones en puntos bidimensionales y puede aplicarse a operaciones de dibujo.  Una transformación afín en 3D utiliza una matriz de 4x4 para tener en cuenta la dimensión adicional.  La matriz se almacena en orden de filas y se guarda como valores de coma flotante IEEE-754 de 32 bits y precisión simple.  La matriz se almacena en un único bloque del buffer.  El sistema de dibujo puede almacenar un segundo bloque en el buffer para almacenar en caché la inversa de la matriz, pero no debes dar por sentado que esté ahí.

Una dificultad de esta API es que, por naturaleza, ni el sistema de comandos VDU ni la CPU eZ80 admiten directamente la aritmética de coma flotante.  Por lo tanto, la API admite el envío de números en diversos formatos para facilitar esto, y convertirá los valores enviados a valores de coma flotante según sea necesario.  La API admite el envío de valores de punto fijo, enteros de 16 y 32 bits, y valores de coma flotante de 16 y 32.  Los valores solo deben enviarse como bytes en el flujo de comandos de la VDU en orden «little-endian», al igual que debe enviarse cualquier otro byte de valor.

Este comando admite varias operaciones diferentes.  Cuando se realiza una operación, el resultado se almacena de nuevo en el buffer, sustituyendo cualquier dato existente que pudiera haber allí.  La mayoría de las operaciones combinarán su resultado con la matriz existente en el buffer.  Esto significa que se pueden combinar, por ejemplo, la rotación y el escalado en una sola matriz de transformación.  Se admiten las siguientes operaciones:

| Operación | Argumentos | Descripción |
| --------- | -------------- | ----------- |
| 0 | 0 | Establecer una «matriz identidad» (en la práctica, una operación de «reinicio») |
| 1 | 0 | Invertir la matriz (esto solo se realizará correctamente si el buffer ya contiene una matriz de transformación válida) |
| 2 | 1 (3 para 3D) | Gira en sentido antihorario un ángulo en grados |
| 3 | 1 (3 para 3D) | Gira en sentido antihorario un ángulo en radianes |
| 4 | 1 | Multiplica todos los valores de las primeras 8 posiciones de la matriz por un factor |
| 5 | 2 (3 para 3D) | Escalar X e Y (y Z para 3D) por los factores de escala indicados |
| 6 | 2 (3 para 3D) | Trasladar X e Y (y Z para 3D) un número de píxeles |
| 7 | 2 (3 para 3D) | Trasladar X e Y utilizando las unidades del sistema de coordenadas gráficas seleccionado actualmente (transformación Z en píxeles para la versión 3D) |
| 8 | 2 (3 para 3D) | Inclinación de X e Y según los valores indicados |
| 9 | 2 (3 para 3D) | Inclinar X e Y según un ángulo en grados |
| 10 | 2 (3 para 3D) | Inclinar X e Y según un ángulo en radianes |
| 11 | 6 (12 para 3D) | Transformar (combinar con otra matriz de transformación; requiere el envío de 6 valores, o 12 valores para 3D; la última fila de la matriz se establecerá en `0, 0, 1`, o en `0, 0, 0, 1` si se trata de una matriz 3D) |
| 12 | `bitmapId;`, 2 | Traslaza X e Y en una proporción del tamaño (anchura/altura) de un mapa de bits dado.  Esta operación requiere que un identificador de mapa de bits de 16 bits siga inmediatamente al byte de operación, antes del byte de formato y de los valores X, Y.  Nota: la versión 3D de este comando también realizará únicamente una traslación en X e Y y, por lo tanto, solo acepta 2 argumentos |

Al llamar repetidamente a este comando con diferentes operaciones, se irá construyendo una matriz de transformación en el buffer.  Cabe señalar que, si el buffer no se borra antes de empezar a construir una nueva matriz (o se establece en una matriz identidad), es posible que los resultados no sean los esperados.

Cada operación que requiera la introducción de argumentos debe enviar a continuación un byte para indicar el formato de los argumentos que le siguen.  El byte de formato es el siguiente:

| Valor del bit | Descripción |
| --- | ----------- |
| 0-&1F | Desplazamiento (utilizado para valores de punto fijo; se ignora para punto flotante) |
| &20 | Sin usar; debe ser cero (reservado para uso futuro) |
| &40 | Cuando está activado, los datos se proporcionan en formato de punto fijo; en caso contrario, son de punto flotante IEEE-754 |
| &80 | Cuando está activado, los datos se presentan como valores de 16 bits; en caso contrario, son valores de 32 bits |

El formato de punto fijo que admite este comando significa, en esencia, que los valores enviados se interpretarán como un número binario con un «punto binario».  El punto binario comienza a la derecha del bit más a la derecha del valor (el bit menos significativo), lo que significa que, cuando se utiliza un valor de desplazamiento igual a cero, el número que se envía es un entero.  Un desplazamiento de 1 moverá el punto binario una posición hacia la izquierda, dividiendo efectivamente el número entre 2.  Un desplazamiento de 2 dividirá el número enviado entre 4, y así sucesivamente.

El valor de desplazamiento es un valor de 5 bits, y su uso varía en función de si se envía un valor de 16 bits o de 32 bits (es decir, si se ha activado el bit 7).  Cuando se envía un valor de 32 bits (el bit 7 está desactivado), el desplazamiento se interpreta como un entero sin signo de 5 bits, es decir, tiene un rango de 0 a 31.  Para los valores de 16, el desplazamiento de 5 bits es un entero con signo, lo que da un rango de -16 a +15.  Esto permite aplicar un desplazamiento negativo a los valores de 16 bits, lo que significa que el número enviado se multiplicará por 2 cuando se especifique un desplazamiento de -1, por 4 para un desplazamiento de -2, y así sucesivamente.

Como se puede observar, la API también admite el envío de valores de coma flotante IEEE-754.  Estos pueden enviarse bien como valores de precisión simple (utilizando 32 bits), bien como valores de media precisión (en 16 bits).  Los bits de «desplazamiento» del byte de formato se ignorarán al enviar valores de coma flotante.  Por lo tanto, un valor de formato de `0` indica que los valores se enviarán como valores de coma flotante IEEE-754 de 32 bits de precisión simple, y un valor de formato de `&80` indica que los valores se enviarán como valores IEEE-754 de media precisión de 16 bits.

En todos los casos, los datos deben enviarse en orden de bytes «little-endian».

### Operaciones avanzadas

Al igual que con el comando «Adjust», es posible realizar algunas operaciones avanzadas con este comando configurando algunos de los bits superiores del byte de operación. Se definen los siguientes bits:

| Valor del bit | Descripción |
| --- | ----------- |
| &10 | Utilizar desplazamientos avanzados (cuando se utilizan valores obtenidos de un buffer) |
| &20 | Obtener valores de un buffer (y desplazamiento), en lugar de del flujo de comandos |
| &40 | Los argumentos separados tendrán bytes de formato individuales |

El más importante de ellos es el bit de «obtención de valores de un buffer».  Cuando este bit está activado, se sigue leyendo un byte de formato del flujo de comandos de la VDU, pero a continuación los dos bytes siguientes del flujo se interpretan como un identificador de buffer, al que debe seguir un desplazamiento (2 bytes más, a menos que el esté activado el bit «utilizar desplazamientos avanzados»).  A continuación, el valor que se utilizará en la operación se recuperará del buffer en el desplazamiento indicado, e interpretado según el formato descrito en el byte de formato.  Esto permite construir matrices de transformación a lo largo del tiempo en varios buffers y, posteriormente, combinarlas en un único buffer.  Esto puede resultar útil para construir transformaciones complejas de forma modular.

Cuando se activa esta bandera, todos los argumentos se obtienen del buffer indicado, en el desplazamiento especificado. Si la operación requiere varios bytes, estos se leerán consecutivamente del buffer. El byte de formato sigue utilizándose para interpretar los valores obtenidos del buffer.

Cuando se activa el indicador «Los argumentos separados tienen bits de formato individuales», cada argumento irá precedido de su propio byte de formato, en lugar de que se utilice un único byte para determinar el formato de todos los argumentos. Esto puede resultar útil al enviar varios argumentos de diferentes tipos. Se puede combinar con las demás banderas (flags).


## Comando 34: Crear o combinar una matriz de dimensiones arbitrarias

`VDU 23, 0, &A0, bufferId; 34, operation, rows, columns, [<arguments>]`

En el momento de redactar este documento, este comando es experimental y está sujeto a cambios.  Aparece en la versión VDP 2.10.0, pero para utilizarlo es necesario habilitar la función activando el indicador de prueba de transformaciones afines.  Esto se hace mediante el comando `VDU 23, 0, &F8, 1; 1;`.  Las operaciones y los argumentos exactos que admite este comando pueden cambiar en el futuro.

Este comando amplía los comandos 32 y 33 para permitir la creación de una matriz de dimensiones arbitrarias.  La matriz se almacena en un buffer, y se guarda en orden por filas.  La matriz se almacena como valores de coma flotante IEEE-754 de 32 bits y precisión simple.  La matriz se almacena en un único bloque del buffer.

Este comando funciona de manera similar a los comandos 32 y 33 y, cuando procede, admite los mismos formatos de datos de coma flotante.  Las operaciones que admite este comando son las siguientes:

| Operación | Argumentos | Descripción |
| --------- | -------------- | ----------- |
| 0 | `format, <arguments...>` | Establece la matriz con los valores proporcionados |
| 1 | `sourceBufferId; row, column, format, <arguments...>` | Copia la matriz de origen y establece un valor individual |
| 2 | `format, <value>` | Crea una matriz con todas las entradas rellenadas con el valor dado |
| 3 | `format, <value>` | Crea una matriz llena de ceros y establece la diagonal con el valor dado |
| 4 | `sourceBufferId1; sourceBufferId2;` | Suma dos matrices |
| 5 | `sourceBufferId1; sourceBufferId2;` | Restar matrices (destino = fuente1 - fuente2) |
| 6 | `sourceBufferId1; sourceBufferId2;` | Multiplicar dos matrices |
| 7 | `sourceBufferId; format, <value>` | Multiplicar una matriz por un valor escalar |
| 8 | `sourceBufferId; row, column` | Extraer una submatriz de una matriz de origen en la fila y columna indicadas. La matriz de destino se rellenará desde la esquina superior izquierda, truncando o rellenando con ceros según sea necesario |
| 9 | `sourceBufferId; row` | Crear una nueva copia de la matriz de origen, insertando una fila en el desplazamiento indicado |
| 10 | `sourceBufferId; column` | Crear una nueva copia de la matriz de origen, insertando una columna en el desplazamiento indicado |
| 11 | `sourceBufferId; row` | Crea una nueva copia de la matriz de origen, eliminando una fila en el desplazamiento indicado |
| 12 | `sourceBufferId; column` | Crear una nueva copia de la matriz de origen, eliminando una columna en el desplazamiento indicado |

La matriz de destino siempre se creará con el número de filas y columnas indicado en el comando. Si la matriz de origen no tiene el mismo tamaño que la matriz de destino, la matriz de origen se truncará o se rellenará con ceros según sea necesario.

Al multiplicar dos matrices diferentes, normalmente se requiere que la segunda matriz tenga el mismo número de filas que de columnas tiene la primera matriz.  Sin embargo, este comando permite multiplicar matrices de diferentes dimensiones.  Para ello, convierte las matrices en cuadradas y las rellena con ceros cuando es necesario, siendo el tamaño del cuadrado el máximo de las dimensiones de las matrices de origen y destino.


### Operaciones avanzadas

Al igual que con los comandos 32 y 33, es posible realizar algunas operaciones avanzadas con este comando configurando algunos de los bits superiores del byte de operación.  Se definen los siguientes bits:

| Valor del bit | Descripción |
| --- | ----------- |
| &10 | Utilizar desplazamientos avanzados (cuando se utilizan valores recuperados del buffer) |
| &20 | Recuperar valores de un buffer (y desplazamiento), en lugar de la secuencia de comandos |


## Comando 40: Crear un mapa de bits transformado

`VDU 23, 0, &A0, bufferId; 40, options, transformBufferId; sourceBitmapId; [width; height;]`

En el momento de redactar este documento, este comando es experimental y está sujeto a cambios.  Se incluye en la versión 2.10.0 de VDP, pero para utilizarlo es necesario habilitar la función estableciendo el indicador de prueba de transformaciones afines.  Esto se hace mediante el comando `VDU 23, 0, &F8, 1; 1;`.  Las opciones y argumentos exactos que admite este comando pueden cambiar en el futuro.

Este comando aplica una transformación afín a un mapa de bits, creando un nuevo mapa de bits en formato RGBA2222.  Sustituirá el buffer de destino por el nuevo mapa de bits y creará un mapa de bits correspondiente.

El parámetro `options` es un valor de 8 bits en el que se pueden activar determinados bits para modificar el comportamiento de la operación.  Se definen los siguientes bits, que pueden combinarse entre sí:

| Valor del bit | Argumentos | Descripción |
| --- | --- | ----------- |
| 1 |  | Se debe redimensionar el mapa de bits de destino.  Si _no_ se activa, el destino tendrá las mismas dimensiones que el mapa de bits original. |
| 2 | `width; height;`| El mapa de bits de destino se redimensionará a las dimensiones indicadas explícitamente
| 4 |  | Trasladar automáticamente la posición del mapa de bits de destino.  Cuando se activa, las coordenadas x e y mínimas calculadas tras la transformación se situarán en la esquina superior izquierda del destino |

Normalmente, el mapa de bits de destino tendrá el mismo tamaño que el mapa de bits de origen, pero es posible cambiar el tamaño del mapa de bits de destino a uno diferente.  Cuando no se especifica un tamaño explícito, pero se ha activado el bit «resize», el tamaño del mapa de bits de destino dependerá de la transformación que se aplique.  Esto podría significar, por ejemplo, que aplicar una serie progresiva de rotaciones a un mapa de bits pueda dar lugar a varios tamaños diferentes del mapa de bits de destino.


## Comando 41: Aplicar una matriz de transformación a los datos de un buffer

`VDU 23, 0, &A0, bufferId; 41, options, format, transformBufferId; sourceBufferId; [<arguments>]`

En el momento de redactar este documento, este comando es experimental y está sujeto a cambios.  Está incluido en la versión 2.10.0 del VDP, pero para utilizar este comando es necesario habilitar la función estableciendo el indicador de prueba de transformaciones afines.  Esto se hace mediante el comando `VDU 23, 0, &F8, 1; 1;`.  Las opciones y argumentos exactos que admite este comando pueden cambiar en el futuro.

Este comando copiará el buffer de origen y transformará los conjuntos de valores que contiene utilizando el formato y la matriz de transformación especificados.  Los valores transformados se almacenarán en el buffer de destino, sustituyendo cualquier dato existente que pudiera haber allí.  El byte de opciones y los argumentos opcionales (dependiendo de qué bits del byte de opciones estén activados) controlan cómo se aplica la transformación.

El parámetro `options` es un valor de 8 bits en el que se pueden activar determinados bits para modificar el comportamiento de este comando, incluyendo qué argumentos deben enviarse.  Se definen los siguientes bits, que pueden combinarse entre sí:

| Valor del bit | Argumentos | Descripción |
| --- | --- | ----------- |
| &01 | `size` | Tamaño explícito del conjunto de datos (de lo contrario, el tamaño de los datos será uno menos que el número de filas de la matriz de transformación) |
| &02 | `offset;` | Tiene un desplazamiento dentro del buffer que indica dónde se encuentra el primer conjunto de datos (nota: puede tratarse de un «desplazamiento avanzado» si se ha activado esa opción) |
| &04 | `stride;` | Tiene un paso explícito (en bytes) entre conjuntos de valores |
| &08 | `limit;` | Tiene un límite explícito en el número de elementos de datos que se van a transformar |
| &10 |  | Se deben utilizar «desplazamientos avanzados» |
| &20 |  | Los valores de los argumentos opcionales deben obtenerse de los búferes (y, por lo tanto, deben ser un «bufferId» y un «offset» en el flujo de comandos) |
| &40 |  | Las transformaciones de datos deben aplicarse bloque a bloque sobre los datos del búfer de origen |

El argumento `format` indica el formato de los datos del buffer de origen, utilizando el mismo formato que para los comandos de transformación afín.  Esto significa que los valores que se van a transformar se interpretarán como valores de punto fijo o de punto flotante, de 16 o 32 bits.  Si se utiliza el formato de punto fijocon un valor de desplazamiento igual a cero interpretará los valores como enteros (por ejemplo, un formato de `&C0` significa que los datos de origen están en enteros de 16 bits).  Los datos del buffer de destino se almacenarán en el mismo formato que el buffer de origen.

Este comando funciona con conjuntos de datos.  Normalmente, si utilizas este comando para transformar puntos 2D, el tamaño del conjunto de datos será dos, para indicar que estás transformando dos valores: las coordenadas X e Y.  Estos conjuntos de valores de datos deben aparecer de forma contigua en el buffer de origen.  El `stride` determina a qué distancia (en bytes) se encuentra el inicio de cada conjunto de datos en el buffer de origen. El parámetro `limit` puede utilizarse para limitar el número de conjuntos de datos que se transforman.

A modo de ejemplo, este comando puede utilizarse para transformar conjuntos de coordenadas en un buffer que contenga una serie de comandos PLOT.  Un comando PLOT completo para la pantalla de visualización (VDU) es una secuencia de 6 bytes, en la que el primer byte es `25` para PLOT, el segundo byte es el código de operación de PLOT y, a continuación, hay dos valores enteros de 16para las coordenadas X e Y.  Por lo tanto, el `offset` se establecería en `2`, y el `stride` se establecería en `6`.  Nuestro `format` debe indicar que estamos utilizando valores de punto fijo de 16 bits sin desplazamiento, por lo que equivale a `&C0`.  Como queremos establecer un desplazamiento (inicial) y un paso explícitos, necesitamos un valor `options` de `6` (que es 2 + 4).  Un comando para utilizar una matriz de transformación 2D almacenada en el buffer `10` en una secuencia de comandos con los datos almacenados en el buffer 20, escribiendo los datos transformados en el buffer 30, tendría este aspecto:

```
VDU 23, 0, &A0, 30; 41, 6, &C0, 10; 20; 2; 6;
```

Este ejemplo parte de dos supuestos importantes.  El primero, como se ha mencionado anteriormente, es que el buffer de origen solo contiene una serie de comandos PLOT.  El segundo supuesto es que estamos utilizando una matriz de transformación afín 2D creada por el comando 32, que habrá generado una matriz de 3x3; por lo tanto, no se necesita un argumento explícito `size`, ya que se derivará automáticamente como un tamaño de conjunto de datos de 2, es decir, las coordenadas X e Y.

Una vez ejecutado este comando de ejemplo, el buffer 30 contendría la misma secuencia de comandos PLOT que el buffer 20, pero con las coordenadas X e Y transformadas por la matriz almacenada en el buffer 10. A continuación, se podría llamar al buffer 30 y se dibujaría en pantalla una versión transformada de los comandos PLOT.

Cabe señalar que, dado que solo se transforman las coordenadas, la naturaleza de los propios comandos PLOT no se verá alterada.  Si la matriz de transformación se creara únicamente con operaciones de «traslación» o «escalado», el efecto funcionaría según lo esperado para todos los comandos PLOT (excepto para los trazados de mapas de bits, que no se dibujarían a escala, ya que solo habrían cambiado las coordenadas de destino); sin embargo, si la transformación incluyera «rotación», «cizallamiento» o «skew», los resultados pueden variar. Los comandos PLOT que solo dibujan líneas o rellenan triángulos dibujarán versiones debidamente transformadas de esas figuras. El efecto en otros comandos PLOT, como los que rellenan un rectángulo o trazan un círculo, arco o sector, variará, ya que solo se transforman las coordenadas.  Es posible que un rectángulo se dibuje con un tamaño diferente, pero sus lados seguirán alineados con los ejes X e Y, y un círculo seguirá siendo redondo.


## Comando 48: Leer una variable VDP en un buffer {#command-48}

`VDU 23, 0, &A0, bufferId; 48, options, offset; variableId; [default[;]]`

Este comando copiará el valor actual leído de una [variable VDP](VDP-Variables.md) con el `variableId;` indicado en un buffer en la posición especificada.  La compatibilidad con este comando se añadió en VDP 2.12.0 y se amplió en VDP 2.15.0.

El argumento `options` es un valor de 8 bits en el que se pueden activar determinados bits para modificar el comportamiento de este comando. Se definen los siguientes bits:

| Valor del bit | Descripción |
| --- | ----------- |
| &01 | Leer el valor en formato big-endian (añadido en VDP 2.15.0) |
| &10 | Utilizar desplazamientos avanzados |
| &40 | Utilizar el valor por defecto proporcionado si no se ha establecido ninguna variable con el ID dado |
| &80 | Utilizar valores de 16 bits |

El tamaño del valor para este comando será, por defecto, un solo byte. Sin embargo, las variables VDP se almacenan como valores de 16 bits, por lo que el bit `&80` del byte `options` puede establecerse para indicar que el valor debe leer como un valor de 16 bits.  Dichos valores se almacenan en orden «little-endian».

Si deseas leer únicamente el byte superior de un valor de 16, puede activar el bit `&01` en el byte `options`.  Esto invertirá el orden de los bytes en el valor leído; por lo tanto, si está leyendo un valor de 8 bits, se devolverá el byte superior delvalor de 16 bits.  Esto puede resultar útil para leer una variable VDP que almacena dos valores de 8 bits en una única variable de 16 bits, como la variable de eventos del teclado [keycode variable](./VDP-Variables.md#key-event).

Si la variable no existe, el buffer no se modificará a menos que se haya establecido el bit `&40` en el byte de opciones, y se haya proporcionado un valor por defecto.  El tamaño del valor por defecto enviado debe coincidir con el tamaño del valor que se lee de la variable (tal y como lo determina el bit `&80`).

Si el `bufferId` no existe, o si el desplazamiento está fuera de límites, el comando fallará.


## Comando 64: Comprimir un buffer

`VDU 23, 0, &A0, targetBufferId; 64, sourceBufferId;`

Este comando comprimirá el contenido de un buffer, sustituyendo el buffer de destino por los datos comprimidos.  A menos que el buffer de destino sea el mismo que el de origen, el buffer de origen permanecerá sin cambios.

## Comando 65: Descomprimir un buffer

`VDU 23, 0, &A0, targetBufferId; 65, sourceBufferId;`

Este comando descomprimirá el contenido de un buffer, sustituyendo el buffer de destino por los datos descomprimidos. A menos que el buffer de destino sea el mismo que el de origen, el buffer de origen permanecerá sin cambios.

El buffer de origen debe contener un conjunto completo de datos comprimidos, pero no es necesario que se encuentre en un único bloque.  Los datos descomprimidos se almacenarán en un único bloque en el buffer de destino.

Mediante este comando, los datos pueden enviarse desde MOS en formato comprimido y, a continuación, descomprimirse en el VDP.  Esto puede resultar útil para enviar grandes cantidades de datos al VDP, ya que permite reducir la cantidad de datos que es necesario enviar.

El algoritmo de compresión compatible con este comando y con el comando «compress» correspondiente es la compresión «estilo TurboVega».  El código fuente de las rutinas de compresión y descompresión, así como las herramientas para utilizarlas en otros sistemas, se pueden encontrar en el [repositorio de compresión agon_compression de TurboVega](https://github.com/TurboVega/agon_compression).


## Comando 72: Expandir un mapa de bits

`VDU 23, 0, &A0, bufferId; 72, options, sourceBufferId; [width;] <mappingDataBufferId; | mapping-data...>`

Este comando expandirá un mapa de bits almacenado en el buffer de origen indicado por `sourceBufferId`, que utiliza un número arbitrario de bits por píxel, a un nuevo buffer (indicado por `bufferId`) que utiliza 8 bits por píxel.

El objetivo principal de este comando es permitir que el VDP admita otros formatos de mapa de bits distintos de los formatos compatibles de forma nativa.  El mapa de bits debe asignarse a valores de color RGBA2222 válidos, lo que permite que el buffer de destino se configure como un mapa de bits en formato RGBA2222.  Cabe señalar que el buffer de destino no se marca automáticamente como mapa de bits.

También cabe señalar que este comando podría utilizarse para fines distintos a la ampliación de mapas de bits, aunque el lenguaje utilizado para describir la función de este comando se basa en los mapas de bits.  Esto queda a criterio del usuario.

El parámetro `options` es un valor de 8 bits en el que se pueden activar determinados bits para modificar el comportamiento de la operación.  Se definen los siguientes bits:

| Bits | Descripción |
| ---- | ----------- |
| 0-2  | Número de bits por píxel en el mapa de bits de origen |
| 3    | Cuando está activado, el mapa de bits de origen se alinea al siguiente byte a un ancho determinado (en píxeles) |
| 4    | Cuando está activado, los datos de mapeo se encuentran en un buffer |
| 5-7  | Reservado para uso futuro (establecido en cero) |

El número de bits por píxel en el mapa de bits de origen se especifica mediante los 3 bits inferiores del parámetro `options`.  Puede ser cualquier valor entre 1 y 8, donde un 0 se interpreta como 8.

Se supone que los píxeles se almacenan en el buffer de origen de forma continua, un byte cada vez, comenzando por los bits más altos del primer byte.

Si se ha activado el bit 3 del byte de opciones, entonces, tras el parámetro `sourceBufferId`, debe aparecer un parámetro de 16 bits denominado `width`.  Este valor se utiliza como recuento de píxeles, tras lo cual el sistema se alineará con el siguiente byte.  Esto resulta útil cuando se trabaja con mapas de bits cuyo ancho no se alinea con un límite de byte.

Los distintos valores a los que se asignarán los píxeles deben aparecer inmediatamente a continuación en el flujo de comandos, y el número de bits por píxel indicado determina cuántos bytes de valores de asignación se envían (por lo que 1 bit por píxel tendrá 2 valores, 2 bits por píxel tendrán 4 valores, y así sucesivamente).  Si se ha activado el bit 4 del byte de opciones, tras el parámetro `width` debe aparecer un parámetro de 16 bits denominado `mappingDataBufferId` de 16 bits.  Este buffer debe contener los datos de mapeo que se utilizarán en lugar de los valores enviados como parte del flujo de comandos.

Cuando se utiliza un buffer para los datos de mapeo, dicho buffer debe existir, y debe contener un único bloque con, como mínimo, el número de valores necesarios para el número dado de bits por píxel.


## Comando 80: Establecer un buffer para su uso como llamada de retorno {#command-80}

`VDU 23, 0, &A0, bufferId; 80, eventType;`

Establece un buffer que se utilizará como llamada de retorno cuando se active un determinado evento en el VDP.

La compatibilidad con las llamadas de retorno se añadió en la versión 2.12.0 del VDP y se amplió en la versión 2.15.0.

El argumento `eventType;` es un valor de 16 bits que especifica para qué tipo de evento se va a utilizar un buffer de devolución de llamada. Se admiten los siguientes tipos:

| Tipo | Evento | Causado por |
| ---- | ----------- | ----------------- |
| 0 | VSYNC | Se ha mostrado un nuevo fotograma de vídeo |
| 1 | Cambio de modo | Se ha cambiado el modo de pantalla |
| 2 | Actualización del teclado * | Se ha pulsado o soltado una tecla |
| 3 | Actualización del ratón * | Se ha detectado un cambio en el ratón (movimiento o pulsación de botón) |
| 4 | Cambio de paleta * | Se ha modificado una entrada de la paleta utilizando [`VDU 19`](./VDU-Commands.md#vdu-19) |
| 5 | Píxel leído * | Se ha leído un píxel de la pantalla mediante [`VDU 23, 0, &84, x; y;`](./System-Commands.md#vdu-23-0-84) |
| &100-&17F | Protocolo VDP: a punto de enviar un paquete * | Indica que se va a enviar un paquete del protocolo VDP a MOS |
| &180-&1FF | Protocolo VDP: paquete enviado * | Se acaba de enviar un paquete del protocolo VDP a MOS |

\* En la versión 2.15.0 de VDP se añadió compatibilidad con eventos de teclado, ratón, cambio de paleta y del protocolo VDP.

Cuando se produce un evento que tiene uno o más buffers configurados como devoluciones de llamada, dichos buffers se ejecutarán en el orden en que se añadieron como devoluciones de llamada para ese tipo de evento. Añadir el mismo buffer como devolución de llamada para el mismo tipo de evento varias veces no tendrá ningún efecto; solo se invocará una vez cuando se produzca el evento.

Un buffer permanecerá como llamada de retorno hasta que se elimine o se borre el buffer.  Si deseas que una llamada de retorno sea de «una sola vez» , debes eliminar el buffer de la llamada de retorno una vez que se haya activado.

En versiones posteriores del VDP se añadirán tipos de eventos de llamada de retorno adicionales.  Es probable que estos incluyan llamadas de retorno para eventos del sistema de audio.

Las llamadas de retorno registradas para eventos VSYNC se borrarán tras cualquier cambio de modo.  Para garantizar que tus llamadas de retorno VSYNC permanezcan activas tras un cambio de modo, tendrás que volver a registrarlas una vez que se haya producido dicho cambio.  Puedes hacerlo mediante un buffer registrado para responder a eventos de cambio de modo.

Las funciones de devolución de llamada del teclado, el ratón y la lectura de píxeles se activan cuando el VDP procesa dichos eventos, antes de que intente enviar datos a MOS.  Esto permite que la llamada de retorno pueda modificar los datos antes de que se envíen.

### Funciones de llamada de eventos de cambio de paleta

Si utilizas una función de llamada de eventos de cambio de paleta para derivar otras entradas de paleta, debes tener en cuenta que llamar a [`VDU 19`](./VDU-Commands.md#vdu-19) desde dentro de tu rutina de función de llamada también activará dicha función, lo que creará un bucle infinito.  Hay varias formas de evitarlo.  La más sencilla es configurar tu paleta derivada utilizando las correspondientes [variables de entrada de paleta](./VDP-Variables.md#palette-entries).  Esto no activará la llamada de retorno ni actualizará la [«último color» VDP](./VDP-Variables.md#last-colour).  Existen otros métodos que permiten utilizar `VDU 19` sin provocar un bucle infinito; esto se deja como ejercicio para el lector.

### Callbacks de eventos del protocolo VDP

Los eventos en el rango &100-&1FF están relacionados con el [protocolo VDP](./System-Commands.md#vdp-serial-protocol).  La mitad inferior de este rango (&100-&17F) se activará antes de que se envíe un paquete del protocolo VDP a MOS, y la mitad superior (&180-&1FF, se activan después de que se haya recibido un paquete del protocolo VDP procedente de MOS.  Los 7 bits inferiores del tipo de evento corresponden al tipo de paquete del protocolo VDP.

Estas funciones de devolución de llamada pueden utilizarse para modificar el estado de las variables VDP antes y después de que se envíe un paquete del protocolo VDP.

Nota: estas funciones de devolución de llamada de eventos del protocolo VDP se activarán independientemente de cómo esté configurado el [flujo de salida actual](#command-4).  Incluso si el flujo de salida se ha desactivado (establecida en `-1`), las funciones de devolución de llamada de eventos del protocolo VDP se activarán igualmente cuando se envíe un paquete del protocolo VDP.  No obstante, cabe señalar que, dado que el comando para [establecer el flujo de salida](#command-4) solo se aplica en el contexto de una llamada al buffer, este comando no puede ser utilizado por las funciones de llamada de retorno para impedir que se envíen paquetes del protocolo VDP, ya que el flujo de salida se restablecerá cuando finalice la llamada de retorno del buffer.

No obstante, es posible suprimir el envío de un paquete del protocolo VDP desde una función de llamada de retorno del evento «antes del envío» del protocolo VDP estableciendo la variable VDP &103 en cualquier valor, por ejemplo:

`VDU 23, 0, &F8, &103; 0;`

Si se suprime un paquete de esta forma, no se activará la llamada de retorno correspondiente al evento «paquete enviado».

## Comando 81: Eliminar un buffer de una llamada de retorno

`VDU 23, 0, &A0, bufferId; 81, type;`

Elimina un buffer para que no se utilice como llamada de retorno para un determinado tipo de evento.

La compatibilidad con las llamadas de retorno se añadió en VDP 2.12.0.

Los tipos son los descritos en [comando 80](#command-80), con la salvedad de que al enviar un tipo de `65535` se eliminará el buffer de todos los tipos de devolución de llamada.

Al llamar a este comando con un valor de bufferId igual a `65535`, se borrarán todas las devoluciones de llamada para el tipo indicado.  Por lo tanto, si deseas borrar todas las devoluciones de llamada para todos los tipos, puedes llamar a este comando con un bufferId igual a `65535` y un tipo igual a `65535`.


## Comando 128: Comando de información de depuración

`VDU 23, 0, &A0, bufferId; 128`

Este comando es un comando de depuración que mostrará información sobre un buffer en la consola serie USB.  Esto resulta útil con fines de depuración, y puede utilizarse para comprobar el contenido de un buffer después de que se hayan realizado una serie de operaciones sobre él.

La información mostrada en la consola te indicará cuántos bloques/flujos se almacenan en el `bufferId`.  Si el buffer contiene una matriz de transformación, dicha matriz se mostrará en un formato legible para el usuario.  En el caso de otros buffers, se enviará a la consola la totalidad del primer bloque o flujo en formato hexadecimal.  Ten en cuenta que se enviará el bloque oflujo, así que ten en cuenta que, si el buffer es grande, se enviarán muchos datos a la consola.

Antes de la versión 2.10.0 de VDP, este comando solo funcionaba si se utilizaba un VDP compilado con la bandera `DEBUG` activada. A partir de la versión 2.10.0, este comando funciona sin necesidad de activar las banderas (flags).


## Ejemplos

A continuación se muestran algunos ejemplos de cómo se puede utilizar la API de comandos con buffer del VDP para realizar diversas tareas.

### Carga de una muestra

Los archivos de muestras de sonido pueden ser de gran tamaño, por lo que no resulta práctico enviarlos al VDP en un único paquete.  Incluso con código máquina optimizado, enviar una sola muestra al VDP podría llevar varios segundos.  Esto bloquearía la pantalla e impediría mostrar el progreso al usuario.  Mediante la API de comandos en buffer del VDP, podemos enviar una muestra al VDP en varios paquetes.

El siguiente ejemplo cargará una muestra de sonido desde un archivo llamado `sound.bin` y la enviará al VDP.  Las líneas 10-50 preparan todo lo necesario: abren el archivo y obtienen su longitud.  La línea 70 borra el buffer 42 para que esté listo para almacenar la muestra.  El bucle de las líneas 90 a 170 envía la muestra bloque a bloque, añadiendo los datos de la muestra al buffer 42.  Por último, las líneas 200-220 crean la muestra, configuran el canal 1 para utilizarla y, a continuación, la reproducen.

```
 10 blockSize% = 1000
 20 infile% = OPENIN "sound.bin"
 30 length% = EXT#infile%
 40 PRINT "Sound sample length: "; length%; "bytes"
 50 remaining% = length%
 60 REM Load sample data into buffer 42
 70 VDU 23, 0, &A0, 42; 2       : REM Clear out buffer 42
 80 PRINT "Loading sample";
 90 REPEAT
100   IF remaining% < blockSize% THEN blockSize% = remaining%
110   remaining% = remaining% - blockSize%
120   PRINT ".";       : REM Show progress
130   VDU 23, 0, &A0, 42; 0, blockSize%; : REM Send next blockSize% bytes to buffer 42
140   FOR i% = 1 TO blockSize%
150     VDU BGET#infile%
160   NEXT
170 UNTIL remaining% = 0
180 CLOSE #infile%
190 REM Set buffer 42 to be an 8-bit unsigned sample
200 VDU 23, 0, &85, 1, 5, 2, 42; 1     : REM Channel is ignored in this command
210 VDU 23, 0, &85, 1, 4, 8, 42;       : REM Set sample for channel 1 to buffer 42
220 VDU 23, 0, &85, 1, 0, 100, 750; length% DIV 16;  : REM Play sample on channel 1
```

Ten en cuenta que el código BASIC aquí no es rápido, debido a que tiene que leer el archivo de muestra un byte a la vez.  Esto se debe a que BBC BASIC no ofrece una forma de leer un fragmento de un archivo de una sola vez.  No se trata de una limitación de la API de comandos con buffer del VDP, sino más bien de BBC BASIC.

Esto se puede optimizar escribiendo una pequeña rutina en código máquina para leer un fragmento del archivo de una sola vez y, a continuación, llamándola desde BASIC.  Esto se deja como ejercicio para el lector.

Aunque este ejemplo ilustra la carga de una muestra, se puede adaptar fácilmente para cargar un mapa de bits.

### Repetición de un comando

Este ejemplo mostrará «Hello » 20 veces.

Hay que reconocer que se trata de un ejemplo artificial, ya que existe una forma obvia de lograr lo que hace este código en BASIC puro, pero su objetivo es ilustrar la API.  La técnica utilizada aquí puede adaptarse con bastante facilidad a escenarios más complejos.

Este ejemplo utiliza tres buffers.  El primer buffer se utiliza para imprimir una cadena.  El segundo buffer se utiliza para almacenar un valor que servirá para controlar cuántas veces se llama al buffer de impresión de la cadena.  El tercer buffer se utiliza para llamar al buffer de impresión de la cadena el número de veces necesario, y se va acumulando gradualmente.

```
 10 REM Clear the buffers we're going to use (1-3)
 20 VDU 23, 0, &A0, 1; 2       : REM Clear out buffer 1
 30 VDU 23, 0, &A0, 2; 2       : REM Clear out buffer 2
 40 VDU 23, 0, &A0, 3; 2       : REM Clear out buffer 3
 50 VDU 23, 0, &A0, 1; 0, 6;   : REM Send the next 6 bytes to buffer 1
 60 PRINT "Hello ";            : REM The print will be captured into buffer 1
 70 REM Create a writable buffer with ID 2, 1 byte long for our iteration counter
 80 VDU 23, 0, &A0, 2; 3, 1;
 90 REM set our iteration counter to 20 - adjust (5), set value (2), offset 0, value 20
100 VDU 23, 0, &A0, 2; 5, 2, 0; 20
110 REM gradually build up our command buffer in buffer 3
120 VDU 23, 0, &A0, 3; 0, 6;   : REM 6 bytes for the following "call" command
130 VDU 23, 0, &A0, 1; 1       : REM Call buffer 1 to print "Hello "
140 VDU 23, 0, &A0, 3; 0, 10;  : REM 10 bytes for the following "adjust" command
150 REM Decrement the iteration counter in buffer 2
160 VDU 23, 0, &A0, 2; 5, 3, 0; -1
170 VDU 23, 0, &A0, 3; 0, 11;  : REM 11 bytes for the following "conditional call" command
180 REM If the iteration counter is not zero, then call buffer 3 again
190 VDU 23, 0, &A0, 3; 6, 0, 2; 0;
200 REM That's all the commands for buffer 3
210 REM Now call buffer 3 to execute those commands
220 VDU 23, 0, &A0, 3; 1
```

Cabe señalar que, una vez ejecutado este código, el contador de iteraciones del buffer con ID 2 se habrá reducido a cero.  Si se vuelve a llamar al buffer 3 en ese momento, el contador volverá a 255 en su primera disminución y, a partir de ahí, contará hacia atrás a partir de ahí, por lo que se observará que el bucle se ejecuta 256 veces.  Para evitarlo, el contador de iteraciones del buffer 2 debe restablecerse al valor deseado antes de volver a llamar al buffer 3.

Otra cosa a tener en cuenta es que, si se añadieran comandos adicionales al buffer 3 más allá de la llamada condicional final, es probable que el VDP se bloquee, lo cual obviamente no es lo ideal.  Esto ocurriría porque la profundidad de la pila de llamadas (es decir, el número de «llamadas dentro de una llamada») se habrá vuelto demasiado profunda, y el intérprete de comandos del VDP se habrá quedado sin memoria.  Este código funciona tal cual porque la llamada condicional es el último comando del buffer 3; el VDP utiliza un método denominado «optimización de llamada de cola» para evitar tener que volver al llamante.  La llamada se convierte automáticamente en un «salto».  Se trata de una técnica que se utiliza en muchos lenguajes de programación y que conviene conocer.

Una forma más segura de escribir este código sería utilizar un salto condicional (comando 8) en lugar de una llamada condicional.  Esto evitaría el problema de la profundidad de la pila de llamadas y permitiría colocar comandos adicionales en el buffer 3 después de ese salto.

Como ejemplo muy sencillo, imagina sustituir el buffer 1 por un buffer que dibuje algo en la pantalla. Esas llamadas de dibujo podrían utilizar posicionamiento relativo, lo que permitiría dibujar patrones repetidos. De hecho, podría hacer cualquier cosa. El objetivo aquí es simplemente ilustrar la técnica.


### Un ejemplo sencillo de «restablecer todos los canales de audio»

A veces solo querrás poder llamar muy rápidamente a una rutina para realizar una acción masiva.  Un posible ejemplo de esto es restablecer todos los canales de audio a su estado predeterminado (forma de onda predeterminada y eliminar cualquier envolvente que se haya aplicado).  La API de audio proporciona una llamada para restablecer canales individuales, pero no existe ninguna llamada para restablecerlos todos.

```
 10 REM Clear the buffer we're going to use
 20 resetAllChannels% = 7
 30 VDU 23, 0, &A0, resetAllChannels%; 2       : REM Clear out buffer
 40 FOR channel = 0 TO 31
 50   VDU 23, 0, &A0, resetAllChannels%; 0, 5; : REM 5 bytes for the following "reset channel" command
 60   VDU 23, 0, &85, channel, 10
 70 NEXT
 80 REM Call the clear command
 90 VDU 23, 0, &A0, resetAllChannels%; 1
```

En este ejemplo adoptamos un enfoque sencillo para crear un comando que restablezca todos los canales de audio.  La naturaleza de la API de audio es tal que se puede solicitar el restablecimiento de cualquier canal, incluso si no se ha habilitado, por lo que basta con recorrer en bucle los 32 canales posibles.  Un enfoque alternativo podría haber sido desactivar todos los canales y, a continuación, activar un número predeterminado de canales.

Una vez enviado un buffer de comandos, este permanecerá en el VDP hasta que se borre dicho buffer.  Esto significa que la llamada a `VDU 23, 0, &A0, clearCommand%; 1` se puede realizar muchas veces.  Esto puede resultar útil si, por ejemplo, se desea restablecer todos los canales de audio al inicio de un bucle de juego, por ejemplo.

Es posible escribir una versión más sofisticada de este ejemplo que utilice un bucle en el VDP, en lugar de basarse en el envío de múltiples comandos de «reinicio de canal» .  Eso requeriría el uso de algunos buffers más.  Sin embargo, la realidad de este enfoque es que resulta significativamente más complejo de llevar a cabo y requiere bastante más código BASIC.  Dado que hay mucha memoria libre disponible en el VDP para almacenar comandos, no es necesario preocuparse en exceso por el número de comandos enviados, por lo que, a menudo, un enfoque más sencillo, como el de este ejemplo, resulta, en definitiva, la mejor opción.


### Otras ideas, técnicas y principios

Los ejemplos anteriores pretenden ilustrar algunos de los principios sobre cómo se puede utilizar la API de comandos en buffer del VDP. No pretenden ser soluciones completas ni ilustraciones de todo lo que es posible.

#### Profundidad de la pila

Cabe señalar que el VDP no dispone de una pila de llamadas muy profunda, por lo que es posible quedarse sin espacio en la pila si se tiene un gran número de llamadas anidadas.  (En el momento de redactar este documento, el límite de profundidad parece estar en torno a las 20 llamadas.  Para quienes no entiendan qué significa «profundidad de la pila», un ejemplo de ello sería llamar al buffer 1, que a su vez llama al buffer 2, que a su vez llama al buffer 3 y así sucesivamente, hasta llamar al buffer 20.)  Si se supera el límite de profundidad, el VDP se bloqueará y será necesario pulsar el botón de reinicio.

Como se ha señalado anteriormente en el ejemplo de «repeat», el VDP utilizará una técnica denominada «optimización de llamadas de cola» para ayudar a evitar o mitigar este problema.  Consiste en que una llamada se convierte automáticamente en un «salto» si es el último comando de un buffer.  Esto evita tener que volver al llamante, lo que elimina la necesidad de iniciar un nuevo intérprete de comandos de la VDU y, por lo tanto, evita el problema de la profundidad de la pila (stack) de llamadas.

A menudo, el problema de la profundidad de la pila (stack) puede evitarse utilizando un comando «salto» en lugar de un comando «llamada»» (ya que esto tampoco requiere iniciar un nuevo intérprete de comandos de la VDU).  Un salto se diferencia de una llamada en que simplemente cambia la secuencia de comandos que se está ejecutando y no lleva un registro de dónde se le ha llamado.

La desventaja de utilizar un salto es que su uso excesivo puede dar lugar a «código espagueti», que puede resultar difícil de seguir.  Por lo tanto, se recomienda utilizar los saltos con moderación y recurrir a las llamadas siempre que sea posible.

#### Uso de muchos bufferes

La API utiliza identificadores de buffer de 16 bits para permitir una gran libertad.  Los identificadores de buffer no tienen por qué utilizarse de forma secuencial, por lo que eres libre de utilizar los que prefieras.  Se sugiere que planifiques diferentes rangos de identificadores de buffer para tus propios usos.  Por ejemplo, podrías decidir utilizar los identificadores de buffer &100-&1FF para la gestión de sprites, &200-&2FF para la gestión de sonido y &400-&4FF para la manipulación de datos. Esto depende _totalmente_ de ti.

Los buffers de comandos pueden ser tan cortos o tan largos como quieras.  A menudo resultará más fácil disponer de muchos buffers cortos para permitir un comportamiento sofisticado.

El VDP también cuenta con mucha más memoria libre disponible para almacenar comandos y datos que el eZ80, por lo que no es realmente necesario preocuparse en exceso por el número de comandos enviados.  (Actualmente hay 4 megabytes de memoria libre disponible en el VDP para almacenar comandos, muestras de sonido y mapas de bits. La memoria conectada al VDP es, en realidad, un chip de 8 megabytes, y es posible que una versión posterior del software del VDP permita utilizar aún más de esa memoria.)

#### Código automodificable

Una técnica bastante habitual en la era de los ordenadores domésticos de 8 bits consistía en utilizar código automodificable.  Se trata de que un programa modifique su propio código para lograr algún efecto.  La API de comandos en buffer del VDP permite utilizar esta técnica mediante el comando «ajustar el contenido del buffer».  Por ejemplo, esto podría utilizarse para ajustar las coordenadas que forman parte de una secuencia de comandos para dibujar un mapa de bits, lo que permite dibujar dicho mapa en diferentes ubicaciones de la pantalla.

#### Tablas de salto

Existen varias formas de implementar tablas de salto utilizando la API de comandos con búfer del VDP.

Un ejemplo sería asignar un rango de identificadores de búfer para utilizarlos como entradas de la tabla de salto, y emplear el comando «ajustar búfer» para cambiar el byte inferior del identificador de búfer en un comando «salto» o «call» (o una versión «condicional») para que apunte al identificador de buffer de la entrada de la tabla de saltos.

Una forma alternativa podría ser utilizar el comando «jump with offset» con un desplazamiento avanzado, especificando un bloque dentro de un buffer al que saltar y ajustando dicho bloque según sea necesario.  Esto permitiría crear una tabla de saltos dentro de un único buffer.

#### Uso del flujo de salida

Algunos comandos de la VDU envían paquetes de respuesta de vuelta al MOS que se ejecuta en el eZ80. Estos paquetes pueden capturarse utilizando el comando «set output stream». Esto puede utilizarse para capturar los paquetes de respuesta de un comando.

Cuando se dispone de un paquete de respuesta capturado, se puede examinar el contenido del buffer para determinar cuál fue la respuesta.  Los valores se pueden extraer del buffer mediante el comando «adjust buffer contents» y utilizarse para modificar otros comandos.

Por ejemplo, puede que desees averiguar dónde se encuentra la posición del cursor de texto en la pantalla y, a continuación, utilizar esa información para determinar si el cursor de texto debe desplazarse antes de imprimir una nueva salida.

Hay que tener cuidado al utilizar «set output stream» para asegurarte de que la secuencia de comandos que estás utilizando nogenere más paquetes de respuesta de los que esperas.  Por lo general, es mejor utilizar este comando dentro de una secuencia de comandos almacenada en el buffer, ya que así se garantiza que el flujo de salida se restablezca a su valor original una vez que la secuencia de comandos almacenada en el buffer haya finalizado.

Si utilizas este comando como parte de una secuencia más larga, se recomienda utilizar el comando «set output stream» para restablecer el flujo de salida a su valor original (utilizando un ID de buffer de 0) una vez que hayas capturado el paquete de respuesta que te interesa.

Ten en cuenta que, en la actualidad, el número de comandos que envían paquetes de respuesta es muy limitado, por lo que esta técnica no resulta tan útil como podría serlo. Es probable que esto cambie en el futuro.

También hay que tener en cuenta que los paquetes de respuesta se escribirán de forma secuencial en el flujo de salida.  No existe ningún mecanismo para controlar en qué punto del flujo de salida se escribe un paquete de respuesta.  Esto significa que, si estás capturando paquetes de respuesta, deberás tener cuidado de asegurarte de que los paquetes de respuesta que te interesan no se entremezclen con otros paquetes de respuesta que no te interesan.  Se recomienda borrar y volver a crear un buffer antes de capturar paquetes de respuesta.

#### ¡Usa tu imaginación!

Como se puede observar, al disponer de secuencias de comandos que pueden ajustar el contenido de los buffers y llamar de forma condicional a otras secuencias de comandos, es posible crear comportamientos bastante sofisticados.  En la práctica, dispones de un ordenador programable dentro del VDP.

Depende de tu imaginación cómo se puede utilizar exactamente la API.

