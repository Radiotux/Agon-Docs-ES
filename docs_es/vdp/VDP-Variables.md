# Variables del VDP

Las variables del VDP permiten tanto leer como modificar el estado del VDP.  Se pueden utilizar para habilitar una función experimental, leer o modificar el estado actual del VDP, o almacenar información para su uso en una secuencia de [comandos almacenados en buffer](./Buffered-Commands-API.md).

Las variables del VDP son valores de 16, aunque algunas variables pueden utilizar únicamente los 8 bits inferiores.  Si bien las variables se almacenan de forma nativa como valores sin signo, el VDP las interpretará como valores con signo cuando sea necesario; por ejemplo, las coordenadas gráficas pueden ser negativas, y el VDP las interpretará como tales.

Actualmente, las variables se dividen en tres categorías generales: banderas de prueba, ajustes del sistema y variables de VDU.  En el futuro añadiremos más variables para mostrar el estado del sistema de audio.  A estas categorías se les han asignado amplios rangos de identificadores de variables para permitir una futura expansión y facilitar la identificación del tipo de variable.

Las banderas se utilizan para habilitar una función que puede ser experimental, no estar aún totalmente implementada, cuya API pueda cambiar o que no haya sido probada por completo.

Las variables de configuración del sistema proporcionan acceso a información del sistema VDP, como el uso de memoria, los datos del reloj en tiempo real y la configuración del teclado.

Las variables VDU proporcionan acceso al estado del sistema gráfico, incluida información específica del contexto que puede cambiar al cambiar [context](Context-Management-API.md).

El sistema de variables VDP se añadió en Console8 VDP 2.9.0 y, en un principio, se utilizaba únicamente para banderas de prueba.

La versión Console8 VDP 2.12.0 ha añadido muchas variables nuevas que revelan el estado del VDP y permiten realizar cambios en dicho estado.  Ahora también es posible utilizar variables del VDP en comandos almacenados en buffer.  Esto permite utilizar comandos condicionales para comprobar el valor de una variable, así como leer el contenido de una variable en un buffer.

