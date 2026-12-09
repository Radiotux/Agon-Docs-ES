# ¿Qué es la API de MOS?

Las aplicaciones externas pueden utilizar la API de MOS para acceder a las funciones de MOS.

Ten en cuenta que esta documentación utiliza el lenguaje ensamblador en los ejemplos, en un formato compatible con el ensamblador Zilog ZDS II. La sintaxis del ensamblador utilizada en BBC BASIC es similar, pero no idéntica. Además, tendrás que utilizar la nueva versión ADL de BBC BASIC para poder usar el nuevo modo ADL del eZ80 y el conjunto de instrucciones ampliado.

Esta documentación no pretende ser un tutorial sobre el ensamblador eZ80, sino una referencia para aquellos que ya estén familiarizados con el conjunto de instrucciones del eZ80 o del Z80 y deseen utilizar las API de MOS en sus programas.

## Uso desde el ensamblador Z80 {#rst}

Hay cuatro instrucciones RST para acceder a la funcionalidad MOS desde Z80.

- `RST 00h`: Reinicia el eZ80
- `RST 08h`: Ejecuta un comando MOS
- `RST 10h`: Envía un único carácter al VDP
- `RST 18h`: Envía un flujo de caracteres al VDP (MOS 1.03 o superior)
- `RST 38h`: Genera un informe de fallo (MOS 2.3.0 o superior)

