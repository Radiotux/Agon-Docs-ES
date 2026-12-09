# Variables del sistema

Las variables del sistema son variables globales que almacenan diversos ajustes relacionados con diferentes partes del entorno actual del sistema operativo. MOS admite varios tipos de variables del sistema, y el sistema las utiliza de diversas formas.

Las aplicaciones y los programas pueden utilizar las variables de sistema para sus propias necesidades. MOS proporciona dos llamadas a la API que permiten leer y escribir variables desde el código de la aplicación, y la línea de comandos también cuenta con varios comandos que hacen uso de las variables de sistema.

Las variables de sistema son una nueva característica añadida a MOS 3.0.


## Tipos de variables de sistema

Las variables de sistema pueden ser de varios tipos de datos diferentes. A continuación se enumeran los tipos de variables de sistema compatibles con MOS:

| Tipo | Descripción | Cómo establecer | Cómo eliminar |
|------|-------------|------------|--------------|
| Cadena | Una cadena de caracteres | [`*Set`](./Star-Commands.md#set) | [`*Unset`](./Star-Commands.md#unset) |
| Entero | Enteros de tres bytes | [`*SetEval`](./Star-Commands.md#seteval) | [`*Unset`](./Star-Commands.md#unset) |
| Macros | Las macros son cadenas que pueden expandirse, pasando por el mecanismo GSTrans, cuando se leen | [`*SetMacro`](./Star-Commands.md#setmacro) | [`*Unset`](./Star-Commands.md#unset) |
| Código | Se llamará a una rutina de código máquina cuando se lea o se establezca la variable. Esto permite al sistema operativo ofrecer un comportamiento más sofisticado, como el acceso a datos del reloj en tiempo real | n/a | n/a |

La línea de comandos utiliza el mecanismo GSTrans de diversas formas.  Por ejemplo, al establecer una variable del sistema mediante el comando [`*Set`](./Star-Commands.md#set), el valor de la cadena en la línea de comandos se pasará primero por el mecanismo GSTrans, lo que permite que las variables se expandan en la cadena antes de que se establezca la variable.  El comando [`*Echo`](./Star-Commands.md#echo) también utiliza el mecanismo GSTrans, lo que permite que las variables se expandan en la cadena que se muestra en pantalla.


## Denominación de las variables del sistema

Los usuarios pueden nombrar sus variables del sistema como deseen, pero hay algunas limitaciones que deben tenerse en cuenta.

- No se recomienda utilizar nombres compuestos exclusivamente por números, ya que esto puede causar dificultades en las operaciones de GSTrans a la hora de buscar una variable.  Por ejemplo, GSTrans siempre interpretará `<123>` como el carácter ASCII con el valor 123, en lugar de buscar el nombre como una variable.
- Al definir una variable, se conserva el uso de mayúsculas y minúsculas del nombre; sin embargo, la búsqueda de variables no distingue entre mayúsculas y minúsculas.  Esto significa que `MyVar` y `myvar` se consideran la misma variable.
- Los nombres pueden contener prácticamente cualquier carácter que no sea un espacio ni un carácter de control
- Al buscar variables, se pueden utilizar los caracteres comodín `#` y `*`.  `#` coincidirá con cualquier carácter único, y `*` coincidirá con cualquier número de caracteres.

Por defecto, las variables del sistema de MOS siguen una convención de nomenclatura en la que la variable se nombra, a grandes rasgos, con el formato `Class$VariableName`.  No es obligatorio seguir esta convención, pero hacerlo puede ayudar a mantener tus variables organizadas.


## Variables de ruta

Las variables cuyo nombre sigue el formato `Name$Path` se consideran variables de ruta.  Al cargar o ejecutar un archivo, MOS admite anteponer a los nombres de archivo una ruta y dos puntos.  Supongamos que tenemos una variable llamada `Foo$Path`, cuyo valor está establecido en `/home/foo/`.  Si intentas cargar un archivo llamado `Foo:Bar`, el sistema buscará el archivo `/home/foo/Bar`.

Las variables de ruta pueden contener varias rutas de búsqueda, separadas por comas.  Por ejemplo, si `Foo$Path` está establecida en `/home/foo/,/home/bar/`, el sistema buscará `Foo:Bar` en `/home/foo/Bar` y en `/home/bar/Bar`, y abrirá el primero que encuentre.  Si el archivo no se encuentra en ninguna de las rutas y se ha abierto para su creación o actualización, el sistema creará el archivo en la primera ruta de la lista.

Es importante tener en cuenta que los directorios utilizados en las variables de ruta deben terminar con un carácter `/`. Si se omite, el sistema no podrá encontrar archivos en ese directorio.  Por ejemplo, si `Foo$Path` se establece en `/home/foo`, el sistema buscará `Foo:Bar` en `/home/fooBar`, lo cual es poco probable que sea correcto.

### Variables de ruta del sistema: `Run$Path` y `Moslet$Path` {#system-path-variables}

El sistema MOS utiliza dos variables de ruta, a las que asigna valores por defecto al iniciarse.  Estas son `Run$Path` y `Moslet$Path`.

La variable `Moslet$Path` se utiliza para identificar el directorio donde se encuentran los programas «moslet».  Por defecto, se establecerá en `/mos/`.  Los «moslets» se diferencian de los programas normales en que están escritos para cargarse y ejecutarse desde una ubicación de memoria diferente, lo que normalmente debería permitir su uso mientras se está ejecutando otro programa.  Su finalidad es, esencialmente, permitir que se añadan nuevos comandos «star» a MOS.  Cuando ejecutas un programa, el sistema utilizará esta variable para comprobar si el programa que intentas ejecutar es un «moslet» y, de ser así, cargará el «moslet» y lo ejecutará en el espacio de memoria del «moslet».

La variable `Run$Path` se utiliza para identificar los directorios en los que la línea de comandos debe buscar al intentar ejecutar un programa. Por defecto, es una variable de macro establecida en `<Moslet$Path>, ./, /bin/`, que proporciona la misma ruta de búsqueda predeterminada para ejecutar programas que MOS 2.

Estas variables pueden redefinirse para permitirle cambiar la ubicación en la que el sistema busca moslets y programas para ejecutar.


## Variables de aplicación

Por convención, las variables de aplicación se nombran con el formato `App$VariableName`, donde `App` es el nombre de la aplicación a la que está asociada la variable.  Esto ayuda a evitar conflictos entre variables que tienen fines similares para diferentes aplicaciones.

Si una aplicación se inicia mediante un archivo `obey`, a menudo el archivo «obey» establecerá una variable con el formato `App$Dir` o `App$Path` para indicar el directorio en el que se encuentra el programa, que este podrá utilizar para localizar sus recursos.  Normalmente, esto se consigue con un comando como `set App$Dir <Obey$Dir>`.


## Alias de comandos

Si se configura una variable de sistema con el formato `Alias$Name`, se creará un nuevo alias de comando que podrá utilizarse desde la línea de comandos con el nombre indicado.  Por ejemplo, se podría añadir un nuevo comando `Mode` utilizando `*set Alias$Mode vdu 22 %0`. Esto permitiría ejecutar el comando `mode 1` para cambiar el modo de pantalla al modo 1.  El comando se expandirá a `vdu 22 1` cuando se ejecute.

Al intentar interpretar un comando, el intérprete de comandos de MOS comprueba primero si hay alias.  Al igual que con los comandos normales, la coincidencia del nombre del comando no distingue entre mayúsculas y minúsculas, y el comando se puede abreviar con un carácter `.`.  Así pues, si has definido el alias de comando `Mode` anteriormente y no hay otros alias que empiecen por `m`, entonces `*m. 1` se interpretará como `*mode 1`.  Solo si no se encuentra ningún alias que coincida, el sistema buscará un comando integrado que coincida.

La resolución de alias se puede desactivar anteponiendo al comando el carácter [`%`](./Star-Commands.md#skip-aliases).  Así, `*%m.` omitirá la resolución de alias y ejecutará el primer comando integrado que coincida con `m.`, que en MOS 3.0 sería el [`Mem`](./Star-Commands.md#mem).  Desactivar la resolución de alias puede resultar útil en archivos de script para garantizar que se ejecuta el comando esperado y no un alias que el usuario haya podido definir.

Los alias admiten [la sustitución de argumentos](Argument-Substitution.md).  Cualquier argumento no utilizado (más allá del último argumento utilizado) se añadirá automáticamente al final del comando resultante.

Un alias puede incluir varios comandos, separados por caracteres de retorno de carro (`|M`).  Si falla un comando de una secuencia de alias, el resto de los comandos no se ejecutarán y se notificará el error.

Dado que un alias añade cualquier argumento no utilizado al final del comando, el ejemplo anterior para un comando `mode` es, en realidad, erróneo.  Mientras que `mode 1` daría lugar a un comando `vdu 22 1`, `mode 1 2 3 4` daría lugar al comando `vdu 22 1 2 3 4`, que técnicamente sigue siendo un comando VDU válido, pero enviaría 3 bytes adicionales al VDP, ejecutando los comandos `VDU 2`, los comandos `VDU 3` y `VDU 4` (activar impresora, desactivar impresora y «escribir texto en el cursor de texto»), y es poco probable que ese sea el comportamiento deseado.  Por lo tanto, una versión mejor del comando sería `*set Alias$Mode vdu 22 %0|M#`.  Esto divide el alias en dos comandos separados: el primero es un `vdu 22` que pasa el primer argumento, y el segundo comando será un `#` seguido de todos los demás argumentos.  El intérprete de comandos considera que los comandos que comienzan por `#` son comentarios y los ignora.

### Alias de tipo «cargar/ejecutar archivo» {#file-type-variables}

Las variables del sistema se utilizan para definir cómo deben cargarse o ejecutarse determinados archivos al utilizar los comandos `LoadFile` o `RunFile`.  Además, la CLI de MOS 3 utilizará alias de tipo de ejecución para determinar cómo ejecutar un archivo si el usuario introduce un nombre de archivo sin un comando precedente.

Las variables de tipo de carga y ejecución son un tipo especial de [alias de comando](#command-aliases) con nombres en el formato `Alias$@LoadType_extension` o `Alias$@RunType_extension`, donde `extension` coincide con la extensión del sistema de archivos para ese tipo de archivo.  Al igual que los alias de comando, estos admiten [la sustitución de argumentos](Argument-Substitution.md). El sistema define algunos de estos alias de forma predeterminada.

Si se intenta cargar o ejecutar un archivo con una extensión que no tiene un alias correspondiente (utilizando `LoadFile` o `RunFile`), se producirá un error `Invalid command`.

El sistema asignará a una variable denominada `LastFile$Run` o `LastFile$Load` la expansión del alias que se utilizó para ejecutar o cargar el archivo.  Esto puede resultar útil para la depuración, ya que permite ver exactamente qué comando (o secuencia de comandos) se ejecutó al cargar o ejecutar el archivo.

Dado que los alias de carga y ejecución son, en esencia, un tipo especial de alias de comando, funcionan de la misma manera que los demás alias.  Por lo tanto, también pueden contener varios comandos, separados por caracteres de retorno de carro (`|M`), y añadirán automáticamente cualquier argumento no utilizado al final de la cadena de comando expandida.

MOS 3.0 contiene algunos tipos de carga y ejecución de archivos integrados.  Estos son:

| Tipo de variable | Extensión de archivo | Definición | Descripción |
|---------------|----------------|------------|-------------|
| `Alias$@LoadType_bin` | `.bin` | `Load %*0` | Cargar un archivo binario |
| `Alias$@LoadType_obey` | `.obey` | `Type %*0` | Muestra en pantalla el contenido de un archivo «obey» |
| `Alias$@RunType_bas` | `.bas` | `BBCBasic %*0` | Ejecuta un programa de BBC BASIC en formato de texto * |
| `Alias$@RunType_bbc` | `.bbc` | `BBCBasic %*0` | Ejecuta un programa en BBC BASIC * |
| `Alias$@RunType_bin` | `.bin` | `RunBin %*0` | Ejecutar un archivo binario |
| `Alias$@RunType_exec` | `.exec` | `Exec %*0` | Ejecutar un script utilizando el comando `*exec` |
| `Alias$@RunType_obey` | `.obey` | `Obey %*0` | Ejecutar un script utilizando el comando `*obey` |

\* Los alias para ejecutar BBC BASIC dan por hecho que existe un ejecutable `BBCBasic.bin` en tu [ruta de ejecución](#system-path-variables) actual. A menudo se trata de la versión básica de BASIC para Z80.  Si deseas utilizar la versión eZ80 de BASIC, o BASIC V, puedes cambiar el nombre de su ejecutable a `BBCBasic.bin` o redefinir las variables `Alias$@RunType_bas` y `Alias$@RunType_bbc` para que apunten al ejecutable correcto.  Por ejemplo, si tienes una copia de BBC BASIC V en tu ruta de ejecución actual, con un ejecutable llamado `BBCBasicV.bin`, podrías utilizar los siguientes comandos para redefinir los alias:

```
*set Alias$@RunType_bas BBCBasicV %*0
*set Alias$@RunType_bbc BBCBasicV %*0
```

Es habitual que los [scripts de arranque](../MOS.md#boot-script) configuren variables de tipo de carga y ejecución para añadir compatibilidad con otros tipos de archivo o modificar el comportamiento predeterminado.


## CLI

### `CLI$Prompt`

El indicador de comandos que muestra la CLI de MOS se define mediante la variable denominada `CLI$Prompt`.  De forma predeterminada, se trata de una macro configurada como `<Current$Dir> *` para que coincida con el indicador predeterminado a partir de MOS 2.2.  El indicador se puede cambiar por el que se desee y, si se configura como una macro, puede incluir variables que se expandirán cuando se muestre el indicador.

Si desactivas la variable `CLI$Prompt`, el sistema volverá a mostrar la línea de comandos predeterminada, que es `*`.

Por ejemplo, para configurar que tu indicador se muestre en amarillo sobre fondo negro, y que los comandos vuelvan a aparecer en blanco sobre fondo negro, puedes añadir la siguiente línea a tu [script de arranque](../MOS.md#boot-script):

```
setmacro CLI$Prompt <17><128><17><11><Current$Dir> *<17><15>
```

Ten en cuenta que el cambio de indicador anterior depende de que se utilicen los colores predeterminados, en los modos de 16 o 64 colores. En los modos de 2 o 4 colores, el indicador aparecerá en blanco sobre fondo negro. Funciona aprovechando el mecanismo GSTrans, que interpreta las entradas `<123>` como caracteres literales que deben enviarse. Esto significa que la primera parte del nuevo indicador es equivalente a `vdu 17 128 17 11`, y tras el `*`, el final es equivalente a `vdu 17 15`.


### `CLI$AutoPaged` {#autopaged}

Al establecer la variable `CLI$AutoPaged` en cualquier valor, se activará la función de paginación automática de la CLI, si utilizas VDP 2.14.0 o posterior, mediante [activando temporalmente el modo de paginación](../vdp/System-Commands.md#vdu-23-0-9a).  De forma predeterminada, esta variable no está configurada.

Cuando se configura esta variable, los comandos que pueden generar una gran cantidad de salida utilizarán automáticamente el «modo de paginación» de VDP para la salida.  Esto significa que la salida se detendrá tras mostrar una página de texto y continuará cuando el usuario pulse la tecla «Shift».  Este comportamiento se aplica específicamente a [`*Dir`](./Star-Commands.md#dir) (y sus diversos alias), [`*Help`](./Star-Commands.md#help), [`*Show`](./Star-Commands.md#show) y [`*Type`](./Star-Commands.md#type).  Otros comandos que podrían generar una gran cantidad de salida, como la ejecución de un programa o un script, no utilizan explícitamente esta función para permitir que el usuario controle la salida.

La paginación automática se aplica tanto si se utiliza la línea de comandos de MOS como si se ejecutan comandos de MOS a través de otros medios, como la API [`mos_oscli`](./API.md#0x10-mos_oscli) o mediante un comando desde un programa de BBC BASIC.

La compatibilidad con esta variable se añadió en MOS 3.0.1. En MOS 3.0.0, el sistema siempre utilizaba la paginación automática y esta función no se podía desactivar.

Para habilitar automáticamente el modo paginado para la CLI, puedes añadir la siguiente línea a tu [script de arranque](../MOS.md#boot-script):

```
*set CLI$AutoPaged 1
```


## Archivos «obey»: `Obey$Dir` {#obey-files}

Cuando se ejecuta un archivo «obey» con el comando `obey`, el sistema establece la variable `Obey$Dir` en el directorio en el que se encuentra dicho archivo. El archivo «obey» puede utilizar esta variable para localizar los recursos que necesita para ejecutarse.

Cabe señalar que la variable `Obey$Dir` no incluirá el carácter `/` al final, por lo que, si la utilizas para construir una ruta de acceso a un archivo, deberás añadir tú mismo el carácter `/`.  Por ejemplo, si tienes un archivo «obey» ubicado en `/home/foo/` y deseas que, desde ese archivo, se ejecute un programa llamado `foo.bin` ubicado en el mismo directorio, tu script debería utilizar el comando `*RunBin <Obey$Dir>/foo.bin`.

## Hora y fecha: `Sys$Date`, `Sys$Time` y `Sys$Year` {#time-and-date}

MOS proporciona tres variables de sistema que muestran la información actual del reloj en tiempo real. Estas son `Sys$Date`, `Sys$Time` y `Sys$Year`.  La variable de fecha tiene el formato `Day, n Mon`. Es posible configurar estas variables, y el reloj en tiempo real debería actualizarse en consecuencia. La excepción a esto es la configuración de `Sys$Date` si el valor no puede interpretarse como una fecha válida.

La información del reloj en tiempo real también se puede mostrar y actualizar mediante el comando [`*Time`](./Star-Commands.md#time)


## Teclas de acceso rápido: `Hotkey$<n>` {#hotkeys}

Las definiciones de teclas de acceso rápido se almacenan como variables del sistema en el formato `Hotkey$n`, donde `n` es un número del 1 al 12 que se corresponde con las teclas F1-F12 del teclado.  Las teclas de acceso rápido también se pueden definir mediante el comando [`*Hotkey`](./Star-Commands.md#hotkey).

Las definiciones de teclas de acceso rápido admiten [sustitución de argumentos](Argument-Substitution.md).  Los argumentos no utilizados se descartan.

Si una definición de tecla de acceso rápido se establece como una variable de macro (utilizando [`SetMacro`](./Star-Commands.md#setmacro)), el sistema expandirá la macro cuando se pulse la tecla de acceso rápido.

Una definición de tecla de acceso rápido que termine con un carácter de retorno de carro (`|M`) pulsará automáticamente la tecla de retorno de carro al pulsar la tecla de acceso rápido.  Cuando se utiliza en una CLI, esto significa que el comando se ejecutará de inmediato.  Las teclas de acceso rápido configuradas mediante el comando [`*Hotkey`](./Star-Commands.md#hotkey)] añadirán automáticamente un retorno de carro al final del comando.

En MOS 3.0, aunque una variable de tecla de acceso rápido puede contener técnicamente varias líneas, separadas por `|M`, el sistema solo utilizará la primera línea de la variable y el resto se descartará. Esta limitación se debe al funcionamiento del editor de líneas de MOS.

Si deseas crear una tecla de acceso rápido que pueda ejecutar una secuencia de comandos, tienes dos opciones.  En primer lugar, podrías crear un archivo «obey» y definir una tecla de acceso rápido para ejecutar dicho archivo pasando todos los argumentos.  Como alternativa, podrías definir un alias de comando capaz de ejecutar una secuencia de comandos y definir una tecla de acceso rápido para utilizar ese alias.  Ten en cuenta que ambas opciones solo son adecuadas para ejecutar varios comandos de MOS y no pueden utilizarse para entradas de varias líneas en otros entornos, como la línea de comandos de BBC BASIC.

Es posible que en una futura versión de MOS se añada la compatibilidad con varios comandos en una tecla de acceso rápido.


## Sistema

Como se ha señalado anteriormente, MOS proporciona varias variables de «sistema» que permiten acceder a la información del sistema y controlar el comportamiento de MOS.

Otras dos variables de sistema son la variable `Console` y la variable `Keyboard`.  Se trata de dos variables especiales de solo escritura que activan o desactivan el «modo consola» y establecen la distribución actual del teclado, respectivamente.  Estas variables reciben este nombre para que sean compatibles con versiones anteriores de MOS.


## Códigos de retorno

Cuando un comando o programa finaliza su ejecución, MOS establece la variable numérica `Sys$ReturnCode` para indicar si el programa se ha ejecutado con éxito o ha fallado.  Esta variable se establece en 0 si el programa se ha ejecutado correctamente, y en un valor distinto de cero si el programa ha notificado un error.

El comando `Try` también se puede utilizar para ejecutar un comando y establecer la variable de sistema `Try$ReturnCode` con el código de retorno de dicho comando.  Si se produce un error, la variable `Try$Error` también se establecerá con el mensaje de error. Esto puede resultar útil en archivos de script para detectar errores y tomar las medidas adecuadas.  La ejecución de comandos sin utilizar el comando `Try` dentro de un archivo de script (ejecutado mediante `exec` o `obey`) que fallen provocará que el script deje de ejecutarse.  A continuación, puedes utilizar el comando `if` para comprobar el código de retorno y tomar las medidas adecuadas.