En la versión VDP 2.15.0 se realizaron nuevas ampliaciones del sistema de variables del VDP, que revelan más información y funcionalidades relacionadas con [los eventos del VDP](./Buffered-Commands-API.md#command-80).


## API de variables

Solo hay dos llamadas a la API para trabajar directamente con variables VDP: una para establecer una variable y otra para borrarla. A partir de la versión VDP 2.12.0, la API de comandos almacenados en buffer también permite leer variables en un buffer y utilizar comandos condicionales para realizar comprobaciones con respecto a una variable.

Los comandos para establecer y borrar variables se describen en la [documentación de comandos del sistema](./System-Commands.md#vdp-var-set).  En resumen, son los siguientes:

* `VDU 23, 0, &F8, variableId; value;`: Establecer una variable VDP
* `VDU 23, 0, &F9, variableId;`: Borrar una variable VDP

La [API de comandos almacenados en buffer](./Buffered-Commands-API.md) también se ha actualizado para admitir el uso de variables.  Todos los comandos condicionales, como la [llamada condicional](./Buffered-Commands-API.md#command-6) y el [salto condicional a un desplazamiento](./Buffered-Commands-API.md#command-10), admiten condiciones que se comprueban con variables VDP.  También se ha añadido un nuevo comando para [leer el valor de una variable VDP y almacenarlo en un búfer](./Buffered-Commands-API.md#command-48), que puede utilizarse para insertar valores de variables en secuencias de comandos.


## Rangos de ID de variables

Todas las variables enumeradas están disponibles a partir de la versión 2.12.0 del VDP.  Las variables que se introdujeron en las versiones 2.9.0 y 2.11.0 están marcadas como tales.

Los rangos generales de ID de variables son los siguientes:

| Rango de ID de variables | Descripción |
| ----------- | ----------- |
| 0x0001-0x00FF | [Indicadores de prueba](#test-flags) |
| 0x0100-0x0FFF | [Variables del sistema](#system-variables) |
| 0x1000-0x1FFF | [Variables VDU](#vdu-variables) (sistema de gráficos/texto) |
| 0x2000-0x2FFF | Reservado para variables del sistema de audio |
| 0x3000-0x3FFF | Reservado para uso futuro |
| 0x4000-0xFFFF | Disponibles para uso general |

El sistema no impedirá el uso de variables en los rangos reservados; sin embargo, dentro del rango de las «variables VDU», los valores que el sistema no admita directamente no se almacenarán y no podrán leerse.


## Banderas de prueba

En general, las banderas de prueba se utilizan para habilitar funciones que aún no están totalmente implementadas o que pueden considerarse experimentales con una API sujeta a cambios.  Normalmente, una nueva función requerirá que se active una bandera de prueba para habilitarla hasta que la función esté totalmente implementada y se considere estable; en ese momento, el programa ya no necesitará activar la bandera para utilizar la función.  A medida que una función se desarrolla con el tiempo, es posible que los programas tengan que cambiar el valor al que han establecido el indicador de prueba para poder adoptar los nuevos cambios en la API.  Es posible que una nueva función siga reconociendo su indicador de prueba después de haber sido implementada por completo, con el fin de permitir que los programas que utilizaban versiones anteriores de su API sigan funcionando, pero esto no está garantizado.

Los indicadores de prueba son, en esencia, simples variables. Por lo tanto, establecer un indicador de prueba para una función que ya se ha implementado por completo y que ya no requiere que se establezca dicho indicador no tendrá ningún efecto perjudicial. El indicador de prueba se ignorará y la función funcionará con normalidad.

A partir de Console8 VDP 2.9.0, se admiten las siguientes banderas de prueba:

| ID de variable | Valor | Descripción |
| ------- | ----- | ----------- |
| 1 | 0 (cualquiera) | Habilita la función «Transformaciones afines» (disponible a partir de la versión 2.9.0) |
| 2 | 0 (cualquiera) | Habilita los sprites de hardware |

Si se establece una bandera que no se reconoce, no tendrá ningún efecto.  Esto significa que, si una función deja de ser una función de prueba y ya no requiere que se establezca una bandera para su uso, siempre que la API de la función siga siendo la misma, el software que establezca la bandera para habilitar la función seguirá funcionando.

En el caso de las banderas de prueba actuales que admite el VDP, se puede establecer cualquier valor para habilitar la función, pero se recomienda encarecidamente establecer dichas banderas con un valor de cero. Es posible que las banderas futuras requieran valores específicos para controlar el funcionamiento de la función.

(Algunas funciones que pueden considerarse experimentales utilizan variables fuera de este rango para activarlas. En general, esto se debe a que la función puede utilizar una variable para controlar su funcionamiento, lo cual seguirá siendo necesario una vez que la función esté plenamente implementada. No obstante, por lo general se evitará esta práctica.)


## Variables del sistema

En términos generales, las variables del sistema se utilizan para leer y modificar el estado y la configuración del VDP que no están relacionados _directamente_ con el estado actual del contexto gráfico o el modo de pantalla. Dentro del bloque de variables del sistema hay subbloques para diferentes tipos de información del sistema.

Los subrangos dentro de las variables del sistema son, a grandes rasgos, los siguientes:

| Bloque | Descripción |
| ----------- | ----------- |
| 0x0100-0x01FF | [Ajustes del sistema de comunicaciones](#comms-vars) |
| 0x0200-0x0208 | [Datos del reloj en tiempo real](#rtc-vars) |
| 0x0209-0x020F | Reservado para uso futuro |
| 0x0210-0x021F | [Información de memoria VDP](#vdp-mem-vars) |
| 0x0220-0x022F | [Configuración del teclado](#keyboard-vars) |
| 0x0230-0x023F | [Gestión de contexto](#context-vars) |
| 0x0240-0x024F | [Configuración del ratón](#mouse-vars) * |
| 0x0250-0x025F | [Información de eventos del teclado](#key-event) |
| 0x0250-0x02FF | Reservado para uso futuro |
| 0x0300-0x03FF | [Configuración/indicadores de mejora del sistema gráfico](#graphics-settings) |
| 0x0400-0x04FF | [Configuración de control del sistema de mapas de bits/sprites](#bitmap-sprite-settings) |
| 0x0500-0x05FF | [Variables de último valor](#response-vars) |
| 0x0600-0x07FF | Reservado para uso futuro |
| 0x0800-0x08FF | [Mapa de teclado](#key-map) |
| 0x0900-0x0FFF | Reservado para uso futuro |

\* Las variables de configuración del ratón se añadieron a este rango en la versión 2.15.0 de VDP, ya que representan ajustes globales para el sistema del ratón.

Muchas variables del sistema se pueden configurar y ajustar mediante otros comandos de VDU

A partir de Console8 VDP 2.12.0, se admiten las siguientes variables del sistema:

### Ajustes del sistema de comunicaciones {#comms-vars}

| ID de variable | Valor | Solo lectura | Se puede borrar | Descripción |
| ------- | ----- | --- | --- | ----------- |
| 0x0101 | 0/1 | | X | Bandera de control de flujo de hardware UART en dúplex completo. Está destinado al uso interno de MOS. Nota: al activar este indicador se interrumpirá la comunicación con MOS, a menos que se utilice una versión adecuada de MOS que admita el control de flujo en dúplex completo. La primera versión de MOS que admite esta función es MOS 3.0 alpha 3 |
| 0x0102 | n/a | | X | Reservado para uso futuro (Tamaño del buffer en MOS para paquetes del protocolo VDP) |
| 0x0103 | | | X | Suprime el siguiente paquete del protocolo VDP. Esta variable se borra automáticamente tras el siguiente intento de enviar un paquete del protocolo VDP (añadido en VDP 2.15.0) |
| 0x0110 | 0/1 | | X | Reservado para uso futuro (Reenvía los datos recibidos, para redireccionamiento/spool, con una versión adecuada de MOS que admita esta función) |

Al establecer la variable 0x0103 en cualquier valor, se suprimirá y descartará el siguiente paquete de protocolo VDP que se enviaría a MOS. Esto puede utilizarse para evitar que eventos específicos envíen datos a MOS, lo que podría resultar útil en determinadas circunstancias. Por ejemplo, una implementación de que intercepte eventos del teclado para mover el cursor del ratón podría utilizar esto para evitar que los eventos de teclado pertinentes se envíen a MOS.

### Datos del reloj en tiempo real {#rtc-vars}

| ID de variable | Valor | Solo lectura | Borrable | Descripción |
| ------- | ----- | --- | --- | ----------- |
| 0x0200 | 0-999 | | | Año del reloj en tiempo real |
| 0x0201 | 1-12 | | | Mes del reloj en tiempo real |
| 0x0202 | 1-31 | | | Día del reloj en tiempo real |
| 0x0203 | 0-23 | | | Hora del reloj en tiempo real |
| 0x0204 | 0-59 | | | Minuto del reloj en tiempo real |
| 0x0205 | 0-59 | | | Segundo del reloj en tiempo real |
| 0x0206 | 0-999 | X | | Milisegundos del reloj en tiempo real |
| 0x0207 | 0-6 | X | | Día de la semana del reloj en tiempo real |
| 0x0208 | 0-366 | X | | Día del año del reloj en tiempo real |

### Información de la memoria VDP {#vdp-mem-vars}

| ID de variable | Valor | Solo lectura | Borrable | Descripción |
| ------- | ----- | --- | --- | ----------- |
| 0x0210 | | X | | Bytes bajos de PSRAM libre |
| 0x0211 | | X | | Bytes altos de PSRAM libre |
| 0x0212 | | X | | Número de buffers utilizados |

### Ajustes del teclado {#keyboard-vars}

| ID de variable | Valor | Solo lectura | Borrable | Descripción |
| ------- | ----- | --- | --- | ----------- |
| 0x0220 | 0-17 | | | Distribución del teclado (si se establece un número no válido, se pondrá a cero) |
| 0x0221 | 0/1 | | | Activar/desactivar teclas de control (si se establece cualquier valor distinto de cero, se pone a 1) |
| 0x0222 | 240-1000 | | | Retardo de repetición del teclado (milisegundos, redondeado al 250 más cercano) |
| 0x0223 | 33-500 | | | Velocidad de repetición del teclado (caracteres por segundo) |
| 0x0224 | 0-7 | | | Estado del LED del teclado (máscara de bits, valores combinados de NumLock, CapsLock y ScrollLock) |
| 0x0225 | 0/1 | | | Estado del LED de NumLock del teclado (1 = encendido, 0 = apagado) |
| 0x0226 | 0/1 | | | Estado del LED de CapsLock del teclado (1 = encendido, 0 = apagado) |
| 0x0227 | 0/1 | | | Estado del LED de ScrollLock del teclado (1 = encendido, 0 = apagado) |

### Gestión del contexto {#context-vars}

| ID de variable | Valor | Solo lectura | Borrable | Descripción |
| ------- | ----- | --- | --- | ----------- |
| 0x0230 | 0-255 | | | ID del contexto activo actual |

### Ajustes del ratón {#mouse-vars}

La compatibilidad con los ajustes del ratón en este rango se añadió en la versión 2.15 de VDP.

| ID de variable | Valor | Solo lectura | Se puede borrar | Descripción |
| ------- | ----- | --- | --- | ----------- |
| 0x0240 | | | X | ID del cursor del ratón * |
| 0x0241 | 0/1 | | X | Ratón activado. El ratón solo se puede activar si hay un ratón conectado físicamente al puerto PS/2 de tu Agon |
| 0x0242 | | | | Posición X del cursor del ratón en coordenadas de pantalla |
| 0x0243 | | | | Posición Y del cursor del ratón en coordenadas de pantalla |
| 0x0244 | 0-7 | X | | Estado de los botones del cursor del ratón.  El bit 0 indica que el botón izquierdo está pulsado, el bit 1 que el derecho y el bit 2 que el central |
| 0x0245 | | X | | Delta de la rueda del ratón |
| 0x0246 | | | | Frecuencia de muestreo del ratón |
| 0x0247 | | | | Resolución del ratón |
| 0x0248 | | | | Escala del ratón |
| 0x0249 | | | | Aceleración del ratón |
| 0x024A | | | | Aceleración de la rueda del ratón |
| 0x024B | 0/1 | | X | Cursor del ratón visible |

\* Al establecer el ID del cursor del ratón en un ID válido (a partir de la versión VDP 2.15), el cursor del ratón siempre se mostrará; al establecerlo en un ID no válido, se ocultará, pero no se modificará el valor almacenado. Al borrar el valor, el ID del cursor del ratón se restablecerá al valor por defecto (0) y se ocultará el cursor.  Esto también afectará a la variable «cursor del ratón visible» en consecuencia.

### Información sobre eventos del teclado {#key-event}

En la versión VDP 2.15 se añadió la compatibilidad con la información sobre eventos y estados del teclado en este rango.

Los valores de este rango proporcionan información sobre el último evento de teclado que se produjo.  Esto incluye todos los datos enviados a MOS al pulsar una tecla, además de algo más de información.

| ID de variable | Valor | Solo lectura | Se puede borrar | Descripción |
| ------- | ----- | --- | --- | ----------- |
| 0x0250 | | X | | Byte inferior: último valor del código de tecla ASCII enviado a MOS *<BR>Byte superior: valor ASCII sin procesar del último evento de tecla |
| 0x0251 | | X | | Código de tecla virtual FabGL |
| 0x0252 | | X | | Indicador de tecla pulsada (1) o suelta (0) |
| 0x0253 | | X | | Byte de modificadores de tecla (Shift, Ctrl, Alt, etc.) |
| 0x0254 | | X | | Estado de la tecla CTRL (1 = pulsada, 0 = no pulsada) |
| 0x0255 | | X | | Estado de la tecla SHIFT (1 = pulsada, 0 = no pulsada) |
| 0x0256 | | X | | Estado de la tecla ALT IZQUIERDA (1 = pulsada, 0 = no pulsada) |
| 0x0257 | | X | | Estado de la tecla ALT DERECHA (1 = pulsada, 0 = no pulsada) |
| 0x0258 | | X | | Estado de la tecla BLOQ MAYÚS (1 = pulsada, 0 = no pulsada) |
| 0x0259 | | X | | Estado de la tecla Bloq Num (1 = pulsada, 0 = no pulsada) |
| 0x025A | | X | | Estado de la tecla Bloq Despl (1 = pulsada, 0=sin pulsar) |
| 0x025B | | X | | Estado de la tecla GUI (1=pulsada, 0=sin pulsar) |
| 0x025C | | X | | Valor del código de escaneo de tecla PS/2 sin procesar, bytes 1 y 2 |
| 0x025D | | X | | Bytes 3 y 4 del código de escaneo |
| 0x025E | | X | | Bytes 5 y 6 del código de escaneo |
| 0x025F | | X | | Bytes 7 y 8 del código de escaneo |

\* El VDP del Agon realiza algunos ajustes menores en el valor del código de tecla que envía a MOS; establece valores específicos para las cuatro teclas de flecha, además de las teclas Tab y Retroceso.  El valor sin procesar, antes de que se realizaran estos ajustes, está disponible en el byte superior de esta variable. Es posible leer por separado los dos bytes almacenados en esta variable utilizando el comando [read VDP variable](./Buffered-Commands-API.md#command-48).  Si se solicita la variable como un valor de 8 bits en orden big-endian, se leerá el byte superior que contiene el valor sin procesar. Si se lee como un valor de 8 bits en orden little-endian, se devolverá el byte inferior que contiene el valor ajustado.

### Byte de sondeo general

En VDP 2.15 se añadió la compatibilidad con la variable del byte de sondeo general.

| ID de variable | Valor | Solo lectura | Borrable | Descripción |
| ------- | ----- | --- | --- | ----------- |
| 0x0280 | 0-255 | | X | Byte de sondeo general. Será el último byte recibido con el [comando de sondeo general](./System-Commands.md#vdu-23-0-80), y/o el devuelto a MOS en el paquete de respuesta del protocolo VDP correspondiente |

En la mayoría de los casos, configurar esta variable no tendrá ningún efecto.  Sin embargo, un [gestor de eventos de devolución de llamada](./Buffered-Commands-API.md#command-80) que esté a la espera del evento `0x100` verá esta variable como el valor recibido como parte del comando de sondeo general y podrá modificar dicho valor antes de que se reenvíe a MOS.  Esto significa, en principio, que un programador ingenioso podría utilizar el comando «sondeo general» como una forma de enviar datos desde el VDP a MOS, un byte cada vez...

### Ajustes/banderas de mejora del sistema gráfico {#graphics-settings}

| ID de variable | Valor | Solo lectura | Borrable | Descripción |
| ------- | ----- | --- | --- | ----------- |
| 0x0300 | 0 (cualquiera) | | X | Indicador del motor de mosaicos (habilita los comandos de capas, disponible a partir de VDP 2.11.0) |
| 0x0310 | 0 (cualquiera) | | X | Indicador que habilita las características de cobre |

### Ajustes de control del sistema de mapas de bits/sprites {#bitmap-sprite-settings}

| ID de variable | Valor | Solo lectura | Borrable | Descripción |
| ------- | ----- | --- | --- | ----------- |
| 0x0400 | 0 (cualquiera) | | X | Indicador de preferencia por sprites de hardware. Cuando está activada, todos los sprites se configurarán como sprites de hardware tras llamar a la API «Reset sprites», siempre que también se haya activado el indicador de prueba «Habilitar sprites de hardware» |

### Variables de último valor {#response-vars}

La compatibilidad con estas variables se añadió en la versión 2.15 del VDP.

Las variables de este rango se utilizan para almacenar los valores recientes relacionados con un comando o evento que haya tenido lugar en el VDP.  Esto permite ver las respuestas o los resultados de los comandos VDU que, de otro modo, podrían no estar disponibles como [variables VDU](#vdu-variables).  En este momento, los siguientes comandos provocarán la actualización de estas variables:

* [Obtener el valor de un carácter en pantalla utilizando coordenadas de texto](./System-Commands.md#vdu-23-0-83)
* [Obtener el valor de un carácter en pantalla utilizando coordenadas gráficas](./System-Commands.md#vdu-23-0-93)
* [Obtener el color de un píxel en una coordenada gráfica](./System-Commands.md#vdu-23-0-84)
* [Leer una entrada de la paleta de colores](./System-Commands.md#vdu-23-0-94)
* [Modificar una entrada de la paleta de colores](./VDU-Commands.md#vdu-19)
* [Restablecer la paleta](./VDU-Commands.md#vdu-20)

Cuando cualquiera de estos comandos se ejecute correctamente, se actualizarán las variables correspondientes que se describen a continuación.  A excepción de los comandos para [modificar una entrada de la paleta de colores](./VDU-Commands.md#vdu-19) y [reiniciar la paleta](./VDU-Commands.md#vdu-20), el resto también enviará un paquete de datos del protocolo VDP de vuelta a MOS con los datos de respuesta.  Puedes evitar que se envíe el paquete de datos del protocolo VDP [cambiando temporalmente el flujo de salida](./Buffered-Commands-API.md#command-4) a `65535` y, a continuación, restableciéndolo al flujo original volviéndolo a configurar en `0` (el flujo predeterminado).  Esto impedirá que el VDP envíe el paquete de datos, pero las variables seguirán estando establecidas.

| ID de variable | Valor | Solo lectura | Borrable | Descripción |
| ------- | ----- | --- | --- | ----------- |
| 0x0500 | 0-255 | | X | Valor del último carácter leído {#last-char} |
| 0x0510 | 0-255 | | X | Último valor del color rojo {#last-colour} |
| 0x0511 | 0-255 | | X | Último valor del color verde |
| 0x0512 | 0-255 | | X | Último valor del azul del color |
| 0x0513 | 0-63 | | X | Último valor lógico del color (es el índice de la paleta) |
| 0x0514 | 0-63 | | X | Valor físico del último color (equivalente RGB222 de las variables 0x0510-0x0512) |
| 0x0515 | | | X | Coordenada X del último color (coordenadas gráficas) |
| 0x0516 | | | X | Coordenada Y del último color (coordenadas gráficas) |

En el caso del comando para [leer una entrada de la paleta de colores](./System-Commands.md#vdu-23-0-94), la paleta ya se puede leer a partir de [las variables VDU](#palette-entries), pero eso solo te proporcionará el valor físico del color de una entrada de la paleta.  El comando también puede leer los colores de primer plano y de fondo del texto y los gráficos seleccionados actualmente, que de otro modo solo están disponibles como sus [valores de color lógicos](#logical-col).

Los cambios en la paleta desde [`VDU 19`](./VDU-Commands.md#vdu-19) o [`VDU 20`](./VDU-Commands.md#vdu-20) actualizarán las últimas variables de color y también ejecutarán cualquier [callback](./Buffered-Commands-API.md#command-80) que esté a la espera de un evento de «cambio de paleta».  En caso de reinicio de la paleta, los valores de las últimas variables de color para el rojo, el verde y el azul se establecerán todos en 0, y los valores de color lógicos y físicos se establecerán en 255.  Dado que esos no son valores válidos para los colores lógicos ni físicos, esto puede utilizarse para detectar un reinicio de la paleta.

Los comandos que lean o establezcan entradas de la paleta fijarán las variables de coordenadas X e Y del último color en 32768.

Establecer una entrada de la paleta cambiando directamente la variable [VDU](#palette-entries) correspondiente hará que la paleta se actualice correctamente, pero no actualizará las variables de color de la última imagen ni provocará un evento de cambio de paleta.

### Mapa de teclado {#key-map}

Las variables a partir del ID `0x0800`, hasta un total de 259 variables, contienen un mapa de valores relacionados con el teclado.  El índice dentro de este rango es el valor del código de tecla virtual de FabGL.  Cabe señalar que este _no_ es el valor ASCII de una tecla.

Dentro de este rango, el byte inferior de la variable es un valor booleano que indicará si esa tecla virtual está pulsada (1) o no (0). El byte superior proporciona el equivalente ASCII actual del código de tecla virtual, si procede.  Este valor puede verse modificado al pulsar una tecla modificadora, como la tecla Ctrl.  Los códigos de tecla que no tienen un equivalente ASCII, como las teclas modificadoras, las teclas de función o las teclas que no están asignadas en la distribución de teclado seleccionada actualmente, tendrán el byte superior establecido en 0.

Todos los valores de este rango son de solo lectura.


## Variables VDU

Las variables VDU están numeradas en el rango &1000-&1FFF y se utilizan para mostrar información sobre el estado actual del sistema gráfico.  Esto incluye tanto información sobre el modo de pantalla actual como sobre el estado del contexto actual.

El conjunto de variables se basa vagamente en las variables VDU disponibles en el sistema operativo RISC OS de Acorn y, cuando procede, se numeran de la misma forma. El VDP de Agon incluye numerosas ampliaciones para incorporar información adicional específica de la plataforma Agon.

En general, la mayoría de las variables de este rango son específicas del [contexto gráfico] seleccionado actualmente](./Context-Management-API.md).  Esto significa que, cuando se cambia el contexto, los valores de estas variables pueden variar.  Dentro de este rango hay algunas variables específicas del modo de pantalla actual que no cambian cuando se modifica el contexto, además de variables que se derivan tanto del contexto actual como del modo de pantalla, como el número de columnas y filas de texto; en general, estas variables son de solo lectura.

Parte de la información es específica del modo de pantalla actual y no cambiará si se modifica el contexto.  Esto incluye la anchura y la altura de la pantalla, el número de bancos de pantalla y el número máximo de colores lógicos para el modo de pantalla actual, así como la definición de la paleta gráfica.  Parte de la información se deriva tanto del contexto actual como del modo de pantalla, como el número de columnas y filas de texto.

Todas las variables de este rango están reservadas para su uso por parte del sistema VDU.  Los valores que no se reconozcan no se almacenarán y no podrán leerse.

Las variables de indicador utilizan el valor 0 para indicar que están desactivadas y el 1 para indicar que están activadas. Establecer un indicador en cualquier valor distinto de cero se considera equivalente a establecerlo en 1.

Algunas variables proporcionan coordenadas.  En el caso de las variables marcadas como «coordenadas de pantalla», el origen se encuentra en la esquina superior izquierda de la pantalla y la ubicación se mide en píxeles.  En el caso de las variables marcadas como «coordenadas de caracteres», el origen se encuentra en la esquina superior izquierda de la pantalla y la ubicación se mide en caracteres.  Las variables que aparecen como «coordenadas del sistema operativo» reflejarán el sistema de coordenadas seleccionado actualmente, tal y como se define en la variable &1057.  Cuando se selecciona el sistema de coordenadas predeterminado, el origen se encuentra en la esquina inferior izquierda de la pantalla y la posición se mide en unidades del sistema operativo, donde la pantalla se define como 0-1279 para X y 0-1023 para Y.

| ID de variable | Valor | Solo lectura | Borrable | Descripción |
| ------- | ----- | --- | --- | ----------- |
| 0x1001 | | X | | Columnas de texto de la pantalla - (caracteres) |
| 0x1002 | | X | | Filas de texto de la pantalla - (caracteres) |
| 0x1003 | 1/3/15/63 | X | | Número máximo de colores lógicos para el modo de pantalla actual |
| 0x100B | | X | | Ancho de la pantalla en píxeles - 1 |
| 0x100C | | X | | Altura de la pantalla en píxeles - 1 |
| 0x100D | 1/2 | X | | Número de bancos de pantalla (1 para modos de buffer único, 2 para modo de doble buffer) |
| 0x1017 | 0-255 | | | Grosor actual de la línea (píxeles) |
| 0x1018 | | | | Cursor de texto, posición X absoluta (caracteres) |
| 0x1019 | | | | Cursor de texto, posición X absoluta (caracteres) |
| 0x1020 | | | | Palabra baja del contador de fotogramas (el contador de fotogramas es un valor de 32 bits) |
| 0x1021 | | | | Palabra alta del contador de fotogramas |
| 0x1022 | | | | Número de fotogramas de pausa en un salto de línea cuando se mantiene pulsada la tecla «Ctrl» * |
| 0x1023 | | | | Número actual de fotogramas en espera * |
| 0x1055 | | X | | Número del modo de pantalla actual |
| 0x1056 | 0/1 | | | Indicador de modos heredados |
| 0x1057 | 0/1 | | | Sistema de coordenadas (0 = coordenadas de pantalla/píxel, 1 = lógicas/SO (por defecto)) |
| 0x1058 | 0/1/2*/3* | | | Indicador de modo paginado (0 = desactivado, 1 = activado, 2 = desactivado, pero el modo paginado temporal está activado *, 3 = activado y el modo paginado temporal está activado *) |
| 0x1059 | | | | Recuento de filas del contexto del modo paginado * |
| 0x1066 | 0-255 | | | Bandera de comportamiento del cursor, tal y como se configura mediante [VDU 23,16,configuración,máscara](./VDU-Commands.md#cursor-behaviour) |
| 0x1067 | 0/1 | | | Visibilidad del cursor de texto |
| 0x1068 | | | | Columna inicial horizontal del bloque del cursor de texto |
| 0x1069 | | | | Columna final horizontal del bloque del cursor de texto |
| 0x106A | 0-31 | | | Fila inicial vertical del bloque del cursor de texto |
| 0x106B | | | | Fila de fin vertical del bloque del cursor de texto |
| 0x106C | 0-3 | | | Aspecto del cursor de texto, solo escritura (0 = fijo, 1 = apagado, 2 = parpadeo rápido, 3 = parpadeo lento) |
| 0x1070 | | X | | Tipo de cursor activo (0 = cursor de texto, 1 = cursor gráfico) |
| 0x1080 | | | | Ventana gráfica, columna izquierda, coordenadas de pantalla |
| 0x1081 | | | | Ventana gráfica, fila inferior, coordenadas de pantalla |
| 0x1082 | | | | Ventana gráfica, columna derecha, coordenadas de pantalla |
| 0x1083 | | | | Ventana gráfica, fila superior, coordenadas de pantalla |
| 0x1084 | | | | Ventana de texto, columna izquierda, coordenadas de carácter |
| 0x1085 | | | | Ventana de texto, fila inferior, coordenadas de carácter |
| 0x1086 | | | | Ventana de texto, columna derecha, coordenadas de carácter |
| 0x1087 | | | | Ventana de texto, fila superior, coordenadas de carácter |
| 0x1088 | | | | Origen de gráficos, X, coordenadas del sistema operativo |
| 0x1089 | | | | Origen de gráficos, Y, coordenadas del sistema operativo |
| 0x108A | | | | Cursor de gráficos, X, coordenadas del sistema operativo |
| 0x108B | | | | Cursor gráfico, Y, coordenadas del sistema operativo |
| 0x108C | | | | Cursor gráfico más antiguo, X, coordenadas de pantalla |
| 0x108D | | | | Cursor gráfico más antiguo, Y, coordenadas de pantalla |
| 0x108E | | | | Cursor gráfico anterior, X, coordenadas de pantalla |
| 0x108F | | | | Cursor gráfico anterior, Y, coordenadas de pantalla |
| 0x1090 | | | | Cursor gráfico, X, coordenadas de pantalla |
| 0x1091 | | | | Cursor gráfico, Y, coordenadas de pantalla |
| 0x1097 | 0-7 | | | Acción GCOL para el color de primer plano |
| 0x1098 | 0-7 | | | Acción GCOL para el color de fondo |
| 0x1099 | 0-63 | | | Color de primer plano (lógico) de los gráficos {#logical-col} |
| 0x109A | 0-63 | | | Color de fondo de los gráficos (lógico) |
| 0x109B | 0-63 | | | Color de primer plano del texto (lógico) |
| 0x109C | 0-63 | | | Color de fondo del texto (lógico) |
| 0x10A1 | | X | | Número máximo de modo (sin doble buffer) |
| 0x10A2 | | X | | Tamaño de fuente X, cursor gráfico |
| 0x10A3 | | X | | Tamaño de fuente Y, cursor gráfico |
| 0x10A4 | | X | | Espaciado de fuente X, cursor gráfico |
| 0x10A5 | | X | | Espaciado de fuente Y, cursor gráfico |
| 0x10A7 | | X | | Tamaño de fuente X, cursor de texto |
| 0x10A8 | | X | | Tamaño de fuente Y, cursor de texto |
| 0x10A9 | | X | | Espaciado de fuente X, cursor de texto |
| 0x10AA | | X | | Espaciado de fuente Y, cursor de texto |
| 0x10F2 | | | | Longitud del patrón de línea punteada |
| 0x10F3 | | | | Patrón de línea, bytes 0-1 |
| 0x10F4 | | | | Patrón de línea, bytes 2-3 |
| 0x10F5 | | | | Patrón de línea, bytes 4-5 |
| 0x10F6 | | | | Patrón de línea, bytes 6-7 |
| 0x1100 | | | | Ancho de la ventana de texto en caracteres |
| 0x1101 | | | | Altura de la ventana de texto en caracteres |
| 0x1118 | | | | Posición X del cursor de texto dentro de la ventana de texto |
| 0x1119 | | | | Posición Y del cursor de texto dentro de la ventana de texto |
| 0x111A | | | | Posición X del cursor de texto en coordenadas de pantalla |
| 0x111B | | | | Posición Y del cursor de texto en coordenadas de pantalla |
| 0x1200-0x123F | 0-63 | | | Entradas de la paleta.  Asigna los colores lógicos a los colores físicos de la pantalla. Las entradas utilizadas dependerán del número de colores del modo de pantalla actual {#palette-entries} |
| 0x1300-0x13FF | | | | Asignación de caracteres a mapas de bits.  El valor es un identificador de mapa de bits de 16 bits, o 65535 si el carácter no está asignado.  Véase [`VDU 23, 0, &92, char, bitmapId;`](./System-Commands.md#vdu-23-0-92) |
| 0x1400 | | | | ID del mapa de bits seleccionado actualmente (ID de mapa de bits de 16 bits) |
| 0x1401 | | X | | Número de mapas de bits utilizados |
| 0x1402 | | | | ID de transformación del mapa de bits actual. Debe establecerse en un ID de buffer que contenga una transformación afín válida. Para cambiar este valor, debe activarse la bandera de transformaciones afines |
| 0x1410 | 0-255 | | | ID del sprite actual |
| 0x1411 | | X | | Número de sprites activos (no necesariamente visibles) |
| 0x1440 | | | | ID del cursor del ratón ** |
| 0x1441 | 0/1 | | | Ratón habilitado.  El ratón solo se puede habilitar si hay un ratón conectado físicamente al puerto PS/2 de tu Agon ** |
| 0x1442 | | | | Posición X del cursor del ratón en coordenadas de pantalla ** |
| 0x1443 | | | | Posición Y del cursor del ratón en coordenadas de pantalla ** |
| 0x1444 | 0-7 | X | | Estado de los botones del cursor del ratón. El bit 0 indica que el botón izquierdo está pulsado, el bit 1 que el derecho y el bit 2 que el central ** |
| 0x1445 | | X | | Delta de la rueda del ratón ** |
| 0x1446 | | | | Frecuencia de muestreo del ratón ** |
| 0x1447 | | | | Resolución del ratón ** |
| 0x1448 | | | | Escala del ratón ** |
| 0x1449 | | | | Aceleración del ratón ** |
| 0x144A | | | | Aceleración de la rueda del ratón ** |

\* La compatibilidad con estas variables se añadió en la versión 2.14.0 de VDP<BR>
\** A partir de la versión 2.15.0 del VDP, las variables del cursor del ratón de este rango han quedado obsoletas; se recomienda utilizar las variables equivalentes del sistema del ratón [mouse system variables](#mouse-vars)]. En versiones anteriores del VDP, la configuración del ID del cursor del ratón solo funcionaba si el ratón estaba activado<BR>