Además, si utilizas el ensamblador Zilog ZDS II, quizá te interese incluir el archivo `mos_api.inc` en tu proyecto. La última versión de Agon Platform (antes conocida como Console8) se encuentra en la carpeta [src](https://github.com/AgonPlatform/agon-mos/tree/main/src) del proyecto [Agon-mos](https://github.com/AgonPlatform/agon-mos).  Las versiones originales de Quark de este archivo se encuentran en la carpeta [src](https://github.com/breakintoprogram/agon-./tree/main/src) del proyecto [Agon-mos](https://github.com/breakintoprogram/agon-mos).

Nota:

- El uso del código de operación `RST.LIS` en un ensamblador eZ80 garantizará que se llamen las instrucciones MOS `RST`, independientemente del modo de direccionamiento actual del eZ80
    - Los controladores RST de Agon MOS están escritos partiendo de la base de que se han llamado mediante `RST.LIS`
    - Por lo tanto, los programas escritos para ejecutarse en modo Z80, utilizando únicamente códigos de operación Z80 básicos, tendrían que configurar sus propios controladores RST para llamar a MOS mediante `RST.LIS`
- En esta documentación se utiliza generalmente el término `RST` en lugar de `RST.LIS` por simplicidad
- En el archivo `mos_api.inc` encontrarás:
    - EQUs para todos los comandos de MOS, estructuras de datos y [variables de estado del sistema (sysvars)](#sysvars)
    - Una lista incompleta de variables de control del VDP. Para obtener una lista completa, consulta la [documentación de VDP](../VDP.md)
    - Una lista completa de las API de FatFS; sin embargo, cabe señalar que muchas de ellas no están implementadas en versiones de MOS anteriores a la 3.0

A continuación se ofrece más información sobre los controladores `RST` proporcionados por MOS:

### `RST 08h`: Ejecutar un comando MOS

Parámetros:

- `A`: Número del comando MOS que se va a ejecutar

Nota:

- Existe una macro en `mos_api.inc` con EQUs para todos los comandos MOS
- Es posible que se requieran otrospueden ser necesarios otros parámetros dependientes de los comandos MOS

Macro:

```
;
; Macro for calling the API
; Parameters:
; - `F`unction: One of the function numbers listed above
;
MOSCALL:	MACRO	function
			LD	A, function
			RST.LIS	08h
			ENDMACRO
```

Ejemplo:

```
; OSRDCH: Read a character in from the ESP32 keyboard handler
;
OSRDCH:	MOSCALL	mos_getkey
		OR	A
		JR	Z, OSRDCH		; Loop until key is pressed
		RET
```

### `RST 10h`: Mostrar un único carácter en el VDP

Parámetros:

- `A`: Carácter que se va a mostrar

Ejemplo:

```
; OSWRCH: Write a character out to the ESP32 VDU handler via the MOS
; A: Character to write
;
OSWRCH:	RST.LIS	10h			; This calls a RST in the eZ80 address space
		RET
```

### `RST 18h`: Envía un flujo de caracteres al VDP (MOS 1.03 o superior)

Parámetros:

- `HL(U)`: Dirección del flujo de datos (16 bits para el modo Z80, 24 bits para el modo ADL)
- `BC`: Longitud del flujo (o 0 si el flujo está delimitado)
- `A`: Delimitador del flujo (si `BC`=0)

Devuelve:

- `A`: Último carácter mostrado (modo de longitud) O delimitador (modo de delimitador)
- `BC`: 0
- `HL(U)`: Dirección del último carácter mostrado + 1 (modo de longitud) O ubicación del delimitador (modo de delimitador)
- `E`: Valor de `A` al introducir el comando

Ejemplo:

```
; Write a stream of characters to the VDP
; HLU: Address of buffer containing data - if in 16-bit segment, U will be replaced by MB
;  BC: Number of characters to write out, or 0 if the data is delimited
;   A: End of data delimiter, i.e. 0 for C strings
;
		LD	HL, text		; Address of text
		LD	BC, 0			; Set to 0, so length ignored...
		LD	A, 0			; Use character in A as delimiter
		RST.LIS	18h			; This calls a RST in the eZ80 address space
		RET
;
text:	DB	"Hello World", 0
```

### `RST 38h`: Muestra un informe de fallo (MOS 2.3.0 o superior)

Este comando mostrará un informe de fallo en pantalla. Este informe mostrará el estado actual del procesador y la parte superior de la pila (stack). Esto puede resultar útil para la depuración.

Este comando funciona en combinación con el hecho de que, a partir de MOS 2.3.0, al iniciarse el sistema, la memoria se restablece para que contenga `0xFF` bytes en cada ubicación, lo que equivale a una instrucción `RST 38h`.  Esto significa que, en muchos fallos del sistema, la ejecución terminará en la instrucción `RST 38h`, y se mostrará un informe de fallo en pantalla.


## La API de MOS

Las llamadas a la API de MOS pueden ejecutarse desde un segmento clásico de 64K del Z80 o mientras el eZ80 se ejecuta en modo ADL de 24 bits. En el modo clásico, los registros de 16 bits se pasan como punteros a los comandos MOS; estos se amplían automáticamente a 24 bits añadiendo el registro MB a los bits 16 a 23 del registro. Cuando se ejecuta en modo ADL, se pasa un registro de 24 bits, pero MB debe establecerse en `0`.

Muchas, aunque no todas, de las llamadas a la API de MOS devolverán un [código de estado](#status-codes) en el registro `A`.  Este código de estado indicará si la operación se ha realizado con éxito o ha fallado.  Si la operación se ha realizado con éxito, el código de estado será `0`.  Si la operación ha fallado, el código de estado será distinto de cero, e indicará la naturaleza del fallo.  Algunas llamadas a la API, como las relacionadas con las comunicaciones I2C o las comparaciones de cadenas, utilizan conjuntos diferentes de códigos de estado, que se documentan en la descripción de la llamada a la API.

Las API disponibles en MOS han cambiado con el tiempo, y algunas de las descritas solo están disponibles en versiones posteriores de MOS.  Si intentas llamar a una API que no esté disponible en la versión de MOS que estés utilizando, la API devolverá el valor de estado `23` en el registro `A` para indicar que no es compatible.  Ten en cuenta que MOS 2.1.0 y versiones anteriores, incluida Quark MOS 1.04, admiten la detección de llamadas a API desconocidas o no compatibles y producirán resultados inesperados si intentas llamar a una API que no sea compatible.  Se trata de un problema conocido en estas versiones de MOS, por lo que se recomienda actualizar a una versión posterior de MOS si estás utilizando alguna de ellas.

### Consejos sobre la gestión de archivos

A partir de MOS 3.0, todas las llamadas a la API de MOS que acepten cualquier tipo de cadena de ruta de archivo como parámetro, ya sea para un nombre de archivo o un directorio, admitirán el uso de [variables del sistema](./System-Variables.md) y [rutas de archivo personalizadas](./System-Variables.md#path-variables) dentro de la cadena.  Estas se gestionarán automáticamente en las llamadas a la API nativa de gestión de archivos de MOS. Esto permite una gestión de archivos más flexible y potente en sus aplicaciones.

Tenga en cuenta que las llamadas a la API de FatFS (cuyos nombres comienzan con el prefijo `ffs_`) _no_ admiten este comportamiento y solo funcionarán con rutas de archivo completamente resueltas.  Existe una API para [resolver la ruta](#0x38-mos_resolvepath) que puede utilizarse para convertir una ruta con variables del sistema en una ruta adecuada para su uso con las API de FatFS.

En general, para leer y/o escribir archivos, se recomienda utilizar las API de archivos MOS, ya que estas gestionan automáticamente las variables del sistema y las rutas de los archivos. Las API de archivos MOS utilizan un «identificador de archivo» para hacer referencia a un archivo abierto, mientras que las API de FatFS esperan un puntero a una estructura `FIL`.  Se puede obtener una estructura `FIL` para un identificador de archivo MOS utilizando la [`mos_getfil` API](#0x19-mos_getfil).  Esto te permitirá utilizar las API de FatFS directamente si lo necesitas, pero en la mayoría de los casos se recomienda utilizar las API de archivos MOS.  Está previsto que las futuras versiones de MOS (a partir de la 3.0) admitan el uso de las API de archivos MOS para abrir flujos de datos distintos de los archivos, como el UART serie, los dispositivos I2C y la conexión VDP.  Esto te permitirá utilizar las mismas API para leer y escribir datos en todos los flujos de datos.

### Nota sobre las «variables del sistema»

Ten en cuenta que las [variables del sistema](./System-Variables.md) de MOS 3.0 son una característica distinta y diferente de la [información del estado del sistema (sysvars)](#sysvars).  Es posible que algunos códigos y documentos antiguos utilicen el término «variables del sistema» para referirse a las sysvars.

### API que utilizan valores de 32 bits

A partir de MOS 3.0, la norma para las API que requieren o devuelven un valor de 32 bits es pasar un puntero al valor en un registro.  Se debe tener cuidado para garantizar que el puntero apunte a un bloque válido de memoria de 4 bytes.  Hay dos API antiguas que se remontan a MOS 1.03, concretamente [`mos_flseek`](#0x1c-mos_flseek) y [`ffs_flseek`](#0x84-ffs_flseek), que utilizaban un enfoque diferente y devuelven un 32distribuido en dos registros, con los 24 bits inferiores en un registro y el byte superior en otro registro.  Dado que esto no resulta compatible con el código Z80, MOS 3.0 ha añadido nuevas API equivalentes que utilizan el nuevo enfoque de puntero de 32 bits.  Las API antiguas siguen estando disponibles para garantizar la compatibilidad con versiones anteriores, pero se recomienda utilizar las nuevas API siempre que sea posible.

### API y módulos de Core MOS

Es posible que una futura versión de MOS admita el uso de [módulos](./Modules.md) para ampliar la funcionalidad del sistema.  Esto podría incluir la incorporación de nuevas API, comandos y funciones.

Cuando esto ocurra, se introducirá el concepto de «MOS básico». El MOS básico será el conjunto de API, comandos y funciones cuya disponibilidad esté garantizada para todos los programas.  

Aún no se ha determinado el conjunto exacto de API y comandos que compondrán el MOS básico, pero, para garantizar la compatibilidad con los programas existentes, incluirá sin duda todos los comandos y API que estaban disponibles en MOS 2.3 y versiones anteriores. Se espera que muchas de las API añadidas en MOS 3.0 también se incluyan en Core MOS, aunque esto no está garantizado.

Las funcionalidades proporcionadas por los módulos solo estarán disponibles para los programas que sean «seguros para módulos» o «compatibles con módulos».  En la documentación de [MOS Modules](./Modules.md)] se proporcionarán indicaciones sobre cómo garantizar que tu programa sea «seguro para módulos» o «compatible con módulos».


## Llamadas a la API de MOS

Se admiten los siguientes comandos MOS:

### `0x00`: mos_getkey

Lee una pulsación de tecla del VDP

Parámetros: Ninguno

Devuelve:

- `A`: El código de tecla del carácter pulsado

Nota: Se trata de una función bloqueante. Esta rutina esperará y solo devolverá un resultado una vez que se haya pulsado una tecla.

### `0x01`: mos_load

Carga un archivo desde la tarjeta SD

Parámetros:

- `HL(U)`: Dirección del nombre de archivo (terminada en cero)
- `DE(U)`: Dirección en la que se va a cargar
- `BC(U)`: Tamaño máximo permitido (bytes)

Conserva: `HL(U)`, `DE(U)`, `BC(U)`

Devuelve:

- `A`: Código de estado
- `F`: Se restablece el carry si no hay espacio para el archivo; en caso contrario, se activa

### `0x02`: mos_save

Guardar un archivo en la tarjeta SD

Parámetros:

- `HL(U)`: Dirección del nombre del archivo (terminada en cero)
- `DE(U)`: Dirección desde la que guardar
- `BC(U)`: Número de bytes que se van a guardar

Conserva: `HL(U)`, `DE(U)`, `BC(U)`

Devuelve:

- `A`: Código de estado
- `F`: Acumulador activado

### `0x03`: mos_cd

Cambia el directorio actual en la tarjeta SD

Parámetros:

- `HL(U)`: Dirección de la ruta del directorio (terminada en cero)

Conserva: `HL(U)`

Devuelve:

- `A`: Código de estado

### `0x04`: mos_dir

Muestra en pantalla el contenido de la carpeta de la tarjeta SD.

Se trata de un sencillo comando de listado de directorios que muestra en pantalla el contenido del directorio actual.  Las aplicaciones pueden acceder a funciones más avanzadas de listado de directorios a través de la [API de comandos FatFS](#fatfs-commands).

Parámetros:

- `HL(U)`: Dirección de la ruta del directorio (terminada en cero)

Conserva: `HL(U)`

Devuelve:

- `A`: Código de estado

### `0x05`: mos_del

Elimina un archivo o una carpeta de la tarjeta SD

Parámetros:

- `HL(U)`: Dirección de la ruta del archivo (terminada en cero)

Conserva: `HL(U)`

Devuelve:

- `A`: Código de estado

### `0x06`: mos_ren

Renombrar un archivo en la tarjeta SD

Parámetros:

- `HL(U)`: Dirección de la cadena de la ruta del archivo de origen (terminada en cero)
- `DE(U)`: Dirección de la cadena de la ruta del archivo de destino (terminada en cero)

Conserva: `HL(U)`, `DE(U)`

Devuelve:

- `A`: Código de estado

A partir de MOS 3.0, la API `mos_ren` admite el uso de comodines en el nombre final de la ruta del archivo de origen.  Esto permite renombrar varios archivos a la vez.  En este caso, la ruta de destino debe apuntar a un directorio.  Las rutas de destino no pueden incluir comodines.

### `0x07`: mos_mkdir

Crea una carpeta en la tarjeta SD

Parámetros:

- `HL(U)`: Dirección de la ruta (terminada en cero)

Conserva: `HL(U)`

Devuelve:

- `A`: Código de estado

### `0x08`: mos_sysvars

Obtiene un puntero a las [variables de estado del sistema](#sysvars)

Nota: dado que esto devuelve un puntero en `IXU` y, por lo tanto, resulta difícil de utilizar desde código C, a partir de MOS 3.0 existe una forma alternativa de acceder a la dirección de las variables de sistema a través de una función C disponible en la API [`mos_getfunction`](#0x50-mos_getfunction).

Parámetros: Ninguno

Devuelve:

- `IXU`: Puntero al área de SysVars de MOS (siempre es de 24 bits)## `0x09`: mos_editline

Activa el editor de líneas

Parámetros:

- `HL(U)`: Dirección del buffer
- `BC(U)`: Longitud del buffer
- `E`: Banderas para controlar el comportamiento del editor

Conserva: `HL(U)`, `BC(U)`, `DE(U)`

Devuelve:

- `A`: Tecla utilizada para salir del bucle de entrada (CR=13, ESC=27)

Las banderas de comportamiento del editor son las siguientes:

| Bit | Descripción |
| --- | ----------- |
| 0   | Cuando está activado, el buffer se borrará antes de su uso |
| 1   | Cuando está activado, se habilita la autocompletación con la tecla Tab para los comandos y archivos de MOS * |
| 2   | Cuando está activado, las teclas de acceso rápido quedan _desactivadas_ * |
| 3   | Cuando está activado, el historial de entrada queda _desactivado_ * |
| 4-7 | Reservado para uso futuro (para garantizar la compatibilidad futura, asegúrate de que estén establecidos en cero) |

\* La compatibilidad con los indicadores de control del editor se añadió en MOS 2.2.0.  Antes de esta versión, los únicos valores documentados para `E` eran 0 y 1, para indicar si se debía borrar el buffer.

### `0x0A`: mos_fopen

Obtener un identificador de archivo

Parámetros:

- `HL(U)`: Dirección del nombre de archivo (terminada en cero)
- `C`: Modo de apertura del archivo

Conserva: `HL(U)`, `BC(U)`, `DE(U)`, `IX(U)`, `IY(U)`

Devuelve:

- `A`: identificador del archivo, o 0 si no se ha podido abrir

Ten en cuenta que, aunque siempre se ha documentado que esta API requiere una cadena terminada en ceropara el nombre de archivo, en realidad esto no era _estrictamente_ cierto.  De hecho, interpretaba cualquier carácter de control (0-31) como carácter de terminación.  MOS 3.0.0 cambió este comportamiento para que fuera una cadena estrictamente terminada en cero, pero se descubrió que varias palabras clave de BBC BASIC (`OPENIN`, `OPENOUT` y `OPENUP`) no funcionaban porque enviaban un retorno de carro (13) como carácter de terminación.  En MOS 3.0.1 se ha modificado para volver a admitir la terminación con caracteres de control, lo que soluciona el problema de compatibilidad con BBC BASIC.  No obstante, se recomienda encarecidamente utilizar cadenas terminadas en cero en el código, ya que confiar en la terminación con caracteres de control puede provocar otros problemas.

#### Modos de apertura de archivos 

El modo es un número que indica las reglas sobre cómo se abrirá el archivo.  Hay varios modos disponibles, y estos valores se pueden combinar mediante una operación OR bit a bit.  Los valores admitidos se heredan de FatFS y son los siguientes:

| Modo | Constante FatFS | Descripción |
| ---- | -------------- | ----------- |
| 0x01 | `FA_READ`  | Abrir el archivo para lectura |
| 0x02 | `FA_WRITE`  | Abrir el archivo para escritura.  Combínalo con `FA_READ` para acceso de lectura/escritura |
| 0x00 | `FA_OPEN_EXISTING`  | Abrir el archivo si existe; si no existe, fallar |
| 0x04 | `FA_CREATE_NEW`  | Crear un nuevo archivo; si ya existe, fallar |
| 0x08 | `FA_CREATE_ALWAYS`	| Crear un nuevo archivo.  Si el archivo ya existe, se truncará y se sobrescribirá |
| 0x10 | `FA_OPEN_ALWAYS`  | Abrir el archivo si existe; crearlo si no existe |
| 0x30 | `FA_OPEN_APPEND`  | Igual que `FA_OPEN_ALWAYS`, salvo que el puntero de lectura/escritura se situará al final del archivo |

Cabe señalar que el modo «abrir si existe» tiene un valor de cero.  Si se establece una de las opciones de «crear», o ambas, esto se anulará.

Nota: Si abres el archivo utilizando `mos_fopen`, debes cerrarlo utilizando `mos_fclose`, no `ffs_api_fclose`

### `0x0B`: mos_fclose

Cierra un identificador de archivo

Parámetros:

- `C`: Identificador de archivo, o 0 para cerrar todos los archivos abiertos

Conserva: `HL(U)`, `BC(U)`, `DE(U)`, `IX(U)`, `IY(U)`

Devuelve:

- `A`: Número de archivos que siguen abiertos

### `0x0C`: mos_fgetc

Obtiene un carácter de un archivo abierto

Parámetros:

- `C`: identificador del archivo

Conserva: `HL(U)`, `BC(U)`, `DE(U)`, `IX(U)`, `IY(U)`

Devuelve:

- `A`: Carácter leído
- `F`: Se establece en C si es el último carácter del archivo; en caso contrario, NC (MOS 1.04 o superior)

### `0x0D`: mos_fputc

Escribe un carácter en un archivo abierto

Parámetros:

- `C`: Identificador del archivo
- `B`: Carácter que se va a escribir

Conserva: `HL(U)`, `BC(U)`, `DE(U)`, `IX(U)`, `IY(U)`

Devuelve:

Ninguno

### `0x0E`: mos_feof

Comprueba si se ha llegado al final del archivo

Parámetros:

- `C`: identificador de archivo

Conserva: `HL(U)`, `BC(U)`, `DE(U)`, `IX(U)`, `IY(U)`

Devuelve:

- `A`: 1 si se ha llegado al final del archivo; en caso contrario, 0

### `0x0F`: mos_getError

Convierte un código de estado en un mensaje legible para el usuario.

Parámetros:

- `E`: El código de estado
- `HL(U)`: Dirección del buffer en el que se copiará el mensaje
- `BC(U)`: Tamaño del buffer

Conserva: `DE(U)`, `HL(U)`, `BC(U)`

Devuelve:

Ninguno

### `0x10`: mos_oscli

Ejecuta un comando MOS

Parámetros:

- `HL(U)`: Puntero a la cadena del comando MOS

Conserva: `HL(U)`

Devuelve:

- `A`: Código de estado

Nota: la documentación anterior de este comando era incorrecta, ya que incluía parámetros adicionales en `DE(U)` y `BC(U)`. Estos registros no se utilizan actualmente.

### `0x11`: mos_copy

Copia un archivo en la tarjeta SD

Parámetros:

- `HL(U)`: Dirección de la cadena de ruta del archivo de origen (terminada en cero)
- `DE(U)`: Dirección de la cadena de ruta del archivo de destino (terminada en cero)

Conserva: `HL(U)`, `BC(U)`, `DE(U)`, `IX(U)`, `IY(U)`

Devuelve:

- `A`: Código de estado

Nota: Requiere MOS 1.03 o superior

Ten en cuenta que esta API solo admite la copia de archivos; no admite la copia de directorios.

A partir de MOS 3.0, la API `mos_copy` admite el uso de comodines en el nombre final de la ruta del archivo de origen.  Esto te permite copiar varios archivos a la vez.  En este caso, la ruta de destino debe apuntar a un directorio.  Las rutas de destino no pueden incluir caracteres comodín.

### `0x12`: mos_getrtc

Obtiene una cadena de tiempo del RTC (requiere MOS 1.03 o superior)

Parámetros:

- `HL(U)`: Puntero a un buffer en el que copiar la cadena (de al menos 32 bytes)

Conserva: `HL(U)`

Devuelve:

- `A`: Longitud de la cadena de tiempo

### `0x13`: mos_setrtc

Configura el RTC (requiere MOS 1.03 o superior)

Parámetros:

- `HL(U)`: Puntero a un buffer de 6 bytes que contiene los datos de hora

```
+0: Year (offset from 1980, so 1989 is 9)
+1: Month (1 to 12)
+2: Day of Month (1 to 31)
+3: Hour (0 to 23)
+4: Minute (0 to 59)
+5: Second (0 to 59)
```

Conserva: `HL(U)`

Devuelve:

Ninguno

### `0x14`: mos_setintvector

Configurar un vector de interrupción (requiere MOS 1.03 o superior)

Parámetros:

- `E`: Número del vector de interrupción que se va a establecer
- `HLU`: Dirección del nuevo vector de interrupción (puntero de 24 bits)

Conserva: `HLU`, `DEU`

Devuelve:

- `HL(U)`: Dirección del vector de interrupción anterior (puntero de 24 bits)

### `0x15`: mos_uopen

Abrir el UART1 (Requiere MOS 1.03 o superior)

Para gestionar las interrupciones recibidas, deberá asignar un controlador al vector de interrupciones de UART1 (0x1A).

Nota: dado que esta API utiliza un puntero en `IX(U)` y, por lo tanto, resulta difícil de utilizar desde código C, a partir de MOS 3.0, la función subyacente que utiliza esta API está disponible a través de una función en C accesible mediante la API [`mos_getfunction`](#0x50-mos_getfunction)].

Parámetros:

- `IX(U)`: Puntero a una estructura UART

```
+0: Baud rate (24-bit, little endian)
+3: Data bits (5, 6, 7 or 8)
+4: Stop bits (1 or 2)
+5: Parity bits (0: None, 1: Odd, 3: Even)
+6: Flow control (0: None, 1: Hardware)
+7: Enabled interrupts
    - Bit 0: Set to enable received data interrupt
    - Bit 1: Set to enable transmit data interrupt
    - Bit 2: Set to enable line status change interrupt
    - Bit 3: Set to enable modem status change interrupt
    - Bit 4: Set to enable transmit complete interrupt
```

Conserva: `HL(U)`

Devuelve:

- `A`: Código de error (siempre 0)

Ten en cuenta que, antes de MOS 3.0, el valor devuelto por esta API no siempre `0` debido a un error en la gestión del valor de retorno.  Esto se ha corregido en MOS 3.0 y versiones posteriores.

### `0x16`: mos_uclose

Cierra el UART1 (requiere MOS 1.03 o superior)

### `0x17`: mos_ugetc

Lee un carácter del UART1 (requiere MOS 1.03 o superior)

Devuelve:

- `A`: El carácter leído
- `F`: C si se realiza correctamente, NC si el UART está cerrado

Nota: Si el UART1 está abierto, se trata de una función bloqueante, lo que significa que esta rutina esperará y solo devolverá un valor una vez que se haya recibido un carácter.

### `0x18`: mos_uputc

Escribe un carácter en el UART1 (requiere MOS 1.03 o superior)

Parámetros:

- `C`: El carácter que se va a escribir

Devuelve:

- `F`: C si se realiza correctamente, NC si el UART está cerrado

### `0x19`: mos_getfil

Obtiene un puntero a una estructura `FIL` en MOS (Requiere MOS 1.03 o superior)

Esta llamada resulta útil si se desea utilizar directamente la API de FatFS, pero es necesario pasar una estructura `FIL` a una llamada de la API de FatFS.

Parámetros:

- `C`: identificador de archivo

Conserva: `BC(U)`

Devuelve:

- `HLU`: puntero de 24 bits a una estructura `FIL` (en la RAM de MOS)

### `0x1A`: mos_fread

Lee un bloque de datos de un archivo (requiere MOS 1.03 o superior)

Parámetros:

- `C`: identificador de archivo
- `HLU`: puntero a un buffer en el que se leerán los datos
- `DEU`: número de bytes a leer

Conserva: `HL(U)`, `BC(U)`

Devuelve:

- `DEU`: Número de bytes leídos

### `0x1B`: mos_fwrite

Escribe un bloque de datos en un archivo (requiere MOS 1.03 o superior)

Parámetros:

- `C`: Identificador de archivo
- `HLU`: Puntero a un buffer que contiene los datos que se van a escribir
- `DEU`: Número de bytes que se van a escribir

Conserva: `HL(U)`, `BC(U)`

Devuelve:

- `DEU`: Número de bytes escritos

### `0x1C`: mos_flseek

Mueve el puntero de lectura/escritura en un archivo (Requiere MOS 1.03 o superior)

Nota: esta API está obsoleta y se mantiene por motivos de compatibilidad.  Se recomienda utilizar en su lugar la API [`mos_flseek_p`](#0x24-mos_flseek_p)].  Dado que esta API requiere que se proporcione un valor completo de 24 bits en el registro `HLU`, no es directamente compatible con programas escritos para ejecutarse en modo Z80.

Esta API se puede utilizar para ampliar el tamaño de un archivo, aunque hay que tener en cuenta que los datos del archivo en la parte ampliada serán indefinidos.

Ten en cuenta que, en las versiones de MOS anteriores a la 3.0, el código de estado devuelto en el registro `A` será incorrecto.

Parámetros:

- `C`: identificador de archivo
- `HLU`: los 3 bytes menos significativos del desplazamiento desde el inicio del archivo
- `E`: el byte más significativo del desplazamiento (se establece en 0 para archivos de menos de 16 MB)

Conserva: `HL(U)`, `BC(U)`, `DE(U)`

Devuelve:

- `A`: Código de estado

### `0x1D`: mos_setkbvector

Permite a los programas de usuario acceder a los paquetes de teclado del VDP sin anular por completo el controlador de interrupciones de uart0.
El programa de usuario registrado se llamará durante el controlador de interrupciones de uart0, y se le pasará la dirección del paquete completo de teclado del VDP.

Parámetros:

- `C`: Longitud de la dirección en HL (0 = 24 bits, 1 = 16 bits). Si es 1, se establece el byte superior de HLU (dirección de devolución de llamada) en MB (para llamadas con ADL=0)
- `HL(U)`: Dirección de devolución de llamada del programa de usuario que se va a registrar, o 0 para borrar cualquier vector registrado previamente.

Devuelve: Nada tras el registro. El programa de usuario puede esperar la dirección del paquete completo del VDP en DE (24-bit) al entrar.

Asegúrate de borrar el kbvector antes de que tu programa finalice (vuelve a llamar a mos_setkbvector con HL=0).

[código de ejemplo](https://github.com/tomm/toms-agon-experiments/blob/main/custom_kbvector_demo/custom_kbvector_demo.asm) que registra un controlador personalizado.

### `0x1E`: mos_getkbmap

Obtiene un puntero al mapa del teclado virtual (requiere MOS 1.04 RC2 o superior)

Nota: dado que devuelve un puntero en IXU y, por lo tanto, resulta difícil de utilizar desde código C, a partir de MOS 3.0 existe una forma alternativa de acceder a la dirección del mapa de bits del teclado mediante una función C disponible en la [`mos_getfunction`](#0x50-mos_getfunction) API.

Parámetros: Ninguno

Devuelve:

- `IXU`: Puntero al mapa de bits del teclado (siempre es de 24 bits)

### `0x1F`: mos_i2c_open

Abre el bus I2C como maestro (requiere MOS 1.04 RC3 o superior)

Parámetros:

- `C`: ID de frecuencia (1: 57600, 2: 115200, 3: 230400)

Conserva: `HL(U)`, `BC(U)`, `DE(U)`, `IX(U)`, `IY(U)`

Devuelve: Ninguno

### `0x20`: mos_i2c_close

Cierra el bus I2C (Requiere MOS 1.04 RC3 o superior)

Parámetros: Ninguno

Conserva: `HL(U)`, `BC(U)`, `DE(U)`, `IX(U)`, `IY(U)`

Devuelve: Ninguno

### `0x21`: mos_i2c_write

Escribe un bloque de bytes en el bus I2C (Requiere MOS 1.04 RC3 o superior)

Parámetros:

- `C`: Dirección I2C
- `B`: Número de bytes a escribir (máximo 32)
- `HL(U)`: Puntero a un buffer del que se leerán los bytes

Conserva: `HL(U)`, `DE(U)`, `IX(U)`, `IY(U)`

Devuelve:

- `A`: Estado
	- `0`: OK
  - `1`: Sin respuesta del esclavo I2C
  - `2`: NACK de datos
  - `4`: Pérdida de arbitraje del bus
  - `8`: Error de bus

### `0x22`: mos_i2c_read

Lee un bloque de bytes del bus I2C (Requiere MOS 1.04 RC3 o superior)

Parámetros:

- `C`: Dirección I2C
- `B`: Número de bytes a leer (máximo 32)
- `HL(U)`: Puntero a un buffer en el que escribir los bytes

Conserva: `HL(U)`, `DE(U)`, `IX(U)`, `IY(U)`

Devuelve:

- `A`: Estado
  - `0`: OK
  - `1`: Sin respuesta del esclavo I2C
	- `2`: NACK de datos
  - `4`: Pérdida del arbitraje del bus
  - `8`: Error de bus

### `0x23`: mos_unpackrtc

Descomprime los datos del RTC (reloj en tiempo real) en un buffer (requiere MOS 3.0 o superior)

Parámetros:

- `HL(U)`: Puntero a un buffer al que copiar los datos del RTC
- `C`: Banderas

El buffer debe tener una longitud mínima de 10 bytes.

Las banderas son un campo de bits que permite activar diversas opciones.  Actualmente se admiten los siguientes bits:

- bit 0 = actualizar la variable de sistema del RTC antes de descomprimir
- bit 1 = actualizar la variable de sistema del RTC después de descomprimir

La variable de sistema de datos del RTC se actualiza enviando un comando al VDP para solicitar la hora actual, y MOS almacenará la respuesta en el [área de información del estado del sistema RTC](#sysvar_rtc). Si se activa el bit 0, esta llamada a la API enviará el comando al VDP para solicitar los datos actualizados del RTC y esperará la respuesta antes de descomprimir los datos.  Si se establece el bit 1, el comando se enviará una vez que los datos se hayan descomprimido, y la API volverá sin esperar la respuesta.

Si no se desea actualizar los datos del RTC almacenados en MOS, establezca las banderas en 0.  Debe tener en cuenta que, si hace esto, los datos pueden estar desactualizados o, si no se ha enviado ninguna solicitud al VDP para obtener información del RTC, pueden ser inválidos.

Nota: no debe establecer ninguna de las dos banderas de actualización si se encuentra en medio del envío de un comando al VDP, ya que esto provocará que el VDP no interprete correctamente el comando de actualización VDP, como que tu comando falle o produzca resultados inesperados.

Conserva: `HL(U)`, `BC(U)`

Devuelve:

Los datos devueltos en el buffer en `HL(U)` aparecerán en el siguiente orden, con valores de 16 bits almacenados en orden little-endian:

```
	UINT16 year;
	UINT8  month;
	UINT8  day;
	UINT8  dayOfWeek;
	UINT16 dayOfYear;
	UINT8  hour;
	UINT8  minute;
	UINT8  second;
```

### `0x24`: mos_flseek_p

Mueve el puntero de desplazamiento de lectura/escritura en un archivo (requiere MOS 3.0 o superior)

Esta API se puede utilizar para ampliar el tamaño de un archivo, aunque hay que tener en cuenta que los datos del archivo en la parte ampliada serán indefinidos.

Aunque la API [`mos_flseek`](#0x1c-mos_flseek) puede realizar esencialmente la misma función que esta API, esta es la API preferida para desplazar el desplazamiento actual del puntero de lectura/escritura dentro de un archivo.  Dado que acepta un puntero al valor de desplazamiento de 32 bits, es compatible tanto con el código en modo Z80 como con el código en modo ADL.

Parámetros:

- `C`: identificador de archivo
- `HL(U)`: puntero a un valor de 32 bits que representa el nuevo desplazamiento deseado desde el inicio del archivo

Conserva: `HL(U)`, `BC(U)`

Devuelve:

- `A`: Código de estado

***

### `0x28-0x2C`: Funciones de cadenas

Las llamadas a la API de este rango son funciones de manipulación de cadenas.

Todas las llamadas a la API de este rango requieren MOS 3.0 o superior.

### `0x28`: mos_pmatch

Función de coincidencia de patrones, con soporte para varias banderas que controlan cómo se realiza la comparación.

Esto expone la función de coincidencia de patrones que MOS 3.0 utiliza internamente para hacer coincidir comandos y nombres de archivo.

Parámetros:

- `HL(U)`: Dirección del patrón (terminado en cero)
- `DE(U)`: Dirección de la cadena que se va a comparar con el patrón (terminada en cero)
- `C`: Banderas

Las banderas son un campo de bits que permite activar diversas opciones de coincidencia de patrones

| Bit | Descripción |
| --- | ----------- |
| 0   | No distingue mayúsculas y minúsculas |
| 1   | Desactiva la coincidencia con el comodín asterisco (`*`) |
| 2   | Desactivar la coincidencia con el comodín «risa» (`#`) |
| 3   | Modo «punto como asterisco» (trata `.` al final del patrón como un asterisco; se utiliza en MOS para la coincidencia de comandos abreviados) |
| 4   | Modo «Empieza por» (solo coincide si la cadena empieza por el patrón) |
| 5   | Modo «Hasta el espacio» (solo coincide hasta el primer espacio del patrón) |

Conserva: `HL(U)`, `DE(U)` y `BC(U)`

Devuelve:

- `A`: Estado
    - `0` si el patrón coincide
  - Número positivo si la cadena no coincide y está ordenada lógicamente después del patrón
  - Número negativo si la cadena no coincide y está ordenada lógicamente antes del patrón

### `0x29`: mos_getargument

Extrae un argumento (numerado) de una cadena

Parámetros:

- `HL(U)`: Puntero a la cadena de origen
- `BC(U)`: Número del argumento

Devuelve:

- `HL(U)`: Dirección del argumento o cero si no se encuentra
- `DE(U)`: Dirección del final del argumento (el siguiente carácter tras el argumento)

Conserva: `BC(U)`

### `0x2A`: mos_extractstring

Extrae una cadena utilizando un separador dado.

Parámetros:

- `HL(U)`: Puntero a una cadena de origen terminada en cero de la que extraer
- `DE(U)`: Puntero a la cadena para la coincidencia del separador, o `0` para el valor por defecto (espacio)
- `C`: Banderas (flags). Dependiendo de las banderas (flags), la cadena resultante terminará en cero o no

Las banderas (flags) son un campo de bits que permite activar diversas opciones

| Bit | Descripción |
| --- | ----------- |
| 0   | Terminar la cadena de resultado con un cero |
| 1   | Omitir el salto de los caracteres divisores al principio de la cadena de origen |
| 2   | Desactivar la coincidencia de comillas dobles |
| 3   | Incluir comillas dobles en la cadena de resultado |

Si durante la extracción de la cadena se detectan comillas doblesy no se encuentra una comilla de cierre, se devolverá el código de estado `25` (Cadena incorrecta).  Si no es posible extraer un resultado, se devolverá el código de estado `19` (Parámetro no válido).

Devuelve:

- `A`: código de estado (`0` = OK, `19` = Parámetro no válido, `25` = Cadena incorrecta)
- `HL(U)`: dirección de la cadena de resultado
- `DE(U)`: dirección del siguiente carácter tras el final de la cadena de resultado

Conserva: `BC(U)`

### `0x2B`: mos_extractnumber

Extrae un número, utilizando el divisor dado. Se admiten varios formatos numéricos; para más información, consulta las notas sobre los números interpretados por la [MOS CLI](./Star-Commands.md)

Parámetros:

- `HL(U)`: Puntero a una cadena de origen terminada en cero de la que se va a extraer
- `DE(U)`: Puntero a la cadena para la coincidencia del separador, o 0 para el valor por defecto (espacio)
- `C`: Banderas (flags)

Las banderas (flags) son un campo de bits que permite activar diversas opciones

| Bit | Descripción |
| --- | ----------- |
| 0   | Solo números decimales |
| 1   | Solo números positivos |
| 2   | Permitir el sufijo `h` para indicar números hexadecimales |

Si la cadena de origen no contiene un número válido, de acuerdo con las banderas (flags), se devolverá un código de estado `19` (Parámetro no válido).

Devuelve:

- `A`: código de estado (`0` = OK, `19` = Parámetro no válido)
- `HL(U)`: Número extraído
- `DE(U)`: Dirección del siguiente carácter tras el final del número

Conserva: `BC(U)`

### `0x2C`: mos_escapestring

"«Escapa» una cadena para su visualización, convirtiendo los caracteres de control en caracteres precedidos por una barra vertical

Parámetros:

- `HL(U)`: Puntero a la cadena de origen
- `DE(U)`: Puntero al buffer de destino (opcional)
- `BC(U)`: Longitud del buffer de destino

Si no se proporciona ningún buffer de destino (es decir, si `DE` es cero), la función devolverá la longitud de la cadena escapada.

Si el buffer de destino es demasiado corto, se devolverá un código de estado de `22` (sin memoria) y se copiará en el buffer de destino la parte de la cadena de origen que se haya podido convertir.

Devuelve:

- `A`: Código de estado
- `BC(U)`: Longitud de la cadena escapada

***

### `0x30-0x37`: Variables del sistema y traducciones de cadenas

Las llamadas a la API de este rango se utilizan para establecer y leer variables del sistema, así como para realizar traducciones de cadenas.

Todas las llamadas a la API de este rango requieren MOS 3.0 o superior.

### `0x30`: mos_setvarval

Establecer, actualizar, sustituir o eliminar una [variable del sistema](./System-Variables.md)

Parámetros:

- `HL(U)`: Puntero al nombre de la variable (cadena terminada en cero; puede incluir comodines)
- `IX(U)`: Valor de la variable (número o puntero a una cadena terminada en cero)
- `IY(U)`: Puntero al nombre de la variable (0 para la primera llamada)
- `C`: Tipo de variable, o -1 (255) para eliminar la variable

Si el nombre utilizado incluye un comodín, se establecerá la primera variable que coincida. Se pueden realizar llamadas posteriores para establecer la siguiente variable que coincida con el patrón, siempre y cuando se mantenga `IY(U)` entre llamadas.

Los tipos de variables admitidos son:

| Tipo | Descripción |
| ---- | ----------- |
| 0    | Cadena (se procesará con GSTrans antes de almacenarla) |
| 1    | Número (un valor entero de 24 bits) |
| 2    | Macro (una cadena que se procesará con GSTrans cada vez que se utilice) |
| 3     | «Expandida» (expresión que se evaluará antes de almacenarse) |
| 4    | Cadena literal (no se llamará a GSTrans antes del almacenamiento) |

Nota: en el momento de redactar este documento, el motor de expresiones aún no se ha implementado en MOS 3, por lo que la compatibilidad con el tipo 3 se limita a un número o a una cadena para indicar un nombre de variable que se copiará como tipo de cadena.

Si se utiliza un tipo 3 o 4, el tipo de variable empleado para el almacenamiento de la variable será una cadena o un número.

Internamente, MOS también admite variables de tipo «Código», que se utilizan para diversas funciones, como mostrar información de fecha y hora. Si una variable de este tipo admite la asignación de valores, puedes llamar a las funciones «set» de estas variables utilizando el tipo «String» con un nombre coincidente.  No se puede eliminar una variable de tipo «Code» mediante esta función.

Nota: dado que esta API requiere un puntero en `IX(U)` y, por lo tanto, resulta difícil de utilizar desde código C, se puede acceder a la función C subyacente que utiliza esta API mediante la API [`mos_getfunction`](#0x50-mos_getfunction).

Devuelve:

- `A`: Código de estado
- `C`: Tipo real de la variable
- `IY(U)`: Puntero al nombre real de la variable (para la siguiente llamada)

Se conservarán los demás registros.

### `0x31`: mos_readvarval

Lee el valor de una variable

Parámetros:

- `HL(U)`: Puntero al nombre de la variable (puede incluir comodines)
- `DE(U)`: Longitud del buffer para almacenar el valor
- `IX(U)`: Puntero al buffer donde se almacenará el valor (nulo/0 si solo se lee la longitud)
- `IY(U)`: Puntero al nombre de la variable (0 para la primera llamada)
- `C`: Banderas (3 = expandir el valor en una cadena; se ignorarán los demás valores)

Si el nombre incluye un comodín, se leerá la primera variable que coincida. Se pueden realizar llamadas posteriores para leer el siguiente valor que coincida con el patrón, siempre y cuando se mantenga `IY(U)` entre llamadas.

Ten en cuenta que, aunque las variables numéricas se establecen utilizando [`mos_setvarval`](#0x30-mos_setvarval) al proporcionar su valor directamente en un registro, al leer una variable numérica el valor se devolverá en el buffer al que apunta `IX(U)`.  Dicho buffer debe tener una longitud mínima de 3 bytes, a menos que el valor de «flag» se establezca en `3`, en cuyo caso debe ser lo suficientemente grande como para contener una representación en forma de cadena del número en decimal.

Nota: dado que esta API requiere un puntero en `IX(U)` y, por lo tanto, resulta difícil de utilizar desde código C, se puede acceder a la función C subyacente que utiliza esta API mediante la API [`mos_getfunction`](#0x50-mos_getfunction).

Devuelve:

- `A`: Código de estado
- `C`: Tipo real de la variable
- `DE(U)`: Longitud del valor de la variable
- `IY(U)`: Puntero al nombre de la variable (para la siguiente llamada)

### `0x32`: mos_gsinit

Inicializa una operación GSTrans.

GSTrans es un proceso que consiste en tomar una cadena de origen y traducirla, sustituyendo cualquier variable a la que se haga referencia y convirtiendo cualquier código de control en bytes de control sin procesar.  El [`echo` comando](./Star-Commands.md#echo) en MOS es un ejemplo de comando que utiliza el proceso GSTrans, y la documentación de dicho comando contiene una descripción más completa de cómo se interpretará la cadena de origen.

El proceso de traducción de una cadena consta de dos pasos.  El primer paso consiste en llamar a `mos_gsinit` para inicializar el proceso, y el segundo paso consiste en llamar repetidamente a `mos_gsread`IR_398__ para llevar a cabo la traducción propiamente dicha, recuperando un carácter cada vez hasta que se haya traducido toda la cadena y se lea un carácter cero.

Hay varias opciones disponibles para controlar el funcionamiento del proceso de traducción, y estas se configuran mediante el parámetro flags. Por defecto, el proceso de traducción continuará hasta llegar al final de la cadena de origen.  En su lugar, es posible traducir solo hasta el primer espacio.  El proceso también admite la detección de comillas dobles que enmarcan una cadena; en ese caso, se ignorará una solicitud de finalización en un espacio si este se encuentra dentro de las comillas dobles.  (Cabe señalar que el comando `echo` establece este indicador.)  Por último, de forma predeterminada, el proceso traducirá los caracteres precedidos por un carácter `|` como códigos de control, tal y como se explica en la documentación del [`echo` comando](./Star-Commands.md#echo).  Si deseas desactivar este comportamiento, puedes establecer la bandera «no pipe».

Parámetros:

- `HL(U)`: Puntero al buffer de origen que se va a traducir
- `DE(U)`: Dirección del puntero utilizado para almacenar la información de traducción
- `C`: Indicadores

`DE(U)` debe apuntar a una dirección que se utilizará para almacenar un puntero (de 3 bytes) a un bloque de información utilizado por el proceso GSTrans. Cabe señalar que, si no se completa el proceso GSTrans, puede producirse una fuga de memoria.

Las banderas son un campo de bits con opciones para controlar el funcionamiento del proceso de traducción. Sus significados son los siguientes:

| Bit | Descripción |
| --- | ----------- |
| 0   | Terminar en el primer carácter de espacio del buffer de origen |
| 1   | Sin tubería (no tratar `|` como un código de control) |
| 2   | No tratar las comillas dobles`"` como marcadores que enmarcan una cadena |
| 3-6 | Reservado para uso futuro (para garantizar la compatibilidad futura, asegúrate de que estén establecidos en cero) |
| 7   | Sin seguimiento (no realizar un seguimiento automático de la memoria utilizada por GSTrans) |

Cabe señalar que, si no se completa la traducción de una cadena, parte de la memoria dentro de MOS permanecerá reservada para almacenar la información del proceso de GSTrans.  Esta memoria se liberará cuando finalice el proceso de GSTrans o cuando se realice una nueva llamada a `mos_gsinit`.  Sin embargo, si se activa la bandera «Sin seguimiento», MOS no realizará un seguimiento de la memoria utilizada y esta no se liberará en una llamada posterior a `mos_gsinit`; debes completar el proceso de lectura de la cadena para liberar la memoria, o provocarás una fuga de memoria dentro de MOS.

En general, no se debe utilizar la bandera «Sin seguimiento» a menos que sea necesario realizar dos o más operaciones gstrans simultáneamente.

Devuelve:

- `A`: Código de estado

### `0x33`: mos_gsread

Realiza una operación de «lectura» de GSTrans.

Cuando se haya leído el último carácter de la cadena traducida, esta función devolverá un carácter nulo (`0`) para indicar el final de la cadena.

Parámetros:

- `DE(U)`: Dirección del puntero utilizado para almacenar la información de traducción (el mismo puntero que se utiliza con gsInit)

Devuelve:

- `A`: Código de estado (`0` = Éxito; otros valores pueden indicar una cadena GSTrans no válida)
- `C`: Carácter leído.  Será `0` si se ha alcanzado el final de la cadena.

### `0x34`: mos_gstrans

Realiza una operación GSTrans completa desde el buffer de origen al de destino

Parámetros:

- `HL(U)`: Puntero al buffer de origen
- `IX(U)`: Puntero al buffer de destino (puede ser nulo para indicar solo el tamaño)
- `DE(U)`: Longitud del buffer de destino
- `C`: Banderas (flags)

Si el buffer de destino especificado para este comando es menor que el tamaño necesario para la cadena traducida, la llamada a la API se ejecutará con éxito, pero la cadena traducida se truncará para que quepa en el buffer.

Las banderas aquí son idénticas a las utilizadas con `mos_gsinit`, con la excepción de que se ignorará la bandera «Sin seguimiento».

Nota: dado que esta API requiere un puntero en `IX(U)` y, por lo tanto, resulta difícil de utilizar desde código C, se puede acceder a la función C subyacente que utiliza esta API mediante la API [`mos_getfunction`](#0x50-mos_getfunction).

Devuelve:

- `A`: Código de estado
- `BC(U)`: Longitud total calculada de la cadena traducida

### `0x35`: mos_substituteargs

Sustituye argumentos en una cadena a partir de una plantilla

Parámetros:

- `HL(U)`: Puntero a la cadena de plantilla
- `IX(U)`: Puntero a la cadena de argumentos
- `DE(U)`: Longitud del buffer de destino
- `IY(U)`: Puntero al buffer de destino (puede ser nulo para contar solo el tamaño)
- `C`: Banderas

El único indicador que se admite actualmente es el bit 0, que, cuando está activado, indica que los argumentos «restantes» (es decir, aquellos que no se utilizan explícitamente en la plantilla) deben omitirse de la cadena de destino. Cuando este bit está desactivado, se añadirán automáticamente.

Nota: dado que esta API requiere un puntero en `IX(U)` y, por lo tanto, resulta difícil de utilizar desde código C, se puede acceder a la función C subyacente que utiliza esta API mediante la API [`mos_getfunction`](#0x50-mos_getfunction)].

Devuelve:

- `BC(U)`: Longitud calculada de la cadena de destino

### `0x36`: mos_evaluateexpression

A fecha de MOS 3.0, esta función aún no se ha implementado.  Está previsto que esta función sea compatible en una futura versión.

***

### `0x38-0x3C`: Funciones de rutas de archivo

Estas API proporcionan un conjunto de funciones para trabajar con rutas de archivo y manipularlas.

Todas las llamadas a la API de este rango requieren MOS 3.0 o superior.

### `0x38`: mos_resolvepath

Resuelve una ruta, creando una nueva cadena de ruta resuelta que expande las [variables del sistema](./System-Variables.md), y también sustituye los [prefijos](./System-Variables.md#path-variables) y los nombres de hoja por sus valores reales.  Las variables del sistema se expandirán en primer lugar y, a continuación, se resolverán el prefijo y el nombre de hoja.  El resultado es una ruta completamente resuelta que puede utilizarse con las llamadas a la API de FatFS.

Si el nombre de hoja contiene comodines, se devolverá el primer archivo que coincida.  Ten en cuenta que este será el primer resultado encontrado en un directorio y, debido a la forma en que se gestionan los directorios, puede que no sea la primera coincidencia alfabética.  Se pueden realizar llamadas posteriores para encontrar el siguiente archivo coincidente, siempre y cuando se proporcione un puntero a un objeto de directorio vacío para que se mantenga entre llamadas, y se conserve también el registro `C` entre llamadas.

Nota: la resolución de rutas no admite la resolución de rutas que contengan caracteres comodín en la parte del directorio de la ruta.  Si necesitas hacerlo, debes construir la ruta gradualmente llamando a `mos_resolvepath` varias veces para resolver la ruta hasta cada carácter comodín, utilizando banderas para filtrar los resultados que sean un directorio que coincida con el carácter comodín hasta que la parte del directorio de la ruta esté resuelta por completo.  A continuación, puede volver a llamar a `mos_resolvepath` con diferentes banderas (flags) para resolver la parte del nombre de la hoja de la ruta.

Parámetros:

- `HL(U)`: Puntero a la ruta que se va a resolver (terminada en cero)
- `IX(U)`: Puntero al buffer de destino donde se almacenará la ruta resuelta (opcional; establecer en cero si solo se desea contar la longitud)
- `DE(U)`: Longitud del buffer de destino
- `IY(U)`: Puntero a un objeto de directorio que se mantendrá entre llamadas (opcional; establecer en cero para omitirlo)
- `B`: Banderas
- `C`: Índice de la ruta resuelta (cero para la primera llamada)

La resolución de rutas resolverá los prefijos en las rutas de los archivos, que son una cadena seguida de dos puntos, como `Library:`.  La cadena debe coincidir con una variable del sistema correspondiente; en este ejemplo, la variable se llamaría `Library$Path`.  Los prefijos no distinguen entre mayúsculas y minúsculas, por lo que `library:`, `Library:` y `LIBRARY:` coincidirían en este ejemplo.  Dichas variables de ruta pueden contener varios valores separados por comas.  El «índice» del registro `C` se utiliza para determinar qué prefijo emplear cuando hay varias coincidencias, y debe establecerse en cero en la primera llamada.

Si se está resolviendo la ruta de un archivo que no existe, la ruta se resolverá hasta el primer directorio que coincida, devolviendo un «archivo no encontrado» (código de estado `4`).  Si no se encuentra ningún directorio que coincida, la ruta no se resolverá y se devolverá un ««sin ruta» (código de estado `5`), y la ruta devuelta estará vacía.  Si la ruta se resuelve correctamente a un archivo existente, el código de estado será `0`.

El argumento `flags` es un campo de bits que se utiliza para indicar qué archivos son válidos para ser devueltos.  Estos bits se utilizan para filtrar los resultados en función de los atributos del archivo, que se heredan del sistema de archivos (FatFS).  Si deseas devolver siempre todos los resultados, debes establecer las banderas en `0`.  Las banderas son las siguientes:

| Bit | Constante FatFS | Descripción |
| --- | -------------- | ----------- |
| 0 | `AM_RDO` | Solo lectura |
| 1 | `AM_HID` | Oculto |
| 2 | `AM_SYS` | Sistema |
| 3 | n/a | Reservado/Sin usar — establecer en cero |
| 4 | `AM_DIR` | Directorio |
| 5 | `AM_ARC` | Archivo |
| 6 | n/a | Establecer para desactivar la expansión de variables del sistema |
| 7 | n/a | Incluir/excluir en los resultados |

La expansión de variables del sistema hace pasar la ruta de origen por el proceso [GSTrans](#0x34-mos_gstrans), sustituyendo cualquier variable del sistema utilizada en la ruta por sus valores.  Si ya has realizado este paso, puedes activar el bit 6 para desactivar la expansión.

El bit 7 se utiliza para indicar cómo aplicar los atributos para filtrar los resultados.  Cuando está activado, cualquier resultado debe incluir _todos_ los atributos establecidos.  Cuando está desactivado, el resultado no incluirá ninguno de los atributos establecidos.  Esto puede utilizarse, por ejemplo, para excluir archivos ocultos o del sistema, o bien para incluir únicamente resultados que sean directorios.

Nota: cualquier atributo que no esté establecido en el argumento `flags` se ignorará, por lo que si realizas una búsqueda con un valor de las banderas de `0x06`, que filtrarán los archivos ocultos y de sistema, los resultados pueden incluir elementos que tengan activados los bits de directorio, solo lectura y/de archivo. Del mismo modo, una búsqueda con un valor de flags de `0x90` solo incluirá directorios, pero dichos directorios podrían tener cualquiera de los demás atributos activados.

Si deseas filtrar aún más los resultados, debes pasar un objeto `DIR` en `IY(U)` para que se mantenga entre llamadas, y utilizar la [`ffs_stat`](#0x96-ffs_stat) para obtener un objeto `FILINFO` en el que podrás comprobar todos los atributos del resultado devuelto (almacenados en el campo `fattrib`).  Si los resultados no se ajustan a tus requisitos, puedes volver a llamar a `mos_resolvepath` para encontrar el siguiente archivo que coincida.

Si el nombre de la hoja en tu ruta contiene comodines, se devolverá el primer archivo que coincida.  Si deseas encontrar el siguiente archivo que coincida, debes proporcionar un puntero a un objeto de directorio vacío en `IY(U)` en su primera llamada, y utilizar el mismo objeto en las llamadas posteriores (utilizando también el mismo valor del registro `C`).  Si no incluye un puntero a un objeto de directorio, solo se devolverá el primer archivo coincidente dentro de un único directorio.

Además de buscar coincidencias de fichas de archivo, el otro uso principal de esta API es resolver una ruta para que pueda utilizarse con [las llamadas a la API de FatFS](#fatfs-commands).  Este paso es necesario para garantizar que la ruta se resuelva por completo, ya que las llamadas a la API de FatFS no admiten el uso de prefijos de ruta ni variables del sistema.  Intentar utilizar una ruta no resuelta con una llamada a la API de FatFS puede fallar o producir resultados inesperados.

No es necesario utilizar esta llamada a la API para resolver rutas que se vayan a utilizar con las llamadas a la API nativa de MOS, ya que estas resuelven automáticamente las rutas por ti.

Nota: dado que esta API requiere un puntero en `IX(U)` y, por lo tanto, resulta difícil de utilizar desde código C, se puede acceder a la función C subyacente que utiliza esta API mediante la API [`mos_getfunction`](#0x50-mos_getfunction)].

Devuelve:

- `A`: Código de estado (`0` = Éxito, `22` = Falta de memoria, `5` = No hay ruta, `4` = No hay archivo)
- `C`: Índice de la ruta resuelta (para la siguiente llamada)
- `DE(U)`: Longitud de la ruta resuelta

Si se invoca esta función con un puntero nulo en `IX(U)`, se devolverá en `DE(U)` la longitud máxima posible de todas las rutas resueltas.  Esto resulta útil si se desea asignar un buffer para la ruta resuelta, pero no se sabe cuál será su longitud.

Un resultado de `5` indica que no se ha podido encontrar ningún directorio coincidente en el sistema de archivos.  Un resultado de `4` indica que se ha encontrado un directorio coincidente, pero no se ha encontrado ningún archivo que coincida con ese directorio.

Un resultado de `22` indica que, o bien la ruta resuelta era demasiado larga para el buffer proporcionado, o bien se produjo un error al asignar memoria durante la búsqueda de una ruta coincidente.

### `0x39`: mos_getdirforpath

Obtiene el directorio correspondiente a una ruta dada.

Esta función solo funciona con cadenas : resuelve los prefijos de ruta para el índice dado, pero no comprueba si la ruta apunta realmente a un archivo o directorio válido. El índice se utiliza para determinar qué prefijo emplear cuando la variable de prefijo de ruta contiene varias opciones.

La ruta devuelta será la parte del directorio de la ruta y no incluirá el nombre de la hoja.

Parámetros:

- `HL(U)`: Puntero a la ruta de la que se quiere obtener el directorio
- `IX(U)`: Puntero al buffer en el que se almacenará el directorio (opcional; omitir si solo se desea el recuento)
- `DE(U)`: Longitud del buffer
- `C`: Índice de búsqueda

Nota: dado que esta API requiere un puntero en `IX(U)` y, por lo tanto, resulta difícil de utilizar desde código C, se puede acceder a la función C subyacente que utiliza esta API mediante la API [`mos_getfunction`](#0x50-mos_getfunction)].

Devuelve:

- `A`: Código de estado
- `DE(U)`: Longitud de la ruta del directorio

### `0x3A`: mos_getleafname

Obtiene el nombre de hoja para una ruta dada.

Se trata de una función de utilidad que analiza una cadena de ruta de archivo y devuelve un puntero dentro de dicha cadena al nombre de hoja. El nombre de hoja es la última parte de una ruta de archivo y puede referirse a un archivo o a un directorio. Esta llamada no comprueba si la ruta apunta realmente a un archivo o directorio válido, y no resuelve ningún prefijo de ruta.  Cabe señalar que un nombre de hoja puede estar vacío si la ruta está vacía o termina con un carácter `/` o `:`.

Si la ruta no contiene un nombre de hoja válido, la función devolverá un puntero al final de la cadena.

Parámetros:

- `HL(U)`: Puntero a la ruta de la que se va a obtener el nombre de hoja

Devuelve:

- `HL(U)`: Puntero al nombre de hoja

### `0x3B`: mos_isdirectory

Comprueba si una ruta dada apunta a un directorio

Nota: esta llamada solo funciona con rutas completamente resueltas y, por lo tanto, no realiza la resolución de prefijos de ruta. Por lo tanto, es posible que tengas que utilizar [`mos_getdirforpath`](#0x39-mos_getdirforpath) o [`mos_resolvepath`](#0x38-mos_resolvepath) primero.

Parámetros:

- `HL(U)`: Puntero a la ruta que se va a comprobar

Devuelve:

- `A`: Código de estado (`0` = Éxito, `5` = No hay ruta)


### `0x3C`: mos_getabsolutepath

Obtiene la versión absoluta de una ruta (relativa)

Nota: actualmente, a partir de MOS 3.0, a diferencia de las llamadas a la API similares mencionadas anteriormente, esta API no admite que se la llame con un puntero nulo para contar la longitud de la ruta resuelta, ni devuelve la longitud. Si se invoca con un puntero nulo desde el modo ADL, la API devolverá un código de estado `19` (Parámetro no válido). Actualmente no se admite ni se comprueba la invocación con un puntero nulo desde el código en modo Z80, lo que puede provocar resultados inesperados o fallos del sistema. Es probable que esto cambiar en una futura versión de MOS.

Parámetros:

- `HL(U)`: Puntero a la ruta para obtener la versión absoluta de
- `IX(U)`: Puntero al buffer en el que se almacenará la ruta absoluta
- `DE(U)`: Longitud del buffer

Nota: dado que esta API requiere un puntero en `IX(U)` y, por lo tanto, resulta difícil de utilizar desde código C, se puede acceder a la función C subyacente que utiliza esta API mediante la API [`mos_getfunction`](#0x50-mos_getfunction).

Devuelve:

- `A`: Código de estado

Si el buffer es demasiado corto para la ruta resuelta, se devolverá un código de estado `22` (Sin memoria).  Los problemas de resolución de rutas pueden dar lugar a códigos de estado `5` (Sin ruta) o `4` (Sin archivo).

***

### `0x40-0x50`: Protocolo VDP y funciones diversas

Las funciones de este rango se utilizan para el protocolo VDP y otras funciones diversas.

Todas las llamadas a la API de este rango requieren MOS 3.0 o superior.

### `0x40`: mos_clearvdpflags

Borra los [indicadores de estado del protocolo VDP](#VDP-pflags-vdpflags) de la variable de sistema `sysvar_vpd_pflags` [sysvar](#sysvars).

Los bits de este valor de estado se activarán cuando MOS reciba del VDP diversos tipos de paquetes de mensajes del protocolo VDP. Dichos paquetes pueden enviarse como consecuencia de acciones iniciadas por el usuario, como pulsar una tecla del teclado o mover el ratón, o de acciones iniciadas por el sistema, como el envío de un comando VDU al VDP.  Ten en cuenta que, en condiciones normales de uso, estos bits no se borran automáticamente, por lo que, si deseas detectar una respuesta del VDP a un comando de VDU enviado por tu programa, es importante borrar las banderas de protocolo correspondientes antes de enviar el comando.  A continuación, puedes utilizar la llamada a la API [`mos_waitforvdpflags`](#0x41-mos_waitforvdpflags) para esperar a que el VDP responda y comprobar el estado de las banderas en `sysvar_vpd_pflags` para ver si el comando se ha ejecutado correctamente.

Se puede encontrar más información sobre el protocolo VDP y las banderas (flags) en la [documentación del protocolo VDP](../vdp/System-Commands.md#vdp-serial-protocol).

Parámetros:

- `C`: Máscara de bits de las banderas que se van a borrar

Devuelve:

- `A`: Nuevas banderas del VDP

### `0x41`: mos_waitforvdpflags

Espera a que se establezcan los correspondientes [indicadores de estado del protocolo VDP](#VDP-pflags-vdpflags) en la [sysvar`A`NO_TRADUCIR_530__0__.

Normalmente, tu programa debería borrar primero cualquier bandera de protocolo que te interese detectar, utilizando la llamada a la API [`mos_clearvdpflags`](#0x40-mos_clearvdpflags).  Una vez hecho esto, deberías enviar un comando VDU al VDP del que esperas una respuesta y, a continuación, utilizar esta llamada a la API para esperar a que se reciba dicha respuesta.

MOS incluye soporte integrado para gestionar mensajes del protocolo VDP.  Normalmente, al recibir un mensaje, se establecerá un indicador en la variable __NO_TRADUCIR_532, y también se actualizarán otras [sysvars](#sysvars) correspondientes a partir del contenido del mensaje.

Esta llamada a la API esperará aproximadamente 1 segundo a que el VDP responda, lo que debería ser tiempo más que suficiente para que se procese cualquier comando VDU. Si el VDP no responde en ese tiempo, la llamada a la API devolverá un código de estado de `15` (tiempo de espera agotado). Si el VDP responde, la llamada a la API devolverá un código de estado `0` (Éxito).

Parámetros:

- `C`: Máscara de bits de las banderas que se deben esperar

Retorna:

- `A`: Código de estado (`0` = Éxito, `15` = Tiempo de espera agotado)

### `0x50`: mos_getfunction

Esta llamada a la API devolverá un puntero a una función que sigue la convención de llamada C de Zilog eZ80. Dado que se trata de punteros de 24 bits y que el paso de argumentos debe realizarse utilizando el puntero de pila de 24 bits (`SPL`), esta llamada a la API no puede utilizarse en programas que se ejecuten en modo Z80.

Se puede encontrar información sobre la convención de llamada de C [aquí](https://github.com/pcawte/AgDev?tab=readme-ov-file#c-calling-conventions-for-interfacing-with-asm-applications)

Parámetros:

- `C`: Banderas (debe ser `0` en MOS 3.0)
- `B`: Número de función

Devuelve:

- `A`: Código de estado (`0` = Éxito, `19` = Parámetro no válido, `20` = Comando no válido)
- `HLU`: Puntero a la función (o `0` si la solicitud no era válida)

Si esta API se invoca desde código en modo Z80, devolverá un código de estado de `20` (comando no válido), ya que esta API solo es compatible con el modo ADL.

Esta API incluye un byte de banderas que debe establecerse en cero en MOS 3.0. Está reservado para uso futuro, con el fin de permitir la incorporación de funcionalidades adicionales en futuras versiones de MOS.  Si las banderas se establecen en cualquier valor distinto de `0`, la API devolverá un código de estado de `19` (Parámetro no válido).

Del mismo modo, si el número de función pasado a esta API es mayor que la función más alta disponible, la API devolverá un código de estado de estado de `20` (Comando no válido).

Se puede encontrar información detallada sobre las funciones disponibles a través de esta API, así como más información sobre cómo utilizarlas, se pueden consultar en la documentación sobre [Funciones en C](./C-Functions.md)

***

## `0x70-0x73`: Acceso de bajo nivel a la tarjeta SD 

Estas API proporcionan acceso de bajo nivel a la tarjeta SD.  No están pensadas para un uso general, sino que se proporcionan para algunos casos de uso especiales, como por ejemplo para un sistema operativo que utilice un sistema de archivos distinto de FatFS, o para herramientas que deseen acceder a la tarjeta SD de formas que no son compatibles con la biblioteca FatFS.

Dado que el uso de estas API puede provocar potencialmente la corrupción de datos, para poder utilizarlas , es necesario utilizar un «código de desbloqueo».  Es posible evitar el uso del mecanismo de desbloqueo utilizando directamente las funciones subyacentes a través de la llamada a la API [`mos_getfunction`](#0x50-mos_getfunction).

Todas las API de este rango requieren MOS 3.0 o superior.

### `0x70`: sd_getunlockcode

Esta llamada a la API se utiliza para obtener el código de desbloqueo necesario para utilizar las API de bajo nivel de la tarjeta SD. El código de desbloqueo es un valor de 24 bits generado aleatoriamente, creado la primera vez que se llama a esta API.

Parámetros:

- `HL(U)`: Puntero a un valor de 24 bits para almacenar el código de desbloqueo

Devuelve:

Nada

### `0x71`: sd_init

Inicializa el sistema de soporte de la tarjeta SD. MOS llama automáticamente a esta función cuando monta una tarjeta SD. Si estás desarrollando soporte para un sistema operativo, es posible que tengas que llamar a esta función para reiniciar el sistema de la tarjeta SD si se retira y se vuelve a insertar la tarjeta.

Parámetros:

- `HL(U)`: Puntero al código de desbloqueo (valor de 24 bits) obtenido mediante la [`sd_getunlockcode`](#0x70-sd_getunlockcode)

Devuelve:

- `A`: Código de estado
    - `0` = Éxito/Listo
  - `1` = Error
  - `2` = Bloqueado (se ha proporcionado un código de desbloqueo incorrecto o aún no se ha establecido ningún código de bloqueo)

### `0x72`: sd_readblocks

Lee bloques sin procesar de la tarjeta SD.

Parámetros:
- `HL(U)`: Puntero a un número de sector de 32 bits, seguido del código de desbloqueo de 24 bits
- `DE(U)`: Puntero a un buffer para almacenar los datos leídos
- `BC`: Número de bloques a leer (valor de 16 bits)

Devuelve:

- `A`: Código de estado
    - `0` = Éxito/Listo
  - `1` = Error
  - `2` = Bloqueado (se ha proporcionado un código de desbloqueo incorrecto o aún no se ha establecido ningún código de bloqueo)

### `0x73`: sd_writeblocks

Escribe bloques sin procesar en la tarjeta SD.

Parámetros:

- `HL(U)`: Puntero a un número de sector de 32 bits, seguido del código de desbloqueo de 24 bits
- `DE(U)`: Puntero a un buffer que contiene los datos que se van a escribir
- `BC`: Número de bloques que se van a escribir (valor de 16 bits)

Devuelve:

- `A`: Código de estado
	- `0` = Éxito/Listo
  - `1` = Error
  - `2` = Bloqueado (se ha proporcionado un código de desbloqueo incorrecto o aún no se ha establecido ningún código de bloqueo)

***

## `0x80-0xA6`: API de FatFS {#fatfs-commands}

MOS utiliza la [biblioteca FatFS](http://elm-chan.org/fsw/ff/00index_e.html) para acceder a la tarjeta SD.  Parte de la funcionalidad de FatFS se expone como API en MOS.  Estas API sirven esencialmente proporcionan una forma de llamar a las funciones subyacentes de FatFS que MOS utiliza para realizar operaciones con archivos.  Las llamadas a la API llevan el prefijo `ffs_` para indicar que son funciones de FatFS, y el prefijo `mos_` se utiliza para las llamadas a la API nativa de MOS.

Nuestra para las API de FatFS en MOS consiste en eliminar el prefijo `f_` del nombre de la función de FatFS y sustituirlo por `ffs_`, más un prefijo opcional de `f` o `d`.  Por ejemplo, la API que expone la función FatFS `f_open` se denomina `ffs_fopen`.

La variedad de APIs de FatFS compatibles con las versiones MOS 1.x y MOS 2.x se limitaba a un subconjunto restringido de funcionalidades.  La primera versión de MOS que admitía llamadas a la API de FatFS fue la 1.03.  Las versiones de MOS 2.x añadieron compatibilidad con algunas API adicionales.  MOS 3.0 incluye compatibilidad con todas las API de FatFS posibles que resulta práctico admitir con nuestra configuración actual de FatFS, lo que amplía considerablemente el conjunto de API disponibles.  Para completar la información, a continuación se documentan todas las posibles API de FatFS, incluidas aquellas que no son compatibles con nuestra configuración actual.  Las API que no son compatibles devolverán un código de estado de `23` (No implementado) en el registro A.

Al leer la documentación que figura a continuación, debe dar por hecho que las llamadas a la API solo están disponibles en MOS 3.0 o superior, salvo que se indique lo contrario.

Ten en cuenta que las llamadas a la API de FatFS documentadas a continuación esperan que las rutas de archivo estén completamente resueltas; es decir, no deben incluir [prefijos de ruta](./System-Variables.md#path-variables) ni [variables del sistema](./System-Variables.md).  Esto significa que los programas que se ejecuten en MOS 3 deben utilizar la [`mos_resolvepath` llamada a la API](#0x38-mos_resolvepath) para resolver cualquier ruta antes de utilizarla con una llamada a la API de FatFS.  Si no se resuelve la ruta, la llamada a la API de FatFS podría fallar o producir resultados inesperados.  Para muchas llamadas a la API, puedes, en su lugar, abrir el archivo utilizando la la llamada a la API de MOS [`mos_fopen`](#0x0a-mos_fopen) y, a continuación, utilizar [`mos_getfil`](#0x19-mos_getfil) para obtener un puntero a una estructura `FIL` que requieren muchas llamadas a la API de FatFS.

Para obtener más información sobre las estructuras de datos de FatFS (los objetos `FIL`, `DIR` y `FILINFO`), funciones e información sobre qué bits hay que establecer en campos como «Modo de apertura de archivo», consulta la [documentación de FatFS](http://elm-chan.org/fsw/ff/00index_e.html).  La configuración de FatFS puede afectar al contenido de estas estructuras de datos : nuestra configuración tiene activadas las opciones `FF_USE_LFN` y `FF_USE_FIND`, y _no_ tiene activadas las opciones `FF_READ_ONLY` ni `FF_USE_FASTSEEK`.

### `0x80`: ffs_fopen

Abre un archivo (disponible a partir de MOS 1.03)

Parámetros:

- `HL(U)`: Puntero a una estructura `FIL` vacía
- `DE(U)`: Puntero a una cadena de nombre de archivo en C (terminada en cero)
- `C`: Modo de apertura del archivo

El modo de apertura del archivo en esta API es un campo de bits idéntico al [modo utilizado](#file-open-modes) en la llamada a la API [`mos_fopen`](#0x0a-mos_fopen)].

Devuelve:

- `A`: `FRESULT`

Conserva: `HL(U)`, `DE(U)`, `C`

Ejemplo:

```
			LD	HL, fil				; FIL buffer
			LD	DE, filename			; Filename (0 terminated)
			LD	C, fa_read			; Mode
			MOSCALL	ffs_fopen			; Open the file
			LD	DE, buffer			; Where to store the read file
			LD	BC, 256				; Number of bytes to read
			MOSCALL	ffs_fread			; Read the data in
			PUSH	BC				; Preserve number of bytes read
			MOSCALL	ffs_fclose			; Close the file
			POP	BC				; BC: Number of bytes read
			RET

filename:		DB	"example.txt", 0		; The file to read

fil:			DS	FIL_SIZE			; FIL buffer (defined in mos_api.inc)
buffer:			DS	256				; Buffer for storing read data
```

### `0x81`: ffs_fclose

Cierra un archivo (disponible a partir de MOS 1.03)

Parámetros:

- `HL(U)`: Puntero a una estructura `FIL`

Devuelve:

- `A`: `FRESULT`

Conserva: `HL(U)`

Véase [`ffs_fopen`](#0x80-ffs_fopen) para ver un ejemplo.

Nota: no debes utilizar esta llamada para cerrar un archivo que se haya abierto mediante [`mos_fopen`](#0x0a-mos_fopen), ya que, de hacerlo, MOS reservará un identificador de archivo para un archivo que ya se ha cerrado.

### `0x82`: ffs_fread

Lee desde un archivo (disponible a partir de MOS 1.03)

Parámetros:

- `HL(U)`: Puntero a una estructura `FIL`
- `DE(U)`: Puntero a un buffer en el que almacenar los datos
- `BC(U)`: Número de bytes que se van a leer (normalmente, el tamaño del buffer)

Devuelve:

- `A`: `FRESULT`
- `BC(U)`: Número de bytes leídos

Conserva: `HL(U)`, `DE(U)`

Véase ffs_fopen para ver un ejemplo

### `0x83`: ffs_fwrite

Escribe en un archivo (disponible a partir de MOS 1.03)

Parámetros:

- `HL(U)`: Puntero a una estructura `FIL`
- `DE(U)`: Puntero a un buffer del que se leerán los datos
- `BC(U)`: Número de bytes a escribir (normalmente, el tamaño del buffer)

Devuelve:

- `A`: `FRESULT`
- `BC(U)`: Número de bytes escritos

Conserva: `HL(U)`, `DE(U)`

Ejemplo:

```
			LD	HL, fil				; FIL buffer
			LD	DE, filename			; Filename (0 terminated)
			LD	C, fa_write | fa_create_always	; Mode
			MOSCALL	ffs_fopen			; Open the file
			LD	DE, buffer			; Location of data to write
			LD	BC, 256				; Number of bytes to write
			MOSCALL	ffs_write			; Write the data
			MOSCALL	ffs_fclose			; Close the file
			RET

filename:	DB	"example.txt", 0		; The file to read

fil:		DS	FIL_SIZE			; FIL buffer (defined in mos_api.inc)
buffer:		DS	256				; Buffer containing data to write out
```

### `0x84`: ffs_flseek

Mueve el puntero de lectura/escritura en un archivo (disponible a partir de MOS 1.03)

Nota: esta API está obsoleta y se mantiene por motivos de compatibilidad.  Se recomienda utilizar la [`ffs_flseek_p`](#0xa6-ffs_flseek_p) API.  Dado que esta API requiere que se proporcione un valor completo de 24 bits en el registro `DE(U)`, no es directamente compatible con programas escritos para ejecutarse en modo Z80.

Esta llamada a la API también se puede utilizar para ampliar el tamaño del archivo, desplazando el puntero a una ubicación más allá del final actual del archivo.  Cabe señalar que el espacio de disco adicional asignado no se borrará, por lo que los datos del nuevo espacio serán indefinidos.

Parámetros:

- `HL(U)`: Puntero a una estructura `FIL`
- `DE(U)`: Los 3 bytes menos significativos del desplazamiento desde el inicio del archivo
- `C`: El byte más significativo del desplazamiento (se establece en 0 para archivos < 16 MB)

Devuelve:

- `A`: `FRESULT`

Conserva: `HL(U)`, `DE(U)`, `BC(U)`

### `0x85`: ffs_ftruncate

Trunca un archivo hasta el desplazamiento actual del puntero de archivo (disponible a partir de MOS 2.3.0)

Para truncar a un tamaño especificado, deberás utilizar [`ffs_flseek_p`](#0xa6-ffs_flseek_p) para mover el puntero de archivo a la ubicación deseada antes de llamar a `ffs_ftruncate`.

Parámetros:

- `HL(U)`: Puntero a una estructura `FIL`

Devuelve:

- `A`: `FRESULT`

Conserva: `HL(U)`

### `0x86`: ffs_fsync

Vacía la información almacenada en caché de un archivo en el que se está escribiendo

Al escribir en un archivo, los datos del archivo pueden almacenarse en caché en la memoria hasta que se cierre el archivo.  Esta función vaciará la caché en la tarjeta SD, garantizando que se hayan escrito todos los datos.  Esto puede resultar útil para minimizar el riesgo de pérdida de datos en caso de un corte de corriente, la extracción de la tarjeta SD u otro apagado inesperado.

Ten en cuenta que, actualmente, MOS 3.0 no almacena en caché las escrituras en la tarjeta SD.  Esta llamada a la API se proporciona por si añadimos el almacenamiento en caché en el futuro.  Es posible que desees utilizar esta llamada para garantizar que los datos se escriban en la tarjeta SD en caso de que una versión futura de MOS añada compatibilidad con el almacenamiento en caché.  LLlamar a esta API en sistemas que no admitan el almacenamiento en caché no tendrá ningún efecto y será inofensivo.

Parámetros:

- `HL(U)`: Puntero a una estructura `FIL`

Devuelve:

- `A`: `FRESULT`

### `0x87`: ffs_fforward

Esta API no está implementada, ya que la función `f_forward` de FatFS no es compatible con la configuración actual de la biblioteca FatFS utilizada en MOS.

El propósito documentado de la función `f_forward` es leer datos de un archivo y reenviarlos a un «dispositivo de transmisión de datos» (una función de devolución de llamada).  Es poco probable que esta característica se habilite en el futuro, ya que no tenemos un caso de uso claro para ella y se puede conseguir una funcionalidad similar por otros medios.

Devuelve:

- `A`: `23` (No implementado)

### `0x88`: ffs_fexpand

Esta API no está implementada, ya que la función FatFS `f_expand` no es compatible con la configuración actual de la biblioteca FatFS utilizada en MOS.

El objetivo de la función `f_expand` es ampliar un archivo asignándole un área de datos contigua.  Los archivos se pueden ampliar utilizando la API [`ffs_flseek`](#0x84-ffs_flseek), aunque esto no garantiza que el área de datos sea contigua.  Es poco probable que esta API se implemente en el futuro, ya que en una tarjeta SD hay pocas ventajas en asignar un área de datos contigua para un archivo.

Devuelve:

- `A`: `23` (No implementado)

### `0x89`: ffs_fgets

Lee una cadena de un archivo

Lee caracteres en un buffer hasta que se alcanza un carácter de nueva línea `\n`, se llega al final del archivo o se llena el buffer. La cadena leída terminará en cero.

Cabe señalar que esta API no devuelve un código de estado en el registro `A`.

Parámetros:

- `HL(U)`: Puntero a una estructura `FIL`
- `DE(U)`: Puntero a un buffer en el que almacenar la cadena
- `BC(U)`: Tamaño del buffer

Devuelve:

- `DE(U)`: Puntero al buffer de destino, o NULL si se ha producido un error

Conserva: `HL(U)`, `BC(U)`

### `0x8A`: ffs_fputc

Escribe un único carácter en un archivo

Cabe señalar que esta API no devuelve un código de estado en el registro `A`.

Parámetros:

- `HL(U)`: Puntero a una estructura `FIL`
- `C`: Carácter que se va a escribir

Devuelve:

- `BC(U)`: Número de bytes escritos

Conserva: `HL(U)`

### `0x8B`: ffs_fputs

Escribe una cadena terminada en cero en un archivo.  El carácter de terminación no se escribirá en el archivo.

Cabe señalar que esta API no devuelve un código de estado en el registro `A`.

Parámetros:

- `HL(U)`: Puntero a una estructura `FIL`
- `DE(U)`: Puntero a una cadena terminada en cero

Devuelve:

- `BC(U)`: Número de bytes escritos

Conserva: `HL(U)`, `DE(U)`

### `0x8C`: ffs_fprintf

Aunque nuestra configuración de FatFS es compatible con la función `f_printf`, actualmente no la admitimos en la API de MOS.  Esto se debe a que la función acepta un número variable de argumentos y no está claro cómo se podría implementar de forma coherente con el resto de las API que admite MOS.

La función `f_printf` está disponible a través de la llamada a la API [`mos_getfunction`](#0x50-mos_getfunction).  Por lo tanto, se puede utilizar desde cualquier código (en modo ADL) que cumpla con la convención de llamada C de Zilog eZ80. Esta API no está disponible en código en modo Z80.

### `0x8D`: ffs_ftell

Obtiene el puntero de desplazamiento de lectura/escritura actual de un archivo

Parámetros:

- `HL(U)`: Puntero a una estructura `FIL`
- `DE(U)`: Puntero a un buffer de 4 bytes en el que se almacena el desplazamiento de 32 bits devuelto

Devuelve:

- `A`: `FRESULT` (`0` = Éxito, o `19` = Parámetro no válido)

Conserva: `HL(U)`, `DE(U)`

### `0x8E`: ffs_feof

Detecta el final del archivo

Ten en cuenta que, aunque esta API está presente desde la versión MOS 1.03, su implementación presentaba un error que hacía que devolviera el valor del registro `L` pasado como parámetro, en lugar del valor correcto. Esto se corrigió en la versión MOS 3.0.

Parámetros:

- `HL(U)`: Puntero a una estructura `FIL`

Devuelve:

- `A`: 1 si se ha llegado al final del archivo; en caso contrario, 0

Conserva: `HL(U)`

### `0x8F`: ffs_fsize

Obtiene el tamaño de un archivo

Parámetros:

- `HL(U)`: Puntero a una estructura `FIL`
- `DE(U)`: Puntero a un buffer de 4 bytes en el que se almacenará el tamaño del archivo devuelto (32 bits)

Devuelve:

- `A`: `FRESULT` (`0` = Éxito, o `19` = Parámetro no válido)

Conserva: `HL(U)`

### `0x90`: ffs_ferror

Comprueba si se ha producido un error en un archivo.

Devuelve un valor distinto de cero si se ha producido un error grave; en caso contrario, devuelve el estado `0` (correcto).

Parámetros:

- `HL(U)`: Puntero a una estructura `FIL`

Devuelve:

- `A`: `FRESULT`

Conserva: `HL(U)`

### `0x91`: ffs_dopen

Abre un directorio (disponible a partir de MOS 2.2.0)

Parámetros:

- `HL(U)`: Puntero a una estructura `DIR` vacía
- `DE(U)`: Puntero a una cadena de C (terminada en cero) que representa la ruta del directorio

Devuelve:

- `A`: `FRESULT`

Conserva: `HL(U)`, `DE(U)`

### `0x92`: ffs_dclose

Cierra un directorio (Disponible a partir de MOS 2.2.0)

Parámetros:

- `HL(U)`: Puntero a una estructura `DIR`

Devuelve:

- `A`: `FRESULT`

Conserva: `HL(U)`

### `0x93`: ffs_dread

Lee la siguiente entrada del directorio en una estructura de datos `FILINFO` (Disponible a partir de MOS 2.2.0)

Parámetros:

- `HL(U)`: Puntero a una estructura `DIR`
- `DE(U)`: Puntero a una estructura `FILINFO`

Devuelve:

- `A`: `FRESULT`

Conserva: `HL(U)`, `DE(U)`

### `0x94`: ffs_dfindfirst

Busca en un directorio un elemento que coincida

Parámetros:

- `HL(U)`: Puntero a una estructura `DIR` vacía
- `DE(U)`: Puntero a una estructura `FILINFO` vacía
- `BC(U)`: Puntero a una cadena con la ruta del directorio
- `IX(U)`: Puntero a una cadena de patrón de coincidencia

La ruta del directorio proporcionada en `BC(U)` debe ser una ruta completamente resuelta, y el patrón de coincidencia en `IX(U)` debe ser una cadena terminada en cero.  El patrón de coincidencia puede incluir caracteres comodín, como `*` y `?`, y se utilizará para buscar coincidencias en las entradas del directorio.  Las entradas siguientes se pueden encontrar utilizando [`ffs_dfindnext`](#0x95-ffs_dfindnext) pasando las mismas estructuras `DIR` que se pasaron a esta llamada, y la cadena de patrón también debe conservarse.

Si se encuentra un archivo que coincide, la estructura `FILINFO` se rellenará con información sobre el archivo.

Nota: dado que esta API requiere un puntero en `IX(U)` y, por lo tanto, resulta difícil de utilizar desde código C, se puede acceder a la función C subyacente que utiliza esta API mediante la [`mos_getfunction`](#0x50-mos_getfunction) API.

Devuelve:

- `A`: `FRESULT`

Conserva: `HL(U)`, `DE(U)`, `BC(U)`, `IX(U)`

### `0x95`: ffs_dfindnext

Busca el siguiente elemento coincidente en un directorio

Esta llamada a la API se utiliza para buscar el siguiente elemento coincidente en un directorio tras una llamada satisfactoria a [`ffs_dfindfirst`](#0x94-ffs_dfindfirst).  Devolverá el siguiente archivo o directorio que coincida de la misma forma que `ffs_dfindfirst`, pero no requerirá que se vuelvan a pasar las cadenas de ruta y patrón.  Ten en cuenta que, aunque no es un parámetro de esta API, la cadena de patrón pasada a `ffs_dfindfirst` debe conservarse, ya que se utilizará para realizar la búsqueda en las entradas del directorio.

Parámetros:

- `HL(U)`: Puntero a una estructura `DIR`, tal y como se configura mediante [`ffs_dfindfirst`](#0x94-ffs_dfindfirst)
- `DE(U)`: Puntero a una estructura `FILINFO`

Nota: para mayor exhaustividad y comodidad, dado que la API [`ffs_dfindfirst`](#0x94-ffs_dfindfirst) está disponible como función C a través de la API [`mos_getfunction`](#0x50-mos_getfunction), esta API también está disponible como función C.

Devuelve:

- `A`: `FRESULT`

Conserva: `HL(U)`, `DE(U)`

### `0x96`: ffs_stat

Obtiene información del archivo (disponible a partir de MOS 1.03)

Parámetros:

- `HL(U)`: Puntero a una estructura `FILINFO`
- `DE(U)`: Puntero a una cadena de nombre de archivo en C (terminada en cero)

Devuelve:

- `A`: `FRESULT`

Conserva: `HL(U)`, `DE(U)`

Ejemplo:

```
			LD	HL, filinfo				; FILINFO buffer
			LD	DE, filename			; Filename (0 terminated)
			MOSCALL	ffs_stat
			RET

filename:	DB	"example.txt", 0		; The file to read

filinfo:	DS	FILINFO_SIZE			; FILINFO buffer (defined in mos_api.inc)
```

### `0x97`: ffs_unlink

Elimina («desvincula») un archivo o subdirectorio del volumen (requiere MOS 3.0 o superior)

Parámetros:

- `HL(U)`: Puntero a una cadena de ruta de archivo terminada en cero

Devuelve:

- `A`: `FRESULT`

Conserva: `HL(U)`

### `0x98`: ffs_rename

Cambia el nombre y/o mueve un archivo o subdirectorio

Se trata de una función de cambio de nombre «en bruto» que no realiza ninguna resolución de ruta y no admite comodines. Para un comportamiento más sofisticado, debes utilizar la [`mos_ren` API](#0x06-mos_ren).

Parámetros:

- `HL(U)`: Puntero a una cadena de ruta de archivo de origen terminada en cero
- `DE(U)`: Puntero a una cadena de ruta de archivo de destino terminada en cero

Devuelve:

- `A`: `FRESULT`

Conserva: `HL(U)`, `DE(U)`

### `0x99`: ffs_chmod

Esta API no está implementada, ya que la función `f_chmod` de FatFS no es compatible con la configuración actual de la biblioteca FatFS utilizada en MOS.

El objetivo de la función `f_chmod` es modificar los atributos asignados a un archivo o directorio.  Es posible que una futura versión de MOS incluya compatibilidad con esta API.

Devuelve:

- `A`: `23` (No implementado)

### `0x9A`: ffs_utime

Esta API no está implementada, ya que la función `f_utime` de FatFS no es compatible con la configuración actual de la biblioteca FatFS utilizada en MOS.

El objetivo de la función `f_utime` es modificar la marca de tiempo de un archivo o directorio.  Una futura versión de MOS podría incluir compatibilidad con esta API.

Devuelve:

- `A`: `23` (No implementado)# `0x9B`: ffs_mkdir

Crea un nuevo directorio

Parámetros:

- `HL(U)`: Puntero a una cadena de nombre de directorio terminada en cero

Devuelve:

- `A`: `FRESULT`

### `0x9C`: ffs_chdir

Cambia el directorio de trabajo actual

Se recomienda encarecidamente utilizar la [`mos_cd` API](#0x03-mos_cd) en lugar de esta llamada a la API, ya que resolverá automáticamente la ruta por ti. El uso de esta API puede provocar que MOS no entienda el directorio de trabajo actual hasta que se realice una llamada a `mos_cd` o se ejecute una versión del [`CD` comando](./Star-Commands.md#cd).

Parámetros:

- `HL(U)`: Puntero a una cadena de nombre de directorio terminada en cero

Devuelve:

- `A`: `FRESULT`

### `0x9D`: ffs_chdrive

Esta API no está implementada, ya que actualmente ningún ordenador de la plataforma Agon admite múltiples unidades.

### `0x9E`: ffs_getcwd

Obtiene el directorio de trabajo actual (disponible a partir de MOS 2.2.0)

Parámetros:

- `HL(U)`: Puntero a un buffer en el que se almacenará la ruta del directorio
- `BC(U)`: Longitud máxima del buffer

Devuelve:

- `A`: `FRESULT`

Conserva: `HL(U)`, `BC(U)`

### `0x9F`: ffs_mount

Monta un volumen o una tarjeta SD

Aunque esta API tiene parámetros documentados, dado que las configuraciones de hardware actuales de los equipos Agon no admiten múltiples volúmenes ni unidades, se ignorarán todos los parámetros.  Se documentan aquí para completar la información y para permitir una futura ampliación de la API en caso de que se lance un modelo futuro de Agon que sí admita varias tarjetas SD. Para garantizar la compatibilidad futura, se recomienda establecer todos los parámetros en cero.

Parámetros:

- `HL(U)`: Puntero a una estructura FATFS `FATFS` vacía (establecida en cero)
- `DE(U)`: Puntero a una cadena de ruta de volumen terminada en cero (establecida en cero)
- `C`: Byte de opciones (establecido en cero)

Devuelve:

- `A`: `FRESULT`

### `0xA0`: ffs_mkfs

Esta API no está implementada, ya que la función FatFS `f_mkfs` no es compatible con la configuración actual de la biblioteca FatFS utilizada en MOS.

Devuelve:

- `A`: `23` (No implementado)

### `0xA1`: ffs_fdisk

Esta API no está implementada, ya que la función `f_fdisk` de FatFS no es compatible con la configuración actual de la biblioteca FatFS utilizada en MOS.

Devuelve

- `A`: `23` (No implementado)

### `0xA2`: ffs_getfree

Obtiene información sobre el espacio libre en un volumen

Tenga en cuenta que esta llamada no devuelve directamente el número de bytes libres del volumen, sino que devuelve el número de clústeres libres y el tamaño de cada clúster. El número de bytes libres se puede calcular multiplicando estos dos valores entre sí.

Parámetros:

- `HL(U)`: Puntero a una cadena de ruta (lo ideal es que el llamante lo establezca en cero)
- `DE(U)`: Puntero a un bloque de memoria para almacenar el número de clústeres libres, valor de 32 bits
- `BC(U)`: Puntero a un bloque de memoria para almacenar el tamaño de los clústeres; valor de 32 bits

Devuelve:

- `A`: `FRESULT`

Aunque esta API te permite pasar un puntero a una ruta en el registro `HL(U)`, se recomienda establecerlo en `0`, ya que la forma en que MOS utiliza FatFS hace que la ruta no sea necesaria, y es probable que la llamada falle si se proporciona cualquier ruta que no sea una cadena vacía.  Esta llamada a la API también difiere ligeramente de la función subyacente `f_getfree`, que no devuelve directamente el tamaño del clúster, sino que devuelve un puntero a la estructura `FATFS` del volumen, que contendrá el tamaño del clúster.  Dado que la estructura `FATFS` depende de la configuración de FatFS y puede cambiar en futuras versiones de MOS, hemos optado por devolver directamente el tamaño del clúster.

### `0xA3`: ffs_getlabel

Obtiene la etiqueta de un volumen

- `HL(U)`: Puntero a una cadena de ruta (lo ideal es que el llamante lo establezca en cero)
- `DE(U)`: Puntero a un buffer en el que almacenar la etiqueta (por seguridad y para garantizar la compatibilidad futura, debe tener una longitud de 23 bytes)_TRADUCIR_878__: Puntero a un bloque de memoria para almacenar el número de serie del volumen de 32 bits

Devuelve:

- `A`: `FRESULT`

Al igual que con la [`ffs_getfree` API](#0xa2-ffs_getfree), debes establecer el parámetro `HL(U)` en `0`, ya que la forma en que MOS utiliza FatFS hace que la ruta no sea necesaria, y es probable que la llamada falle si se proporciona cualquier ruta que no sea una cadena vacía.

Cabe señalar que esta llamada a la API no incluye un parámetro para el tamaño del buffer en el que se almacenará la etiqueta. Si el buffer no es lo suficientemente grande, es posible que se se sobrescriba.  A partir de MOS 3.0, el tamaño máximo de una etiqueta de volumen es de 12 bytes (11 caracteres más un terminador de cero); sin embargo, con vistas al futuro, se recomienda asegurarse de que el buffer tenga una longitud de 23 bytes.  El motivo es que, en el futuro, podríamos habilitar la compatibilidad con discos que utilicen el sistema de archivos exFAT, el cual admite etiquetas de volumen más largas.

### `0xA4`: ffs_setlabel

Establece la etiqueta de un volumen

Ten en cuenta que la cadena de la etiqueta debe ser una etiqueta de volumen FAT válida, lo que básicamente significa que debe tener 11 caracteres o menos.  Si se establece una etiqueta con una cadena vacía, se eliminará la etiqueta.

Debido al funcionamiento de los sistemas de archivos, es posible que algunas etiquetas sean rechazadas y que algunos caracteres se conviertan a mayúsculas.  La función `f_setlabel` que llama esta API intentará buscar un «prefijo de unidad» en la etiqueta para especificar un número de unidad, pero debido a cómo utilizamos FatFS en MOS, esto no funcionará.  Por lo tanto, no debes incluir un prefijo de unidad en la etiqueta.

Parámetros:

- `HL(U)`: Puntero a una cadena de etiqueta de volumen terminada en cero

Devuelve:

- `A`: `FRESULT`

### `0xA5`: ffs_setcp

Esta API no está implementada, ya que la función `f_setcp` de FatFS no es compatible con la configuración actual de la biblioteca FatFS utilizada en MOS.

El propósito de `f_setcp` es establecer la página de códigos activa para las rutas de los archivos, y esto no está disponible, ya que nuestra configuración de FatFS está limitada a una única página de códigos.  Añadir esta característica aumentaría considerablemente el tamaño de FatFS y, por consiguiente, también el de MOS, lo que casi con toda seguridad superaría el espacio de memoria flash disponible en el eZ80.  Por ello, es muy improbable que esta API se implemente en el futuro.

Devuelve:

- `A`: `23` (No implementado)# `0xA6`: ffs_flseek_p

Mueve el puntero de desplazamiento de lectura/escritura en un archivo

Esta API se puede utilizar para ampliar el tamaño de un archivo, aunque hay que tener en cuenta que los datos del archivo en la parte ampliada serán indefinidos.

Aunque la API [`ffs_flseek`](#0x84-ffs_flseek) puede realizar esencialmente la misma función que esta API, esta es la API preferida para desplazar el desplazamiento actual del puntero de lectura/escritura dentro de un archivo.  Dado que acepta un puntero al valor de desplazamiento de 32 bits, es compatible tanto con el código en modo Z80 como con el código en modo ADL.

Parámetros:

- `HL(U)`: Puntero a una estructura `FIL`
- `DE(U)`: Puntero a un valor de 32 bits que representa el nuevo desplazamiento deseado desde el inicio del archivo

Conserva: `HL(U)`, `BC(U)`

Devuelve:

- `A`: Código de estado

***

## Códigos de estado

Muchas llamadas a la API de MOS devuelven un código de estado en el registro `A`.  En general, estos siguen un conjunto coherente de valores de resultado, con algunas excepciones que se documentan en las llamadas a la API correspondientes.  Los programas y comandos también devuelven un código de estado al finalizar su ejecución.  Si utilizas MOS 3, el valor del código de estado se puede capturar en una variable del sistema si el comando o programa se ejecuta mediante el comando [`try` command](./Star-Commands.md#try).

Las llamadas a la API que, según se indica más arriba, devuelven un valor `FRESULT` devuelven un código de estado de la biblioteca FatFS.  Estos se corresponden directamente con los códigos de estado del 0 al 19 de la tabla siguiente.

Los códigos de estado se pueden convertir en una cadena legible para el usuario mediante la llamada a la API [`mos_getError`](#0x0f-mos_geterror).

Los posibles códigos de estado son los siguientes:

| Código | Mensaje de error | Descripción |
| ---- | ------------------- | ----------- |
| 0    | OK | La llamada se ha realizado con éxito (nota: esto no se mostrará al ejecutar un programa o un comando «star») |
| 1	   | Error al acceder a la tarjeta SD | Se ha producido un error al intentar acceder a la tarjeta SD |
| 2    | Error interno | Se ha producido un error interno. Por lo general, si es posible, se indicará un error más específico |
| 3    | Fallo de la tarjeta SD | La tarjeta SD ha fallado |
| 4    | No se ha encontrado el archivo | No se ha podido encontrar el archivo |
| 5    | No se ha encontrado la ruta | No se ha podido encontrar la ruta |
| 6    | Nombre de ruta no válido | El nombre de la ruta no es válido |
| 7    | Acceso denegado o directorio lleno | No se ha podido guardar un archivo en un directorio, ya sea por un error de acceso o porque hay demasiados archivos en el directorio |
| 8    | Acceso denegado | No se puede acceder a un archivo o directorio porque no es legible |
| 9    | Objeto de archivo/directorio no válido | Se trata de un error interno del sistema de archivos |
| 10   | La tarjeta SD está protegida contra escritura | No se puede escribir en la tarjeta SD, ya que está protegida contra escritura |
| 11   | El número de unidad lógica no es válido | Se trata de un error interno del sistema de archivos, que no debería producirse |
| 12   | El volumen no tiene área de trabajo | Se trata de un error interno del sistema de archivos |
| 13   | No hay ningún volumen FAT válido | La tarjeta SD no contiene un volumen con formato FAT que tu Agon pueda reconocer |
| 14   | Se ha producido un error durante mkfs | Se trata de un error interno del sistema de archivos |
| 15   | Tiempo de espera del volumen agotado | Se ha producido un problema al intentar acceder a tu tarjeta SD |
| 16   | Volumen bloqueado | No se puede escribir en el volumen FAT |
| 17   | No se ha podido asignar el buffer de trabajo de LFN | Se trata de un error interno del sistema de archivos |
| 18   | Demasiados archivos abiertos | Se produce cuando se han abierto demasiados archivos distintos |
| 19   | Parámetro no válido | Un parámetro del comando o de la API es incorrecto |
| 20   | Encomando no válido | El comando no se ha reconocido ni se ha encontrado en el disco |
| 21   | Ejecutable no válido | Un programa ejecutable no tiene un conector válido |
| 22   | Sin memoria | O bien MOS se ha quedado sin memoria interna, o bien el buffer proporcionado a una API no era lo suficientemente grande |
| 23   | No implementado | La llamada a la API no está implementada en esta versión de MOS |
| 24   | La carga se solapa con el área del sistema | Se ha impedido la carga del archivo para evitar que se solape con la memoria del sistema |
| 25   | Cadena incorrecta | Se ha encontrado una cadena incorrecta o incompleta |
| 26   | Demasiada profundidad | Se han detectado demasiados comandos anidados<br>Esto suele deberse a una definición defectuosa [alias](./System-Variables.md#command-aliases), incluyendo [tipos de carga/ejecución de archivos](./System-Variables.md#file-type-variables) |

Tenga en cuenta que Quark MOS 1.04 solo devuelve los códigos de estado del 0 al 21.  La serie de versiones MOS 2.x añadió los códigos de estado del 22 al 25, y MOS 3.0 añadió el código de estado 26.  

## Información sobre el estado del sistema (SysVars) {#sysvars}

El comando de la API de MOS [mos_sysvars](#0x08-mos_sysvars) devuelve un puntero a la base de las SysVars de MOS (variables de estado del sistema/) en IXU como un puntero de 24 bits.  Estas son diferentes de las [Variables del sistema](./System-Variables.md), que pueden utilizarse en comandos y scripts, por lo que a estas variables internas de estado del sistema MOS se las suele denominar simplemente «sysvars».

Las siguientes sysvars están disponibles en [mos_api.inc](#rst):

```
; SysVars (System State Information) indexes for api_sysvars
; Index into _sysvars in globals.asm
;
sysvar_time:			EQU	00h	; 4: Clock timer in centiseconds (incremented by 2 every VBLANK)
sysvar_vpd_pflags:		EQU	04h	; 1: Flags to indicate completion of VDP commands
sysvar_keyascii:		EQU	05h	; 1: ASCII keycode, or 0 if no key is pressed
sysvar_keymods:			EQU	06h	; 1: Keycode modifiers
sysvar_cursorX:			EQU	07h	; 1: Cursor X position
sysvar_cursorY:			EQU	08h	; 1: Cursor Y position
sysvar_scrchar:			EQU	09h	; 1: Character read from screen
sysvar_scrpixel:		EQU	0Ah	; 3: Pixel data read from screen (R,B,G)
sysvar_audioChannel:	EQU	0Dh	; 1: Audio channel
sysvar_audioSuccess:	EQU	0Eh	; 1: Audio channel note queued (0 = no, 1 = yes)
sysvar_scrWidth:		EQU	0Fh	; 2: Screen width in pixels
sysvar_scrHeight:		EQU	11h	; 2: Screen height in pixels
sysvar_scrCols:			EQU	13h	; 1: Screen columns in characters
sysvar_scrRows:			EQU	14h	; 1: Screen rows in characters
sysvar_scrColours:		EQU	15h	; 1: Number of colours displayed
sysvar_scrpixelIndex:	EQU	16h	; 1: Index of pixel data read from screen
sysvar_vkeycode:		EQU	17h	; 1: Virtual key code from FabGL
sysvar_vkeydown			EQU	18h	; 1: Virtual key state from FabGL (0=up, 1=down)
sysvar_vkeycount:		EQU	19h	; 1: Incremented every time a key packet is received
sysvar_rtc:				EQU	1Ah	; 8: Real time clock data
sysvar_keydelay:		EQU	22h	; 2: Keyboard repeat delay
sysvar_keyrate:			EQU	24h	; 2: Keyboard repeat rate
sysvar_keyled:			EQU	26h	; 1: Keyboard LED status
sysvar_scrMode:			EQU	27h	; 1: Screen mode (from MOS 1.04)
sysvar_rtc_enable:		EQU 28h ; 1: RTC enable status (from MOS 2.0.0)
sysvar_mouseX:			EQU 29h ; 2: Mouse X position
sysvar_mouseY:			EQU 2Bh ; 2: Mouse Y position
sysvar_mouseButtons:	EQU 2Dh ; 1: Mouse left+right+middle buttons (bits 0-2, 0=up, 1=down)
sysvar_mouseWheel:		EQU 2Eh ; 1: Mouse wheel delta
sysvar_mouseXDelta:		EQU 2Fh ; 2: Mouse X delta
sysvar_mouseYDelta:		EQU 31h ; 2: Mouse Y delta
```

Ejemplo: Lectura de un código de tecla virtual en modo ADL (24 bits):
```
		MOSCALL	mos_getkey
		LD	A, (IX + sysvar_vkeycode)	; Load A with the virtual keycode from FabGL
```

Ejemplo: Lectura de un código de tecla virtual en modo Z80 (16 bits):
```
		MOSCALL	mos_getkey
		LD.LIL	A, (IX + sysvar_vkeycode)	; Load A with the virtual keycode from FabGL
```

### Bits de control del VDP (vdpflags)
Los bits para manipular las banderas de `sysvar_vpd_pflags` se definen en el MOS `equs.inc`. Sus nombres son relativamente intuitivos, ya que describen la categoría de actualización a la que cada uno está relacionado. Los bits asignados se definen de la siguiente manera:
```
VDPP_FLAG_CURSOR:	EQU		00000001b
VDPP_FLAG_SCRCHAR:	EQU		00000010b
VDPP_FLAG_POINT:	EQU		00000100b
VDPP_FLAG_AUDIO:	EQU		00001000b	
VDPP_FLAG_MODE:		EQU		00010000b
VDPP_FLAG_RTC:		EQU		00100000b
VDPP_FLAG_MOUSE:	EQU		01000000b
```

### Reloj en tiempo real {#sysvar_rtc}

Por motivos de eficiencia, los datosse almacenan en un formato comprimido, utilizando subconjuntos de bits dentro de los 8 bytes de los datos de `sysvar_rtc`.  A partir de MOS 3 se proporciona una API que permite descomprimir [mos_unpackrtc](#0x23-mos_unpackrtc) en un buffer, en un formato más intuitivo y fácil de usar. MOS utiliza la siguiente función en C para descomprimir los datos del RTC en un objeto `vdp_time_t`:
```c
void rtc_unpack(UINT8 * sysvar_rtc, vdp_time_t * t) {
	UINT32	d = *(UINT32 *)sysvar_rtc;

	t->month =		(d & 0x0000000F);		// uint32_t month : 4; 		00000000 00000000 00000000 0000xxxx : 00 00 00 0F >> 0
	t->day =		(d & 0x000001F0) >> 4;	// uint32_t day : 5;		00000000 00000000 0000000x xxxx0000 : 00 00 01 F0 >> 4
	t->dayOfWeek = 	(d & 0x00000E00) >> 9;	// uint32_t dayOfWeek : 3;	00000000 00000000 0000xxx0 00000000 : 00 00 0E 00 >> 9
	t->dayOfYear = 	(d & 0x001FF000) >> 12;	// uint32_t dayOfYear : 9;	00000000 000xxxxx xxxx0000 00000000 : 00 1F F0 00 >> 12
	t->hour = 		(d & 0x03E00000) >> 21;	// uint32_t hour : 5;		000000xx xxx00000 00000000 00000000 : 03 E0 00 00 >> 21
	t->minute =		(d & 0xFC000000) >> 26;	// uint32_t minute : 6;		xxxxxx00 00000000 00000000 00000000 : FC 00 00 00 >> 26

	t->second = sysvar_rtc[4];
	t->year = (char)sysvar_rtc[5] + 1980;
}
```

Estos datos deltambién están disponibles para programas, scripts y la línea de comandos a través de [variables del sistema](./System-Variables.md#time-and-date).
