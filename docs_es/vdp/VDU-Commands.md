# Descripción general de los comandos VDU

El sistema VDP de Agon pretende ser lo más compatible posible con el sistema de comandos VDU del Acorn BBC Micro. También admite algunas extensiones añadidas por sistemas informáticos posteriores de Acorn, así como las distintas versiones de BBC BASIC de R. T. Russell.  Cuando ha sido necesario, se han añadido algunas extensiones para facilitar el uso de las características y la arquitectura propias de Agon.

Esta documentación ofrece una explicación más detallada de cada código de control VDU de primer nivel y proporciona enlaces a documentación adicional sobre comandos individuales más específicos.

Ten en cuenta que no todas las versiones del VDP admiten el conjunto completo de comandos.  La primera versión del VDP que admite la lista completa de comandos de VDU de nivel superior es el Agon Console8 VDP 2.5.0.  La siguiente lista utiliza los siguientes símbolos para indicar qué versiones del VDP admiten cada comando:

 \* Requiere VDP 1.03 o superior<BR>
 \** Requiere VDP 1.04 o superior<BR>
 § Requiere Console8 VDP 2.3.0 o superior<BR>
 §§ Requiere Console8 VDP 2.5.0 o superior<BR>
 §§§ Requiere Console8 VDP 2.7.0 o superior<BR>
 §§§§ Requiere Console8 VDP 2.8.0 o superior<BR>

En general, el VDP trata los bytes o caracteres comprendidos entre 0 y 31 como códigos de control o de comando.  Dependiendo del comando, el VDP interpretará a continuación los bytes siguientes como parámetros del comando, y continuará hasta que se hayan leído suficientes bytes para ejecutar el comando.  Si no hay suficientes bytes para completar el comando, el VDP esperará hasta que haya más bytes disponibles y agotará el tiempo de espera tras 200 ms.  Si se envían demasiados bytes para un comando, el VDP interpretará esos nuevos bytes como otro comando.

Cualquier comando VDU que el VDP no reconozca (como `VDU 2` al ejecutarse en Quark 1.04) será ignorado.  Ten en cuenta que, cuando el VDP se encuentra con un comando que no entiende, procederá a interpretar el siguiente byte que reciba como el siguiente comando.  Esto significa que el código escrito para una versión posterior del VDP puede no funcionar correctamente en versiones anteriores y producir resultados inesperados.  Se debe tener cuidado para garantizar que el código sea compatible con la versión del VDP en la que se ejecuta, y, en general, se recomienda intentar detectar las características antes de utilizarlas.

Todos los demás caracteres, es decir, los comprendidos en los rangos del 32 al 126 y del 128 al 255, se envían a la pantalla como ASCII, sin modificaciones.

## `VDU 0`: Nulo (sin operación) {#vdu-0}

Al encontrar un comando `VDU 0`, el VDP no realizará ninguna acción. Esto puede resultar útil para rellenar una secuencia de comandos de la VDU o para insertar un marcador de posición para un comando que se añadirá más adelante.

## `VDU 1`: Enviar el siguiente carácter a la «impresora» (si la «impresora» está activada) §§

Asegura que el siguiente carácter recibido por el VDP se envíe a la «impresora», y no a la pantalla.  Esto resulta útil para enviar códigos de control a la «impresora», o para enviar a la «impresora» datos que no están destinados a mostrarse en la pantalla.  Permite enviar caracteres que, de otro modo, no se enviarían normalmente a la «impresora».

Si la «impresora» no se ha habilitado, este comando simplemente descartará el siguiente byte enviado al VDP.

## `VDU 2`: Habilitar la «impresora» §§

Habilita la «impresora».

En el contexto de la plataforma Agon, la «impresora» es un terminal serie conectado al puerto USB del VDP. Normalmente, este puerto se utiliza para la alimentación, pero también puede emplearse para enviar y recibir datos desde y hacia el VDP.

Cuando la «impresora» está activada, el VDP enviará los caracteres que reciba tanto a la «impresora» como a la pantalla.  Además, enviará los códigos de control del 8 al 13.  Para enviar otros códigos de control a la «impresora», utiliza el comando `VDU 1`.

El VDP no reenviará otros códigos de control a la «impresora», ni tampoco reenviará los datos que reciba como parte de otros comandos.

## `VDU 3`: Desactivar la «impresora» §§

Desactiva la «impresora».

## `VDU 4`: Escribir texto en el cursor de texto {#vdu-4}

Esto hace que se escriba texto en la posición actual del cursor de texto. Este es el modo predeterminado para la visualización de texto.

El texto se escribe utilizando los colores de primer plano y de fondo actuales del texto.

## `VDU 5`: Escribir texto en el cursor gráfico {#vdu-5}

Esto hace que el texto se escriba en la posición actual del cursor gráfico.

De este modo, los caracteres pueden colocarse en cualquier coordenada gráfica dentro del área de visualización gráfica.  Esto resulta útil para colocar texto sobre gráficos o para situarlo en una ubicación específica de la pantalla.

Los caracteres se trazan utilizando el color de primer plano gráfico actual, según el modo de trazado de primer plano gráfico actual (véase [`VDU 18`](#vdu-18)).

El fondo del carácter es transparente y no sobrescribirá ningún gráfico que ya se encuentre en la ubicación del carácter.  La excepción a esto es [`VDU 127`](#vdu-127), el carácter «borrar», que retrocede y borra según su comportamiento habitual, pero lo borrará utilizando el color de fondo gráfico actual.

## `VDU 6`: Activar pantalla (lo contrario de `VDU 21`) §§

Esto activa la pantalla y vuelve a habilitar el procesamiento de comandos VDU, invirtiendo el efecto de `VDU 21`.

## `VDU 7`: Emitir un pitido corto (BEL)

Reproduce un pitido corto en el canal de audio 0. Si el canal de audio ya está en uso o se ha desactivado, este comando no tendrá ningún efecto.

## `VDU 8`: Mover el cursor un carácter hacia atrás {#vdu-8}

Mueve el cursor actualmente activo un carácter hacia atrás, tal y como se define en la [configuración del comportamiento del cursor](#cursor-behaviour).

Por defecto, cuando el cursor de texto está activo, se desplaza un carácter hacia la izquierda y, si el cursor se encontraba al principio de una línea, se desplaza al final de la línea anterior (tal y como se define en la [ventana de texto](#text-viewport)).  Si el cursor se encuentra en la parte superior de la pantalla, la ventana se desplazará hacia abajo.

Cuando el cursor gráfico está activo, se moverá de manera similar, pero estará limitado por la ventana gráfica actual y esta no se desplazará.

## `VDU 9`: Mover el cursor un carácter hacia delante {#vdu-9}

Mueve el cursor actualmente activo un carácter hacia delante, tal y como se define en la configuración actual de [configuración del comportamiento del cursor](#cursor-behaviour).

Básicamente, se trata de lo contrario de [`VDU 8`](#vdu-8), y se aplica un comportamiento similar.

## `VDU 10`: Mover el cursor una línea hacia abajo {#vdu-10}

Mueve el cursor actualmente activo una línea hacia abajo, tal y como se define en la configuración actual de [comportamiento del cursor](#cursor-behaviour).

Por defecto, cuando el cursor de texto está activo, el cursor se desplazará una línea hacia abajo, y la ventana gráfica se desplazará hacia arriba si el cursor se encuentra en la parte inferior de la pantalla.

Cuando el cursor gráfico está activo, la ventana gráfica no se desplazará.

## `VDU 11`: Mover el cursor una línea hacia arriba

Mueve el cursor activo actualmente una línea de caracteres hacia arriba, tal y como se define en la configuración actual de [comportamiento del cursor](#cursor-behaviour). 

Este comando es, en esencia, lo contrario de [`VDU 10`](#vdu-10) y se aplica un comportamiento similar.

## `VDU 12`: Borrar el área de texto (`CLS`) {#cls}

Borra el [ventana de texto](#text-viewport) actual con el color de fondo del texto actual y desplaza el cursor de texto a la posición ["inicio"](#vdu-30-home-cursor) de la ventana (normalmente la esquina superior izquierda).

Esto es idéntico a la palabra clave `CLS` de BASIC.

## `VDU 13`: Retorno de carro

Mueve el cursor de texto al inicio (o columna 0) de la línea actual, tal y como se define en la configuración actual de [comportamiento del cursor](#cursor-behaviour).

## `VDU 14`: Modo de paginación activado *

Cuando el modo de paginación está activado, el desplazamiento se detendrá tras cada página.  La salida se pausará hasta que se pulse la tecla «Shift» en el teclado.

A partir de la versión 2.14.0 del VDP, se ha mejorado el modo de paginación.  Una página ya no es siempre una pantalla completa de salida, sino que conservará hasta 6 líneas de contexto.  El VDP ahora también se comporta mejor cuando el modo de paginación está activo, y solo pausará la salida continua, no solo cuando se haya impreso un número determinado de líneas.  Mantener pulsada la «Ctrl» mientras se muestra el texto hará que el VDP se detenga brevemente antes de cada nueva línea, lo que permite al usuario echar un vistazo rápido al texto a medida que se muestra (nota: esto funciona tanto si el modo de paginación está activado como si no). Si se mantienen pulsadas las teclas «Ctrl» y «Shift» detendrá la salida hasta que se suelte cualquiera de las dos teclas.  Puedes personalizar la duración del retraso entre líneas cuando se mantiene pulsada la tecla «Ctrl», así como el número de líneas de contexto que se mostrarán, configurando las correspondientes [variables del VDP](VDP-Variables.md).

Se han introducido nuevas mejoras en el funcionamiento del modo por páginas en VDP 2.15.0, corrigiendo algunos errores y garantizando que su comportamiento se ajuste ahora mejor al de los sistemas Acorn.  Al pulsar «Esc», ahora también se reanuda la salida cuando se está en modo por páginas, y la pulsación de la tecla se transmitirá a MOS con normalidad.

Cabe señalar que la arquitectura del Agonhace que la pausa de la salida funcione de forma diferente a como lo hace en los sistemas Acorn.  En el Agon, es el VDP el responsable de pausar y reanudar la salida, lo que se consigue pausando el procesamiento de los comandos de la pantalla.  Dado que el VDP dispone de un buffer de entrada de comandos, seguirá aceptando comandos de MOS hasta que dicho buffer se llene, poniéndolos en cola para su ejecución posterior.  MOS no recibe ninguna indicación explícita de que la salida del VDP se haya pausado; en su lugar, solo pausará la ejecución cuando el buffer de entrada de comandos del VDP esté lleno.  Por lo tanto, habrá una acumulación de comandos pendientes de ser procesados por el VDP cuando se reanude la salida.  Los sistemas Acorndisponen de dicho buffer de comandos, por lo que, cuando se pausa la salida, todo el sistema se detiene inmediatamente.  Un ejemplo sencillo de cómo se aprecia esta diferencia es el comportamiento que tiene al pulsar «Esc» en un programa BASIC cuando el sistema está en pausa por el modo paginado.  En un sistema Acorn, el usuario volverá inmediatamente al indicador de BASIC.  En un sistema Agon, sin embargo, el VDP tendrá que procesar primero cualquier salida en cola antes de que se muestre el indicador de BASIC, lo que puede implicar más pausas si la salida en cola sea suficiente para llenar otra página.  Dada la arquitectura del sistema Agon, esta diferencia es prácticamente inevitable sin realizar cambios significativos en la forma en que interactúan el VDP y el MOS, lo que muy probablemente supondría una importante pérdida de rendimiento.  Por lo tanto, esto se considera un compromiso aceptable.

## `VDU 15`: Modo por páginas desactivado *

Desactiva el modo por páginas. Este es el modo predeterminado.

## `VDU 16`: Borrar el área gráfica (`CLG`) {#clg}

Borra el área de visualización gráfica actual y la rellena con el color de fondo gráfico actual.

El cursor gráfico actual no se ve afectado.

Es idéntico a la palabra clave `CLG` de BASIC.

## `VDU 17, colour`: Establecer el color del texto (`COLOUR`) {#vdu-17}

Esto establecerá el color del texto actual en el color indicado, tal y como se define en la paleta de colores.

Los números de color comprendidos entre 0 y 127 se interpretan como colores de primer plano, y los números comprendidos entre 128 y 255 se interpretan como colores de fondo.

La gama real de colores admitidos dependerá del modo de pantalla que estés utilizando.  Los sistemas Agon solo pueden mostrar, en realidad, un máximo de 64 colores (numerados del 0 al 63).  El VDP recorrerá la paleta de colores en bucle si se especifica un número de color que se encuentre fuera del rango de colores admitido por el modo de pantalla.  Esto significa que, por ejemplo, el color 65 siempre es equivalente al color 1, o que, en un modo de pantalla de 16 colores, seleccionar el color 32 equivaldría a elegir el color 0.

Este comando es idéntico a la palabra clave `COLOUR` de BASIC.

## `VDU 18, mode, colour`: Establecer el color gráfico (`GCOL mode, colour`) {#vdu-18}

Este comando establecerá tanto el color gráfico actual como el modo de dibujo gráfico actual.

Al igual que con [`VDU 17`](#vdu-17), el número de color establecerá el color de primer plano si está en el rango 0-127, o el color de fondo si está en el rango 128-255, y se interpretará de la misma manera.

Hasta la versión Console8 VDP 2.5.0, incluida, la compatibilidad con el parámetro `mode` era muy limitada. El único modo totalmente compatible era el modo 0, que es el modo predeterminado. Este modo establece los píxeles en pantalla con el color de destino.  A partir de la versión VDP 1.04, existía una compatibilidad muy limitada con el modo 4, que invertía los píxeles en pantalla, pero solo era compatible con operaciones de trazado de líneas rectas.

A partir de Console8 VDP 2.6.0, los ocho modos básicos son compatibles con todas las operaciones de trazado actualmente admitidas. Se gestionan modos de trazado independientes para los colores de primer plano y de fondo.

La gama completa de modos disponibles es la siguiente:

| Modo | Efecto |
| ---- | ------ |
| 0 | Establece el píxel en pantalla con el valor del color de destino |
| 1 | Realiza una operación OR con el píxel en pantalla |
| 2 | Realiza una operación AND con el píxel en pantalla |
| 3 | Realiza una operación EOR con el píxel en pantalla |
| 4 | Invierte el píxel en pantalla |
| 5 | Sin operación |
| 6 | Realiza una operación AND entre el inverso del color especificado y el píxel en pantalla |
| 7 | Realiza una operación OR entre el inverso del color especificado y el píxel en pantalla |

Para obtener más información sobre los distintos comandos de trazado, consulta la [documentación de los comandos PLOT del VDP](PLOT-Commands.md)

(El sistema gráfico de Acorn admitía algunas opciones adicionales del modo GCOL, que permitían especificar el uso de un patrón de relleno, algo que actualmente no es compatible con el VDP del Agon. Es posible que se añada compatibilidad con estos modos en una futura versión del firmware del VDP.)

Este comando es idéntico a la palabra clave `GCOL` de BASIC.

## `VDU 19, l, p, r, g, b`: Definir color lógico {#vdu-19}

Este comando establece la paleta de colores, asignando un color lógico (es decir, el color seleccionado mediante [`VDU 17, colour`](#vdu-17) o [`VDU 18, mode, colour`](#vdu-18)) a un color físico. Esto resulta útil para definir colores personalizados o para redefinir los colores predeterminados.

Si el número de color físico que se proporciona es 255, el color se definirá utilizando los valores de rojo, verde y azul proporcionados.

Si el valor del color físico es inferior a 64, se interpreta como un número de color de 6 bits, cuyo valor en formato binario es `RRGGBB`.

Cualquier otro valor de color físico (es decir, de 64 a 254) no es válido y el comando se ignorará.

Si el color físico no es 255, se deben indicar igualmente los valores de rojo, verde y azul, aunque se ignorarán.

Los valores de rojo, verde y azul deben estar comprendidos entre 0 y 255.  Debes tener en cuenta que el hardware físico de Agon solo admite 64 colores, por lo que es posible que el color real que se muestre no sea exactamente el mismo que el solicitado.  Se elegirá el color más cercano.

Hasta la versión Console8 VDP 2.5.0, inclusive, este comando no tenía ningún efecto en el modo de pantalla de 64 colores, y la paleta en esos modos era fija.

A partir de Console8 VDP 2.6.0, el comando funciona en todos los modos de pantalla y permite definir colores personalizados. Ten en cuenta que, en el modo de pantalla de 64 colores, no existe una «paleta» para la salida de pantalla propiamente dicha, por lo que el comando no tendrá ningún efecto sobre la visualización actual de la pantalla.  Solo afectará a los colores utilizados para operaciones gráficas o de texto posteriores.

Cabe señalar que, a partir de Console8 VDP 2.10.1 en adelante, si te encuentras en un modo de pantalla con paleta (es decir, con menos de 64 colores) y redefines una entrada de la paleta para utilizar un color idéntico a una entrada ya existente, cualquier píxel dibujado en el búfer de trama con ese color corresponderá siempre a la entrada de la paleta con el número más bajo.  Se trata de una limitación del sistema gráfico subyacente que utiliza el VDP, el cual, aunque mantiene una paleta para la salida de la señal de vídeo, solo acepta comandos para dibujar utilizando colores «reales».  Esto podría dar lugar a algunos resultados inesperados en determinadas circunstancias, como por ejemplo si tu programa intenta generar animaciones mediante el ciclo de la paleta.  Esto se puede solucionar asegurándote de que tu paleta contenga entradas únicas cuando dibujes en la pantalla y, a continuación, cambiando la paleta una vez finalizado el dibujo.  En realidad, es poco probable que la mayoría de los usuarios se encuentren con este problema, ya que trabajarán con una paleta que no contiene entradas duplicadas, pero conviene tenerlo en cuenta.

(Esto es consecuencia de las mejoras en la gestión de la paleta.  Antes de la versión 2.10.0 del VDP, la paleta no se modificaba correctamente cuando se ajustaba una entrada, lo que podía provocar que el VDP utilizara colores incorrectos al dibujar mapas de bits.  Este problema se solucionó en la versión 2.10.0 del VDP.  Se considera que el hecho de que esto dé lugar al comportamiento descrito anteriormente es la opción menos mala.  Es posible que esto se solucione en una futura versión del firmware del VDP.)

A partir de la versión VDP 2.15.0, cuando este comando cambie correctamente una entrada de la paleta, las variables ["último color"](./VDP-Variables.md#last-colour) se actualizará para reflejar el cambio de paleta que se ha realizado, y se activarán todas las [funciones de devolución de llamada](./Buffered-Commands-API.md#command-80) que busquen un evento de «cambio de paleta».  

Este comando es equivalente a las dos formas en que se puede utilizar la palabra clave `COLOUR` de BASIC para redefinir la paleta de colores: `COLOUR l, p` o `COLOUR l, r, g, b`.

## `VDU 20`: Restablecer la paleta y los colores de texto/gráficos y los modos de dibujo §§ {#vdu-20}

Este comando restablecerá la paleta de colores a la paleta predeterminada y restablecerá los colores de texto y gráficos, así como los modos de dibujo, a sus valores predeterminados.

A partir de la versión 2.15.0 de VDP, este comando también establecerá las variables ["último color"](./VDP-Variables.md#last-colour) y activará un evento de «cambio de paleta» [callback](./Buffered-Commands-API.md#command-80).  Las variables de «último color» tendrán sus valores de rojo, verde y azul establecidos en 0, y los valores de color lógico y físico establecidos en 255.  Dado que 255 no es un valor válido para ninguna de estas variables, esto puede utilizarse para detectar que la paleta se ha restablecido.

## `VDU 21`: Desactivar la pantalla §§

Este comando «desactivará la pantalla», impidiendo que se procesen más comandos VDU.  Esto resulta útil para desactivar temporalmente la pantalla, por ejemplo, al utilizar la «impresora» para enviar datos a un terminal serie. La visualización real en pantalla no se apagará, pero el VDP dejará de procesar los comandos VDU, por lo que no se realizarán cambios en la visualización hasta que se vuelva a activar la pantalla.

La excepción a esto son los comandos `VDU 1` y `VDU 6`, que seguirán procesándose.  Si se ha habilitado la «impresora», los bytes enviados al VDP seguirán reenviándose a la «impresora», con las restricciones descritas en relación con `VDU 2`.

Tenga en cuenta que el comportamiento del sistema Agon difiere del de los sistemas Acorn cuando se ha llamado a `VDU 21`.  En un sistema Agon, cuando la pantalla se ha desactivado, el VDP considerará cada uno de los bytes recibidos como un nuevo comando, buscando específicamente un byte de comando `VDU 6` para volver a activar el intérprete de comandos.  No intentará interpretar ningún byte recibido como parámetro del comando anterior.  Un sistema Acorn, por el contrario, aceptaría parámetros para los comandos VDU, pero simplemente no procesaría el comando.  Esto significa que el código escrito para un sistema Acorn puede que no funcione correctamente en un sistema Agon si utiliza `VDU 21`.

## `VDU 22, n`: Seleccionar modo de pantalla (`MODE n`)

Cambia el modo de pantalla al número de modo indicado.

Consulta la documentación sobre [Modos de pantalla](Screen-Modes.md) para obtener más información sobre los modos de pantalla compatibles con el VDP de Agon.

Este comando es idéntico a la palabra clave de BASIC `MODE`.

Al cambiar el modo de pantalla se reiniciará el sistema gráfico, lo que restablecerá la mayoría de los ajustes a sus valores predeterminados.  Se mantendrá el comportamiento actual del cursor (tal y como se ha definido mediante [`VDU 23, 16, x, y`](#cursor-behaviour)).

## `VDU 23, n`: Reprogramar caracteres de pantalla / Comandos del sistema

El comando `VDU 23` tiene dos funciones.

En primer lugar, cuando `n` está comprendido entre 32 y 255, reprogramará el carácter de la fuente del sistema correspondiente al código de carácter indicado.  Esto resulta útil para redefinir el conjunto de caracteres o para añadir caracteres personalizados al conjunto de caracteres del sistema. El formato del comando en este modo es:
```
VDU 23, char_no, r1, r2, r3, r4, r5, r6, r7, r8
```
Donde `char_no` es el número de carácter que se va a reprogramar, y `r1` a `r8` son los 8 bytes de datos que definen el carácter en filas, de arriba abajo.  Cada byte define una fila del carácter, siendo el bit menos significativo de cada byte el que define el píxel más a la izquierda de la fila, y el bit más significativo el que define el píxel más a la derecha de la fila.

Ten en cuenta que, a partir de Console8 VDP 2.8.0, esta forma del comando solo funcionará si la fuente del sistema es la fuente seleccionada actualmente. Para obtener más información, consulta la documentación de la [API de fuentes](Font-API.md).

Además, en lugar de reprogramar el carácter de la pantalla, también hay una función disponible para [reasignar el carácter a un mapa de bits](System-Commands.md#vdu-23-0-92), lo que permite que estas sustituciones de caracteres de fuente sean multicolores.

Nota: Existe un comando del sistema VDU 23 relacionado que permite [programar todo el rango de caracteres del 0 al 255](System-Commands.md#vdu-23-0-90), y también hay disponible un comando de reinicio para [restablecer la fuente del sistema](System-Commands.md#vdu-23-0-91) a su valor predeterminado.

La segunda finalidad de este comando es enviar comandos del sistema al VDP.

Se admiten los siguientes comandos:

### `VDU 23, 0, <command>, [<arguments>]`: Comandos del sistema

Los comandos que comienzan por `VDU 23, 0` son [comandos del sistema](./System-Commands.md).  Estos comandos se utilizan para configurar el VDP y controlar su comportamiento.  Esto incluye funcionalidades como el [sistema de audio](Enhanced-Audio-API.md), la [API de comandos en buffer](Buffered-Commands-API.md), la [API de fuentes](Font-API.md) y la [API de gestión de contexto](Context-Management-API.md).

Se puede encontrar información sobre estos comandos en la documentación de [Comandos del sistema](System-Commands.md).

### `VDU 23, 1, n`: Control del cursor

Este comando controla el aspecto del cursor de texto.

| Valor | Significado |
| ----- | ------- |
| 0 | Ocultar el cursor |
| 1 | Mostrar el cursor |
| 2 | Hacer que el cursor permanezca fijo §§§§ |
| 3 | Hacer que el cursor realice un flash §§§§ |

Ten en cuenta que, cuando el cursor activo es el [cursor gráfico](#vdu-5), el cursor no será visible y los comandos de control del cursor no tendrán ningún efecto.

Las versiones anteriores de esta documentación indicaban que los valores 2 y 3 eran compatibles a partir de la versión 2.7.0 del VDP de Console8.  Lamentablemente, esto era incorrecto, ya que un error impedía que estos valores funcionaran correctamente.  (No obstante, esta funcionalidad se podía utilizar mediante `VDU 23, 0, &0A` en esa versión del VDP.)  A partir de la versión 2.8.0 del VDP de Console8, estos valores ya son compatibles.

### `VDU 23, 6, n1, n2, n3, n4, n5, n6, n7, n8`: Establecer el patrón de línea punteada §§§

Este comando establece el patrón de línea punteada para las distintas líneas punteadas ([`VDU 25`](#vdu-25)) [comandos PLOT](./PLOT-Commands.md).  El patrón se define mediante 8 bytes, donde cada bit de cada byte define un píxel del patrón.  Los bits se utilizan partiendo del bit más significativo del patrón, a partir de los bytes `n1`-`n8`, de modo que los bits más altos (los más significativos) del primer byte (`n1`) definen el inicio del patrón.

La longitud de repetición del patrón se establece mediante `VDU 23, 0, 242, n`, donde `n` es el número de píxeles durante los que se repetirá el patrón.  La longitud de repetición por defecto es 8, lo que significa que solo se utilizará el byte `n1` para el patrón. Si se establece la longitud de repetición en cero, se restablecerá el patrón por defecto, con la longitud de repetición por defecto.

El patrón de líneas punteadas actual se restablecerá al cambiar el modo de pantalla.

La compatibilidad con este comando se añadió en Agon Console8 VDP 2.7.0.

### `VDU 23, 7, extent, direction, movement`: Desplazamiento {#vdu-23-7}

Este comando desplaza la pantalla en una dirección determinada.

El parámetro `extent` controla qué parte de la pantalla se desplazará.  Un valor de `0` se refiere a la ventana de visualización de texto actual, un valor de `1` se refiere a toda la pantalla, un valor de `2` se refiere al área de visualización gráfica actual, y `3` se interpreta como el área de visualización «activa» actual (seleccionada mediante [`VDU 4`](#vdu-4) o [`VDU 5`](#vdu-5)).

El parámetro `direction` puede adoptar uno de los siguientes valores:

| Valor | Significado |
| ----- | ------- |
| 0 | Desplazamiento hacia la derecha |
| 1 | Desplazamiento hacia la izquierda |
| 2 | Desplazamiento hacia abajo |
| 3 | Desplazamiento hacia arriba |
| 4 | Desplazamiento en dirección positiva del eje X * |
| 5 | Desplazamiento en dirección negativa del eje X * |
| 6 | Desplazamiento en dirección positiva del eje Y * |
| 7 | Desplazamiento en dirección negativa del eje Y * |

\* La compatibilidad con estos valores se añadió en Agon Console8 VDP 2.5.0 para los valores de comportamiento del cursor establecidos por `VDU 23, 16, x, y`, pero solo para los bits 1 y 2.  A partir de la versión 2.7.0 del VDP de Console8, también se admite el bit 3 del comportamiento del cursor, lo que permite intercambiar las direcciones X e Y, de modo que X sea vertical y Y horizontal.

El parámetro `movement` controla la cantidad de desplazamiento.  Un valor de `0` significa que la pantalla se desplazará un ancho o una altura de carácter en la dirección indicada.  Cualquier otro valor se interpreta como el número de píxeles que se deben desplazar en la dirección indicada.

En Agon Console8 VDP 2.5.0 se añadió la compatibilidad con un valor de `movement` igual a cero. Antes de esta versión, un valor de `movement` igual a cero se interpretaba como ausencia de movimiento.

La implementación de este comando en Agon difiere de la de los sistemas Acorn en la interpretación de los parámetros `movement` y `extent`.  En los sistemas Acorn, los únicos valores válidos de `extent` son 0 o 1.  El parámetro de Acorn también solo puede ser 0 o 1, pero el movimiento vertical siempre sería de una altura de carácter, y el movimiento horizontal, de un ancho de carácter para un valor de movimiento de 0, y de un byte para un valor de movimiento de 1, lo que hacía que los resultados de este comando variaran en función del modo de pantalla actual.  La implementación de este comando en Agon ofrece mayor flexibilidad y permite desplazarse un número determinado de píxeles en cualquier dirección, a costa de cierta compatibilidad.

### `VDU 23, 16, setting, mask`: Definir el comportamiento del movimiento del cursor {#cursor-behaviour}

Este comando controla el comportamiento del cursor de texto.  Se utiliza para ajustar el comportamiento del cursor mediante una máscara de bits.  La nueva configuración se calcula de la siguiente manera:
```
new_setting = (current_setting AND mask) EOR setting
```

Este método para configurar el comportamiento del cursor permite activar o desactivar bits individuales sin necesidad de conocer la configuración actual. Sin embargo, el uso de `AND` y `EOR` puede resultar un poco confuso y difícil de entender.  Al utilizar `EOR`, estamos invirtiendo los bits establecidos en el valor de `setting`, en lugar de simplemente activarlos.  Si proporcionamos un valor de `mask` igual a `0`, no se conservará ningún bit de `current_setting`, y la nueva configuración será simplemente igual al valor de `setting`.  Si la máscara es `255` (es decir, todos los bits activados), el nuevo comportamiento del cursor resultante será la configuración actual con los bits de `setting` invertidos.    Por lo tanto, se puede garantizar que solo se modifiquen los bits que se deseen cambiar —y que el resto permanezca inalterado— proporcionando un valor de `mask` que tenga todos los bits activados excepto aquellos que se deseen cambiar, y asegurándose de que el valor de `setting` solo tenga activados los bits que se deseen cambiar.

Por ejemplo, si solo se desea habilitar la protección contra el desplazamiento (bit 0) sin afectar a ninguna de las demás configuraciones, se podría utilizar:
```
VDU 23, 16, 1, 254
```

La interpretación de las banderas del byte de configuración es la siguiente:

| Bit | Valor | Significado |
| --- | ----- | ------- |
| 7 | 0 | Valor normal |
| 7 | 1 | Indefinido |
| 6 | 0 | El cursor gráfico (modo VDU 5) realiza un cr/lf implícito cuando se desplaza fuera del borde derecho del área de visualización gráfica |
| 6 | 1 | El cursor gráfico continúa más allá del borde del área de visualización gráfica |
| 5 | 0 | El cursor se desplaza hacia la derecha después de imprimir un carácter |
| 5 | 1 | El cursor no se desplaza hacia la derecha después de imprimir un carácter § |
| 4 | 0 | El cursor de texto (modo VDU 4) se desplazará cuando se salga de la parte inferior de la pantalla |
| 4 | 1 | El cursor de texto volverá a la parte superior de la pantalla cuando se salga de la parte inferior de la pantalla § |
| 3, 2, 1 |  | Define la dirección del cursor, de la siguiente manera * |
| 3, 2, 1 | 0 0 0 | La dirección X es hacia la derecha, la dirección Y es hacia abajo * |
| 3, 2, 1 | 0 0 1 | La dirección X es hacia la izquierda, la dirección Y es hacia abajo * |
| 3, 2, 1 | 0 1 0 | La dirección X es hacia la derecha, la dirección Y es hacia arriba * |
| 3, 2, 1 | 0 1 1 | La dirección X es hacia la izquierda, la dirección Y es hacia arriba * |
| 3, 2, 1 | 1 0 0 | La dirección X es hacia abajo, la dirección Y es hacia la derecha * |
| 3, 2, 1 | 1 0 1 | La dirección X es hacia abajo, la dirección Y es hacia la izquierda * |
| 3, 2, 1 | 1 1 0 | La dirección X es hacia arriba, la dirección Y es hacia la derecha * |
| 3, 2, 1 | 1 1 1 | La dirección X es hacia arriba, la dirección Y es hacia la izquierda * |
| 0 | 0 | Desactivar la protección contra el desplazamiento |
| 0 | 1 | Activar protección contra el desplazamiento § |

El valor por defecto de cada parámetro es cero, es decir, todos los bits están desactivados.

\* La compatibilidad completa con estos parámetros se añadió en Agon Console8 VDP 2.7.0.  En Console8 VDP 2.5.0 se añadió compatibilidad parcial con los bits 1 y 2, pero solo para el desplazamiento basado en la dirección ([`VDU 23, 7`](#vdu-23-7)).

§ Aunque la documentación de Quark afirma que los bits 4 y 5 son compatibles con la versión 1.04 del VDP de Quark, en realidad no lo eran en el firmware del VDP. El cursor siempre se desplazaba hacia la derecha tras imprimir un carácter, y el cursor de texto nunca podía volver al inicio de la pantalla.  Los bits de dirección del cursor tampoco eran compatibles.  La compatibilidad con la protección contra el desplazamiento también se limitaba a una implementación incorrecta (con errores), que simplemente impedía el desplazamiento vertical.  En Agon Console8 VDP 2 se añadió la compatibilidad completa con todas estas funciones.7.0.  En la versión VDP 2.15.0 se realizaron mejoras adicionales para garantizar que la protección contra el desplazamiento funcionara exactamente igual que en los sistemas Acorn.

La protección contra el desplazamiento, cuando está activada, garantiza que, al imprimir un carácter cuando el cursor de texto se encuentra en la última posición de carácter de la pantalla, se genere un «salto de línea pendiente» y el cursor espere en el borde de la pantalla, en lugar de desplazarse inmediatamente a la línea siguiente y provocar que la pantalla se desplace.  Si se imprime un carácter posterior o se ejecuta un comando «cursor a la derecha» ([`VDU 9`](#vdu-9)), el salto de línea pendiente se ejecutará justo antes de que se imprima el siguiente carácter o se mueva el cursor.  Si el cursor se desplaza de nuevo dentro la pantalla, el salto de línea pendiente se cancelará.

Por lo tanto, habilitar la protección contra el desplazamiento permite imprimir un carácter en la posición más a la derecha y en la parte inferior de la pantalla sin provocar que esta se desplace.

### `VDU 23, 23, n`: Establecer el grosor de la línea §§§

Este comando establece el grosor de línea para los distintos comandos de dibujo de líneas.  El grosor de línea se establece en `n` píxeles.  El grosor de línea predeterminado es de 1 píxel.

Este comando se añadió a Agon Console8 VDP 2.6.0.  Antes de esa versión, el grosor de la línea era siempre de 1 píxel. Los comandos PLOT que dibujan formas rellenas no se ven afectados por el grosor de la línea. Los comandos de trazado de líneas que omiten el primer o el último punto pueden producir resultados inesperados cuando el grosor de la línea es superior a 1.

### `VDU 23, 27, <command>, [<arguments>]`: Comandos de mapas de bits y sprites

Consulta la documentación [Comandos de mapas de bits y sprites](Bitmaps-API.md) para obtener más información.

### `VDU 23, 28`: Hexload

Este comando cambia el VDP a un receptor/decodificador dedicado de Intel Hex. Tras enviar este comando, el VDP bloquea temporalmente todas las demás funciones y espera datos formateados en Intel Hexen su puerto USB/serie. La velocidad de transmisión y los ajustes de configuración serie se muestran en pantalla, y el VDP recorre todos los registros entrantes hasta que se recibe el registro final de «Fin de archivo».
A partir de la versión 2.8.2+ de console8-vdp, el usuario puede pulsar la tecla «Esc» para abortar una transferencia entrante y devolver el VDP a su funcionamiento habitual.

Se puede encontrar documentación detallada sobre el formato Intel Hex [aquí](https://en.wikipedia.org/wiki/Intel_HEX)

El objetivo de hexload es permitir al usuario enviar archivos binarios directamente a la memoria del eZ80, utilizando un archivo binario con formato de texto (Intel Hex) desde un PC externo al puerto USB/serie externo de un sistema Agon. La solución cuenta con varios componentes que deben funcionar conjuntamente para que esto sea posible:

![overview](../images/hexload.png)

Un cliente específico que envía la secuencia VDU al VDP, para iniciar el receptor/decodificador «remoto» de Intel Hex, es el componente responsable de recibir registros de datos preformateados del VDP. Los datos se envían al cliente mediante paquetes de pulsaciones de teclas virtuales del VDP, en los que cada paquete contiene un código de tecla ASCII para cada byte recibido.

A continuación se detalla el formato de estos datos y la secuencia de eventos del protocolo hacia el cliente.
El actual hexload [utility](https://github.com/envenomator/agon-hexload) transmite los datos entrantes directamente a la memoria y, opcionalmente, al sistema de archivos. Las direcciones de destino en memoria dependen de los registros de direcciones presentes en el archivo Intel Hex enviado al VDP. Si no hay registros de dirección (por ejemplo, cuando se convierte un archivo binario al formato Intel Hex antes de enviarlo), el VDP utiliza por defecto la dirección de carga de Agon 0x40000.

El MOS no tiene ninguna función específica, salvo la de aceptar paquetes de teclado virtual y enviar bytes al VDP.

Para transferir de forma fiable el flujo entrante de Intel Hex a la máxima velocidad serie, el VDP ejecuta un receptor dedicado a Intel Hex y decodifica todos los registros Intel Hex en paquetes de datos que se envían al MOS como pulsaciones de teclas virtuales. Esto permite que el VDP realice la mayor parte del procesamiento de Intel Hex, mientras que el eZ80, de menor potencia, puede centrarse en la recepción de datos.

Las líneas de control de flujo RTS/CTS de la interfaz USB/serie están cableadas de forma fija para la selección de arranque del ESP32, según los estándares de Espressif. Por lo tanto, no es posible aplicar ningún control de flujo en esta interfaz serie, lo que puede provocar una pérdida periódica de paquetes entrantes. Aunque el formato Intel Hex especifica una suma de comprobación al final de cada registro, esta solo detectará errores de un solo bit y no problemas de varios bits que surgen fácilmente cuando se produce un desbordamiento en la interfaz USB/serie. Para solucionar esto, el VDP a partir de la versión 2.8.2+ admite un formato Intel Hex ampliado, propio de Agon, en el que se lleva a cabo una verificación CRC16 en cada registro entre el PC y el VDP, y el VDP devuelve el CRC16 que ha calculado. El PC emisor puede detectar si el VDP ha recibido datos incorrectos, tras lo cual retransmite un registro si es necesario. Al inicio de una sesión en formato ampliado, el PC envía un registro Intel Hex personalizado que contiene la suma de comprobación CRC32 completa de todos los datos que se van a enviar al VDP. A continuación, el VDP verifica y muestra los resultados tras la recepción del registro de fin de archivo.

Las líneas de control de flujo RTS/CTS entre el VDP y el eZ80 solo se utilizan en un sentido, hacia el VDP, y no desde el VDP hacia el eZ80. Esto plantea un problema similar a la falta de control de flujo. El formato de datos enviado a la utilidad hexload espera periódicamente un acuse de recibo y solicita que se reenvíe al VDP una copia de la suma de comprobación de cada registro. A partir de la versión 2.8.2, al utilizar el formato ampliado, el VDP retransmitirá datos dañados al eZ80, ya que dispone de un mecanismo para pausar temporalmente el tráfico entrante procedente del PC.

#### Registros de datos internos

En cada registro Intel Hex DATA, el VDP envía estos bytes como pulsaciones de tecla virtuales al MOS:

1. Byte de inicio/fin: 0x01 indica que sigue un paquete de datos; 0x00 indica el fin de la transferencia o el retorno al funcionamiento normal del VDP
2. Tres bytes de la dirección de 24 bits del paquete siguiente, en formato big-endian (U / H / L)
3. Un único byte que contiene el número de bytes de datos que se van a enviar en este paquete
4. Entre 0 y n bytes de datos, tal y como se ha indicado anteriormente

A continuación, la utilidad hexload debe transmitir un único byte al VDP, que contenga el complemento a 2 de la suma de todos los bytes recibidos. El VDP suma este byte a la suma de comprobación acumulada para detectar e indicar errores de comunicación a la utilidad «hexload».
La información de direcciones procedente de los registros «Intel Hex ADDRESS» es analizada por el VDP y enviada a la utilidad «hexload» como parte de paquetes de datos con un conector de dirección.

#### Formato Intel Hex ampliado

Se ha diseñado un formato ampliado propio de Agon para permitir comprobaciones CRC16 en cada línea de los registros Intel Hex, la retransmisión en caso de fallo en la verificación y una verificación CRC32 completa al final de la transmisión. El VDP cambia a la recepción del formato ampliado al recibir un registro de inicio específico con formato IntelHex:

 :06 0000 FF XXXXXXXX CC

1. : inicio del registro
2. 6 bytes de datos de carga útil, indicados por un solo byte (2 nibbles ASCII «06»)
3. Dirección de inicio 0x0000 (4 nibbles ASCII «0000» ignorados / no utilizados)
4. Tipo de registro no estándar 0xFF (2 nibbles ASCII «FF»)
5. El CRC32 de toda la carga útil que se va a enviar, en formato Intel Hex (6 nibbles ASCII)
6. Una suma de comprobación Intel Hex estándar de un solo byte (2 nibbles ASCII)
Este comando lo utiliza la utilidad «hexload» y no debe ser utilizado por aplicaciones de usuario.

Tras cambiar al formato ampliado, el VDP espera que todos los registros Intel Hex posteriores incluyan un CRC16 anexo, que contenga el CRC16 del registro Intel Hex original, incluido el carácter «:». De este modo, se puede verificar todo el contenido. El CRC16 se envía en formato Intel Hex, utilizando 4 nibbles ASCII.
A continuación, el VDP devuelve su propio CRC16 calculado en formato binario (2 bytes), lo que permite a la aplicación emisora del PC retransmitir los registros si es necesario.

Una vez que el remitente del PC envía el último registro Intel Hex (fin de archivo), el VDP devuelve el CRC32 que ha calculado en formato binario (4 bytes) y emite una declaración de resultado antes de salir de su función de receptor/decodificador.

## `VDU 24, left; bottom; right; top;`: Establecer el área de visualización gráfica ** {#graphics-viewport}

Este comando establece el área de visualización gráfica.  El área de visualización gráfica define la zona de la pantalla en la que se dibujarán los gráficos.  También es la zona que se borrará mediante el comando [`VDU 16`](#clg)].

Cabe señalar que las coordenadas proporcionadas para este comando deben encontrarse dentro del área de la pantalla. Si las coordenadas están fuera del área de la pantalla, el comando se ignorará. Al utilizar coordenadas del sistema operativo (el sistema de coordenadas predeterminado) , esto significa que las coordenadas deben estar en el intervalo 0-1279 para las posiciones del eje x, y 0-1023 para las posiciones del eje y.

Las coordenadas indicadas son «inclusivas», lo que significa que se dibujarán las ubicaciones hasta las indicadas, incluidas estas.  Por lo tanto, para establecer una ventana gráfica de un solo píxel de altura, las coordenadas de `bottom` y `top` deben ser iguales.

(Ten en cuenta que, debido a un error en el firmware del VDP, las ventanas gráficas de un solo píxel de ancho o de alto no eran compatibles hasta la versión 2.7.0 del VDP de Console8. Antes de esa versión, se ignoraba cualquier comando destinado a establecer una ventana gráfica de un solo píxel de alto.)

## `VDU 25, mode, x; y;`: Comando PLOT {#vdu-25}

Este comando se utiliza para trazar gráficos y es equivalente al comando [`PLOT`](./PLOT-Commands.md) de BASIC.

El objetivo de este comando es admitir toda la funcionalidad original de Acorn, sin embargo, algunas de las operaciones de trazado de Acorn aún no son compatibles. La compatibilidad con los modos de trazado se ha ampliado considerablemente con el tiempo y seguirá ampliándose en el futuro.

Para obtener más información, consulta la documentación sobre los [comandos PLOT](PLOT-Commands.md).

## `VDU 26`: Restablecer las ventanas gráficas y de texto **

Este comando restablece las ventanas gráficas y de texto a sus valores predeterminados, coloca el cursor de texto en la posición inicial y restablece el origen gráfico.  La ventana gráfica predeterminada es toda la pantalla, y la ventana de texto predeterminada es toda la pantalla.

Nota: antes de la versión 2.8.0 de Console8 VDP, este comando tenía un error y no restablecía el origen de los gráficos.

## `VDU 27, char`: Mostrar un carácter en pantalla § {#vdu-27}

Envía el siguiente carácter a la pantalla. Esto permite dibujar en la pantalla caracteres fuera del rango ASCII normal de 32-126 y 128-255.

## `VDU 28, left, bottom, right, top`: Establecer el área de visualización de texto ** {#text-viewport}

Esto define un área de visualización de texto.  El área de visualización de texto define la zona de la pantalla en la que se dibujará el texto.  También es la zona que se borrará mediante el comando [`VDU 12`](#cls).

Las coordenadas indicadas son posiciones de caracteres, basadas en la fuente seleccionada actualmente, no posiciones de píxeles.  Son posiciones absolutas que no tienen en cuenta la [configuración del comportamiento del cursor de texto](#cursor-behaviour).

## `VDU 29, x; y;`: Establecer el origen gráfico

Este comando establece el origen gráfico.  Esto determina el punto de la pantalla respecto al cual se refieren las coordenadas gráficas para los comandos de dibujo.

## `VDU 30`: Cursor de inicio

En el modo `VDU 4`, este comando desplaza el cursor de texto a la posición inicial de la ventana de visualización de texto actual.  En el modo `VDU 5`, este comando desplaza el cursor gráfico a la posición inicial dentro de la ventana de visualización gráfica actual.

La posición inicial se determina yendo al principio de la línea actual y desplazándose luego hasta la posición del carácter más alto de la ventana de visualización actual.  La posición inicial se rige por la configuración actual de [ajustes de comportamiento del cursor](#cursor-behaviour).

## `VDU 31, x, y`: Mover el cursor de texto a la posición de texto x, y

Mueve el cursor de texto a la posición de texto indicada.  Las coordenadas indicadas son posiciones de caracteres basadas en la fuente seleccionada actualmente, no posiciones de píxeles, y respetan el [comportamiento del cursor](#cursor-behaviour).

Esto equivale a la instrucción BASIC `TAB(x, y)`.

Ten en cuenta que, si has cambiado la ventana de visualización de texto, las coordenadas indicadas serán relativas a dicha ventana, no a toda la pantalla.

Las coordenadas indicadas deben estar dentro del área de visualización de texto activa actualmente o, si no se ha establecido ninguna, en toda la pantalla. Si no es así, el comando se ignorará y el cursor no se moverá.

## `VDU 127`: Retroceso {#vdu-127}

Mueve el cursor de texto un carácter hacia atrás y borra el carácter situado en esa posición, respetando el [comportamiento del cursor](#cursor-behaviour) definido actualmente.
