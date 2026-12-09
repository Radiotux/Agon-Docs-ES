# Comandos MOS

MOS contiene una serie de comandos integrados que siempre están disponibles en la CLI de MOS. A veces se les denomina «comandos estrella» porque el intérprete de la línea de comandos de MOS ha utilizado históricamente el carácter `*` como indicador de comando, y, además, estos comandos se pueden utilizar desde dentro de BBC BASIC anteponiéndoles un carácter `*`.

Los comandos de MOS no distinguen entre mayúsculas y minúsculas, y se pueden abreviar con un punto `.`.  Por ejemplo, `Delete myfile`, `DELETE myfile` y `DEL. myfile` son todos equivalentes.  Cuando se abrevia un comando, se utiliza el primer comando que coincida, por lo que, aunque haya varios comandos que empiecen por `C`, al escribir `C.` se ejecutará el comando `CAT`.  Los comandos que admiten varios parámetros esperan que dichos parámetros estén separados por espacios.

Debes tener en cuenta que, a lo largo de las distintas versiones de MOS, las abreviaturas de los comandos pueden cambiar, ya que pueden añadirse nuevos comandos.  Al escribir archivos de script o al utilizar comandos en programas de BBC BASIC, se recomienda utilizar el nombre completo del comando para evitar posibles problemas derivados de los cambios en las abreviaturas de los comandos.

Los comandos que esperan un número, por defecto, esperan que dicho número se introduzca en formato decimal. Para especificar un número hexadecimal, antepónle un símbolo «&» `&`. Por ejemplo, `*JMP &8000` saltará a la dirección `&8000`.

MOS 3 amplía la compatibilidad con números en la CLI, permitiendo que se introduzcan en otros formatos. Los números hexadecimales pueden especificarse con el prefijo `0x` o con el sufijo `h`.  También se pueden utilizar números en cualquier base numérica del 2 al 36 anteponiendo al número la base (en decimal), seguida de un guión bajo y, a continuación, el número.  Por ejemplo, `2_111` indica el número binario `111` (7 en decimal), `16_41` es el número hexadecimal `41` (65 en decimal), y `8_72` es el número octal `72` (58 en decimal).

Para facilitar la tarea a los usuarios procedentes de otros sistemas, varios comandos tienen alias incorporados; por ejemplo, [`Delete`](#delete) y [`Erase`](#erase) son equivalentes.  Los alias se enumeran en las descripciones de los comandos que figuran a continuación.

A partir de MOS 3.0, MOS también admite [alias definidos por el usuario](System-Variables.md#command-aliases).  Por motivos de compatibilidad, se mantienen los alias existentes admitidos en MOS 2.  MOS 3.0 también permite el uso de [variables del sistema](System-Variables.md) en la línea de comandos.  Para obtener información sobre cómo se interpretan y expanden las variables en los comandos, consulta el [`echo` comando](#echo).  También se ha incluido ahora la compatibilidad con [rutas de archivos personalizadas](System-Variables.md#path-variables) en los comandos, que pueden utilizarse en cualquier comando que requiera un nombre de archivo o de directorio, también se incluye ahora.

A continuación se describen los distintos comandos que admite MOS.  Los parámetros de los comandos se describen entre corchetes angulares `<param>` y los parámetros opcionales se indican entre corchetes `[<param>]` o `[-flag]`, y los parámetros alternativos se muestran a ambos lados de un carácter `|`.

Cualquier comando que requiera una dirección de memoria esperará un valor de dirección de 24 bits.

Los comandos disponibles en MOS son los siguientes:

## '#' {#comentario-almohadilla}

Sintaxis: `*#<text>`

El intérprete de comandos ignora cualquier comando que comience con un carácter `#`. Esto se puede utilizar para añadir comentarios a un archivo de script o para desactivar un comando en un script sin eliminarlo.

La compatibilidad con comentarios mediante `#` se añadió en MOS 2.2.0.

## `| ` {#comentario-barra vertical}

Sintaxis: `*| <text>`

El intérprete de comandos ignorará cualquier comando que comience con el carácter `|` seguido de un espacio.  Al igual que con [`#`](#comment-hash), esto se puede utilizar para añadir comentarios a un archivo de script o para desactivar un comando en un script sin eliminarlo.

La compatibilidad con comentarios mediante `| ` se añadió en MOS 3.0.

## `%` {#skip-aliases}

Sintaxis: `*%<command>`

Al anteponer el carácter `%` a cualquier comando, el intérprete de comandos omite la resolución del alias del comando [](System-Variables.md#command-aliases)].  Esto significa, por ejemplo, que se podría redefinir un comando interno de MOS con un alias, pero hacer que el alias se asegure de utilizar el comando original.  Nota: a diferencia de otros comandos, no se requiere ningún espacio después del carácter `%`.

Esta función se añadió en MOS 3.0.

## `.` (punto)

Sintaxis: `*. [-l] [-a] [-s] [-v] [<path>]` (Alias de `Cat`)

Este comando es un alias del comando [`Cat`](#cat)].  Consulta el comando `Cat` para obtener más información sobre cómo funciona este comando y las opciones que admite.

## `Cat`

Sintaxis: `*Cat [-l] [-a] [-s] [-v] [<path>]` (Entre los alias se incluyen `Dir` y `.`)

El comando «Catalogue», que muestra un listado del directorio actual o del directorio situado en la ruta indicada.

Antes de la versión 2.2.0 de MOS, este comando no admitía ninguna bandera y siempre mostraba un listado detallado de todos los archivos de un directorio, que incluye la fecha y hora de modificación, el tamaño y el nombre del archivo.

A partir de la versión 2.2.0 de MOS, se muestra por defecto un listado breve. MOS 3.0 ocultará, por defecto, los archivos ocultos y de sistema en los listados de directorios.

Las banderas (flags) admitidas por el comando `Cat` son las siguientes:

- `-l`: Muestra la lista detallada del directorio, que incluye el tamaño del archivo y la fecha y hora de la última modificación; introducida en MOS 2.2.0
- `-a`: Muestra los archivos ocultos; introducida en MOS 3.0
- `-s`: Muestra los archivos de sistema, introducida en MOS 3.0
- `-v`: Oculta la información del volumen, introducida en MOS 3.0

Al ejecutar MOS 3.0 con VDP 2.14.0 o posterior, la salida del comando `Cat` y sus diversos alias puede [paginarse automáticamente](./System-Variables.md#autopaged).  Cuando la paginación automática está activada y la salida es más larga que la pantalla, la salida se detendrá al final de una página, y será necesario pulsar la tecla «Shift» para continuar.

## `CD`

Sintaxis: `*CD <path>`

Cambia el directorio actual.

La ruta proporcionada al comando `CD` utiliza `/` como separador de directorios y puede ser una ruta absoluta o relativa.  El directorio raíz es `/`.  Se puede utilizar `CD ..` para subir un nivel en el árbol de directorios.

## `CDir`

Sintaxis: `*CDir <path>`

Este comando es un alias del comando `CD`.

Disponible a partir de MOS 2.2.0.

## `CLS`

Sintaxis: `*CLS`

Borra la pantalla.

(Este comando ejecuta un `VDU 12`, que es equivalente al comando `CLS` de BBC BASIC.)

## `Copy`

Sintaxis: `*Copy <source> <destination>`

Crea una copia de un archivo.

A partir de la versión 2.2.0 de MOS, el comando `Copy` también admitirá el uso de comodines en el nombre del archivo de origen, como `*.txt`, y permitirá que el destino sea un directorio. Cabe señalar que la ruta de destino no puede incluir comodines.

## `CP`

Sintaxis: `*CP <source> <destination>`

Este comando es un alias del comando [`Copy`](#copy).

Disponible a partir de la versión 2.2.0 de MOS.

## `Credits`

Sintaxis: `*Credits`

Muestra algunos créditos y números de versión de las bibliotecas de terceros utilizadas en el Firmware de Agon.

## `Delete`

Sintaxis: `*Delete [-f] <filename>` (Los alias incluyen `Erase` y `RM`)

Elimina un archivo o una carpeta (debe estar vacía).

A partir de Console8 VDP 2.2.0, este comando admite caracteres comodín en el nombre del archivo.  Además, al eliminar un archivo se requiere un paso de confirmación, pero si se proporciona el indicador `-f`, el comando no solicitará confirmación antes de eliminar el archivo.

## `Dir`

Sintaxis: `*Dir [-l] [-a] [-s] [-v] [<path>]`

Este comando es un alias del comando [`Cat`](#cat).  Consulte el comando `Cat` para obtener más información sobre cómo funciona este comando y las opciones que admite.

## `Do`

Sintaxis: `*Do <command>`

Ejecuta un comando.  La cadena de comando pasada a `Do` se someterá al proceso de transformación de GSTrans antes de su uso, expandiendo cualquier [variables del sistema](System-Variables.md) que puedan estar presentes en los argumentos.  Un uso de esto sería permitir que una variable defina qué comando se debe ejecutar, lo cual no suele ser posible con el intérprete de comandos.  Otro uso es permitir que los comandos que no expanden variables de forma predeterminada utilicen valores de variables, como el comando [`PrintF`](#printf).

Este comando se añadió en MOS 3.0.

## `Echo`

Sintaxis: `*Echo <text>`

Muestra el texto indicado en pantalla.  Antes de mostrarse, el texto se somete a un proceso de transformación que permite el uso completo de los códigos de control del VDP.  Si utilizas MOS 3.0 o una versión posterior, también puedes utilizar [variables del sistema](System-Variables.md) en el texto.

El texto se leerá carácter a carácter y, si se encuentra un token de traducción, el texto se transformará en consecuencia.  Se admiten los siguientes tokens:

| Token | Reemplazado por |
|-------|-------------|
| `|"`  | `"` |
| `|<`  | `<` |
| `||` | `|` |
| `|?`  | Carácter 127 (retroceso para borrar)  |
| `|!`  | Obliga a que se active el bit superior del siguiente carácter   |
| `|char` | Ctrl (ASCII (mayúscula(carácter)) - 64) |
| `<num>`  | Convierte un número en un carácter |
| `<variable_name>` | Se sustituye por el valor de la variable de sistema `variable_name` (añadida en MOS 3) |

Los tokens `|char` y `<num>` ofrecen una forma sencilla de enviar «códigos de control» al VDP.

El token `|char` funciona con un solo carácter, que se sustituirá por el valor ASCII del carácter en mayúscula menos 64.  Esto significa que un valor de `|A` o `|a` se sustituido por el carácter 1; `|B` o `|b` se sustituirán por el carácter 2, y así sucesivamente, lo que equivale a ejecutar un `VDU 1` o un `VDU 2`, respectivamente, para `|a` y `|b`.  Esto ofrece una forma sencilla de insertar códigos de control en el texto.  Por ejemplo, al utilizar `|M|J` se enviarán los caracteres 13 y 10, un retorno de carro y un salto de línea.  Al utilizar `|g` se enviará un carácter de «campana» y se emitirá un pitido.

Un token `<num>` se sustituirá por el carácter representado por el número indicado.  Por ejemplo, al utilizar `<65>` se enviará el carácter `A`, y `<13>` enviará un retorno de carro.  Se reconocen diversos formatos numéricos.  Se puede especificar una base concreta para un número, por lo que `<2_111>` especifica el uso del número 111 en base 2, que equivale a 7 en decimal, y por lo tanto es lo mismo que `|g` y emite un pitido.  Del mismo modo, `<3_21>` también produce un pitido (ya que 21 en base 3 es 7 en decimal).  Se admiten bases hasta la 36, con «dígitos» en las bases superiores a 10 se representan mediante letras; la base más común por encima de 10 sería la base 16, hexadecimal.  También puedes especificar un número hexadecimal utilizando el prefijo `&`, de modo que `<&41>` también enviará el carácter `A`.

Estas opciones son, en esencia, comandos de pantalla que se envían al VDP; consulta la documentación del VDP para conocer todos los comandos disponibles.

Los tokens incompletos, como terminar una cadena con `|` o `|!`, darán lugar a un error `Bad string`.

Al utilizar MOS 2.3.0, si había un número no válido entre los caracteres `<` y `>`, el token se ignoraba.  En MOS 3.0, la cadena entre los caracteres `<` y `>` se tratará como un nombre de variable del sistema y se sustituirá por el valor de dicha variable. Si la variable no existe, el token se ignorará.

Las variables numéricas del sistema se convertirán a texto para su salida, y las variables de macro se evaluarán y expandirán antes de su salida.

Este comando se añadió en MOS 2.3.0, y la compatibilidad con las variables de sistema se añadió en MOS 3.0.

## `Erase`

Sintaxis: `*Erase [-f] <filename>`

Este comando es un alias del comando [`Delete`](#delete).

## `Exec`

Sintaxis: `*Exec <filename>`

Ejecuta comandos desde un archivo de texto.

Los comandos se ejecutarán uno por uno. Si se produce un error al procesar un comando, la ejecución se detendrá y se notificará el error.

(Así es, básicamente, como se procesa el archivo `autoexec.txt` al inicio del arranque del sistema).

Nota: Este comando no está disponible en Quark 1.04.

## `Help`

Sintaxis: `*Help [<command> | all]`

Muestra información de ayuda sobre un comando.  Si no se especifica ningún comando, se mostrará una lista de los comandos disponibles.

Nota: antes de la versión 2.2.0 de MOS, el comando `Help` requería que se especificara un nombre de comando o la palabra clave `all` para mostrar todos los comandos.

A partir de la versión 3.0 de MOS, el comando `Help` acepta una lista de comandos separados por espacios para mostrar la ayuda correspondiente, y también reconoce los comandos abreviados con `.`, del mismo modo que en la línea de comandos.  `*Help c.`, por ejemplo, mostraría la ayuda para todos los comandos que comienzan por `C`.

Al ejecutar MOS 3.0 con VDP 2.14.0 o posterior, la salida del comando `Help` puede [paginarse automáticamente](./System-Variables.md#autopaged).  Cuando la paginación automática está activada y la salida es más larga que la pantalla, la salida se detendrá al final de una página, y tendrás que pulsar la tecla «Shift» para continuar.

## `Hotkey`

Sintaxis: `*Hotkey [<n> [<command string>]]`

Configura o desactiva las teclas de función programables.

Con este comando puedes configurar las teclas de función `F1-F12` de tu dispositivo para que ejecuten un comando específico.  Este comando funciona de tres maneras:

1. Si no se proporcionan parámetros, se mostrarán las teclas de acceso rápido actuales.
2. Si se especifica únicamente un número de tecla de función `n` sin una cadena de comando, se borrará el comando actualmente asignado a dicha tecla de función.
3. Si se especifican un número de tecla de función `n` y una cadena de comando, dicha cadena se asignará a esa tecla de función tecla de función.
    - Si la cadena de comando incluye `%s`, la línea de entrada actual sustituirá a `%s`
    - MOS 3.0 admite opciones más sofisticadas de [sustitución de argumentos](Argument-Substitution.md)

Al pulsar una tecla de función que tenga definida una tecla de acceso rápido, la línea de entrada actual se sustituirá por la cadena de la tecla de acceso rápido definida y se pulsará automáticamente «Intro».

A partir de MOS 3.0, las teclas de acceso rápido se almacenan mediante [variables del sistema](System-Variables.md#hotkeys) y pueden definirse utilizando los comandos [`Set`](#set) o [`SetMacro`](#setmacro).  Al establecer directamente las variables correspondientes, puedes definir teclas de acceso rápido que no pulsen automáticamente «Intro». Para obtener más información sobre cómo se gestionan las teclas de acceso rápido, así como sugerencias sobre cómo hacer que una tecla de acceso rápido active varios comandos, consulta la [documentación sobre la variable del sistema de teclas de acceso rápido](System-Variables.md#hotkeys).

## `If`

Sintaxis: `*If <expression> Then <command> [Else <command>]`

Ejecuta otro comando de forma condicional en función del valor de una expresión.

En el momento de redactar este documento, `<expression>` solo puede ser un nombre de variable o un número, ya que aún no se dispone de un motor de expresiones completo.  La expresión se evaluará como verdadera si la variable existe y es distinta de cero (en el caso de las variables numéricas) o no es una cadena vacía.

La ausencia de un motor de expresiones completo en MOS implica que, actualmente, no es posible comprobar únicamente la inexistencia de una variable, ya que siempre hay que incluir un comando `then`.  Existen varias formas de sortear esta limitación.  Un ejemplo sería `*if MyVar then try invalid-command else echo MyVar does not exist`, aunque esto establecería las variables de sistema relacionadas con Try.  Un enfoque alternativo sería `*if MyVar then set MyVar <MyVar> else echo MyVar does not exist`, que simplemente establecería MyVar en su valor actual si ya existiera.

La compatibilidad con este comando se añadió en MOS 3.0.

## `IfThere`

Sintaxis: `*IfThere <filename> Then <command> [Else <command>]`

Ejecuta de forma condicional otro comando dependiendo de la presencia de un archivo o directorio.

La compatibilidad con este comando se añadió en MOS 3.0.

## `JMP`

Sintaxis: `*JMP <address>`

Salta a la dirección especificada en memoria.  Con este comando, puedes saltar a cualquier dirección de la memoria, incluida la ROM.  Si se utiliza desde la línea de comandos de MOS, el procesador estará en modo eZ80 ADL.

## `Load`

Sintaxis: `*Load <filename> [<address>]`

Carga un archivo desde la tarjeta SD en la dirección especificada de la memoria. Si no se especifica ningún parámetro de dirección, la dirección por defecto será `&40000`.

## `LoadFile`

Sintaxis: `*LoadFile <filename> [<arguments>]`

Este comando cargará un archivo de la forma adecuada según su tipo.  MOS busca la información sobre el «tipo de carga» del archivo basándose en la extensión de su nombre mediante una variable de sistema correspondiente y, a continuación, ejecutará el comando adecuado para cargar el archivo.  Si no se reconoce el tipo de archivo, aparecerá un error de «Comando no válido».

Para obtener más información, consulta la documentación de las [variables de sistema correspondientes](System-Variables.md#file-type-variables).

Este comando se añadió en MOS 3.0.

## `LS`

Sintaxis: `*LS [-l] [-a] [-s] [-v] [<path>]`

Este comando es un alias del comando [`Cat`](#cat).  Consulta el comando `Cat` para obtener más información sobre cómo funciona este comando y las opciones que admite.

## `Mem`

Sintaxis: `*Mem`

Muestra información sobre el uso de la memoria MOS.

## `MkDir`

Sintaxis: `*MkDir <name>`

Crea un nuevo directorio en la tarjeta SD.

## `Mount`

Sintaxis: `*Mount`

Monta la tarjeta SD.

Si has expulsado la tarjeta SD, puedes utilizar este comando para volver a montarla.

## `Move`

Sintaxis: `*Move <source> <destination>`

Este comando es un alias del comando [`Rename`](#rename).

## `MV`

Sintaxis: `*MV <source> <destination>`

Este comando es un alias del comando [`Rename`](#rename) y está disponible a partir de la versión 2.2.0 de MOS.

## `Obey`

Sintaxis: `*Obey [-v] <filename> [<arguments>]`

Ejecuta un archivo Obey (script). El comando `Obey` funciona de manera similar a [`Exec`](#exec), pero ofrece algunas funciones adicionales. En primer lugar, al ejecutar un archivo de script con `Obey`, se establecerá una variable de sistema `Obey$Dir` que reflejará el directorio en el que se encuentra el archivo Obey se encuentra. En segundo lugar, las líneas de un archivo «obey» se someterán a [sustitución de argumentos](Argument-Substitution.md) antes de ser ejecutadas.

La bandera `-v` hace que el archivo «obey» se ejecute en modo «detallado», mostrando cada línea antes de su ejecución.

Al igual que con [`Exec`](#exec), si un comando falla en un archivo «obey», la ejecución del archivo se detendrá y se informará del error de dicho comando.

Por convención, un archivo Obey debe utilizar la extensión de archivo `.obey`.

La compatibilidad con este comando se añadió en MOS 3.0.

## `PrintF`

Sintaxis: `*PrintF <string>`

Muestra la cadena indicada en pantalla. Este comando es similar al comando [`Echo`](#echo), pero admite un subconjunto de transformaciones de escape al estilo Unixpara la cadena, no expande las variables del sistema de forma predeterminada y no añade automáticamente un salto de línea a la salida impresa.  La compatibilidad con este comando se añadió en MOS 2.3.0.

Se admiten las siguientes secuencias de escape:

| Secuencia | Reemplazada por |
|----------|-------------|
| `\f`     | Avance de página |
| `\n`     | Nueva línea |
| `\r`     | Retorno de carro |
| `\t`     | Tabulación horizontal |
| `\\`     | Barra invertida |
| `\xhh`   | Valor hexadecimal |

Si se encuentra una secuencia de escape no válida, se ignorará o se omitirá.

Ten en cuenta que el uso del comando [`Do`](#do) te permitirá utilizar [variables del sistema](System-Variables.md) con el comando `PrintF`, ya que se expandirán todas las variables.  Así, mientras que `*PrintF <Sys$Time>` simplemente mostraría la cadena `<Sys$Time>`, la hora actual se puede imprimirse utilizando `*Do PrintF <Sys$Time>`.

## `Rename`

Sintaxis: `*Rename <source> <destination>` (Entre los alias se incluye `MOVE`)

Este es el comando para cambiar el nombre de un archivo o moverlo a otra carpeta.

Para cambiar el nombre de un archivo dentro de la misma carpeta.

`*Rename autoexec.txt autoexec.bak`

Cambiar el nombre de un archivo y moverlo a otra carpeta (la carpeta de destino debe existir).

`*Rename test.bas archive/test.bas`

A partir de la versión 2.2.0 de MOS, el comando `Rename` también permite especificar un directorio como destino. Si el destino es un directorio, el archivo de origen se moverá a ese directorio y conservará el mismo nombre de archivo.  Además, si el destino es un directorio, el archivo de origen especificado puede incluir un comodín, como `*.txt`.

A partir de MOS 3.0, el comando `Rename` admite el uso de [variables del sistema](System-Variables.md) y [rutas de archivo personalizadas](System-Variables.md#path-variables) tanto en los nombres de los archivos de origen como en los de destino.

## `RM`

Sintaxis: `*RM [-f] <filename>`

Este comando es un alias del comando [`Delete`](#delete) y está disponible a partir de la versión 2.2.0 de MOS.

## `Run`

Sintaxis: `*Run [<address | .> [<parameters>]]`

El comando `Run` llamará a un binario ejecutable cargado en memoria. Si no se pasan parámetros, la dirección por defecto será `&040000`. El parámetro de dirección también puede sustituirse por `.` para indicar que debe utilizarse la dirección por defecto de `&040000`.  Cualquier parámetro adicional se pasará al ejecutable.

Al utilizar el comando `Run`, MOS comprobará la presencia de un [ejecutable](./Executables.md) válido en la dirección indicada buscando un conector válido.  Si no se encuentra el conector o este no es válido, devolverá un error de «Ejecutable no válido».

Se puede encontrar más información sobre los parámetros que se pasarán a un ejecutable cuando se ejecute en la [documentación del ejecutable](./Executables.md#parameters).

## `RunBin`

Sintaxis: `*RunBin <filename> [<arguments>]`

Este comando cargará y ejecutará un archivo binario. Se diferencia de la ejecución de un [`Load`](#load) seguido de un [`Run`](#run), ya que calcula la dirección de memoria adecuada en la que cargar el archivo.  Esto se hace comparando la ruta del archivo indicado con la variable de sistema actual [`Moslet$Path`](System-Variables.md#system-path-variables), de modo que los moslets se cargarán y ejecutarán en la ubicación de memoria adecuada para moslets.

Este comando se añadió en MOS 3.0.

## `RunFile`

Sintaxis: `*RunFile <filename> [<arguments>]`

Este comando ejecutará un archivo de la forma adecuada según su tipo.  MOS busca la información sobre el «tipo de ejecución» del archivo basándose en la extensión de su nombre mediante una variable de sistema correspondiente y, a continuación, ejecutará el comando adecuado para ejecutar el archivo.  Si no se reconoce el tipo de archivo, aparecerá el error «comando no válido».

Para obtener más información, consulta la documentación de las [variables de sistema correspondientes](System-Variables.md#file-type-variables).

Este comando se añadió en MOS 3.0.

## `Save`

Sintaxis: `*Save <filename> <address> <size>`

Guarda un bloque de memoria en la tarjeta SD.

## `Set`

Sintaxis: `*Set <option> <value>`
Sintaxis: `*Set <variable-name> <value>` (MOS 3.0 o posterior)

Establece una opción del sistema o una [variable del sistema](System-Variables.md).

Nota: antes de la versión MOS 2.2.0, el comando `Set` distinguía entre mayúsculas y minúsculas en el nombre de la opción.

En MOS 2.3.x o versiones anteriores, este comando solo admitía dos opciones del sistema, `KEYBOARD` y `CONSOLE`, tal y como se describe a continuación.

### Distribución del teclado

Sintaxis: `*SET KEYBOARD <n>`

Establece la distribución de teclado actual del sistema.

- 0: Reino Unido (predeterminada)
- 1: EE. UU.
- 2: Alemán
- 3: Italiano
- 4: Español
- 5: Francés
- 6: Belga
- 7: Noruego
- 8: Japonés
- 9: EE. UU. internacional *
- 10: EE. UU. internacional (alternativo) *
- 11: Suizo (alemán) *
- 12: Suizo (francés) *
- 13: Danés *
- 14: Sueco *
- 15: Portugués *
- 16: Portugués brasileño *
- 17: Dvorak *

\* Estas distribuciones solo son compatibles a partir de la versión MOS 2.2.0.  Las distribuciones de teclado exactas compatibles dependerán de la versión del Firmware del VDP que tengas instalada.  Antes de la versión MOS 2.2.0, se ignoraban los valores de teclado 9 o superiores.  A partir de la versión 2.2.0 de MOS se puede especificar cualquier valor de teclado; si la distribución de teclado no es compatible con el Firmware del VDP, se ignorará.

### Modo consola

Sintaxis: `*SET CONSOLE <n>`

Establece el modo consola: si `n` es `0`, el modo consola se desactivará; y si `n` es `1`, el modo consola se activará.

Cuando el modo consola está activado, todos los bytes de «comando» y de texto (iniciales) enviados al VDP se repetirán desde el VDP a cualquier dispositivo serie USB conectado. Esto puede resultar útil para la depuración.

Se recomienda que, en lugar de utilizar este comando, si estás ejecutando Console8 VDP 2.5.0 o una versión posterior, utilices `VDU 2` para habilitar la «impresora», que también envía la salida del VDP al mismo dispositivo serie.  La principal diferencia es que el dispositivo «impresora» filtra cualquier código de control, lo que proporciona una salida más segura, mientras que el modo consola envía todo.  La impresora se puede desactivar con `VDU 3`.  Además, al pulsar `CTRL+B` en el teclado se activará la impresora, con `CTRL+C` se desactivará, y `CTRL+P` la alternará.

### Variables del sistema

A partir de MOS 3.0, el comando `Set` también se puede utilizar para configurar [variables del sistema](System-Variables.md).  La sintaxis para establecer una variable del sistema es `*Set <variable-name> <value>`.

Al utilizar este comando, se establecerá o modificará una variable del sistema de tipo cadena con el nombre indicado, asignándole el valor especificado.

Algunas variables proporcionadas por MOS son variables de tipo «código», lo que significa que no son simplemente una cadena, sino que tienen un comportamiento especial.  Ejemplos de ello son las variables `Sys$Date`, `Sys$Time` y `Sys$Year`, que exponen elreloj en tiempo real como variables del sistema.  Si se intenta establecer cualquiera de estas variables de fecha y hora, se ajustará el reloj en tiempo real del sistema.  Los usos anteriores del comando `Set` para `keyboard` y `console` son compatibles a través de variables de «código», por lo que los scripts existentes que utilicen esos comandos seguirán funcionando.

Cabe señalar que la parte «valor» de este comando se transforma al establecer la variable; así, por ejemplo, `Set TimeNow The time is <sys$time>` establecerá la variable `TimeNow` en una cadena con la hora en la que se ejecutó el comando.  Por lo tanto, si a continuación ejecutaras un `Echo <timenow>`, verías la hora en la que se ejecutó el comando `Set`.  Para evitar este problema, deberías utilizar en su lugar el comando [`SetMacro`](#setmacro)].

## `SetEval`

Sintaxis: `*SetEval <variable-name> <expression>`

Este comando evalúa una expresión y asigna el resultado a la variable indicada.

En el momento de redactar este documento, MOS aún no dispone de un motor de expresiones completo.  Por ahora, al utilizar `SetEval`, se creará (o sustituirá) la variable indicada con el resultado de la expresión.  Si la expresión es un número o hace referencia a una variable numérica, la variable resultante será una variable de tipo «número» con el valor indicado.  Si la expresión es una cadena (o una macro), la nueva variable será una copia de la variable indicada de tipo «cadena».

Este comando se añadió en MOS 3.0.

## `SetMacro`

Sintaxis: `*SetMacro <variable-name> <value>`

Funciona de manera similar al comando [`Set`](#set)], pero definirá una variable de tipo «macro».  Con una macro, el valor de la variable no se transforma previamente al establecerla, sino que se transforma cuando se utiliza.  Esto significa que `SetMacro TimeNow The time is <sys$time>` implicaría que un comando a `Echo <TimeNow>` mostraría la hora en la que se ejecuta el comando, y no en el momento en que se definió la variable.

Este comando se añadió en MOS 3.0.

## `Show`

Sintaxis: `*Show [<variable-name>]`

Muestra el valor de una variable del sistema que coincida con el nombre indicado.

El nombre indicado puede utilizar comodines, concretamente `*` para coincidir con cualquier número de caracteres, y `#` para coincidir con un solo carácter. Se mostrarán todas las variables que coincidan con el patrón indicado. Si no se proporciona ningún nombre de variable, se mostrarán todas las variables del sistema.

Este comando se añadió en MOS 3.0.

Al ejecutar MOS 3.0 con VDP 2.14.0 o posterior, la salida del comando `Show` puede [paginarse automáticamente](./System-Variables.md#autopaged).  Cuando la paginación automática está activada y la salida es más larga que la pantalla, la visualización se detendrá al final de una página, y será necesario pulsar la tecla «Shift» para continuar.

## `Time`

Sintaxis: `*Time [<YYYY> <MM> <DD> <hh> <mm> <ss>]`

Configurar y leer el reloj en tiempo real del ESP32.

Si no se proporcionan parámetros, se mostrarán la fecha y la hora actuales.  Para configurar el reloj en tiempo real es necesario un conjunto completo de parámetros, que incluye el año, el mes, el día, la hora, los minutos y los segundos.  

Cabe señalar que la plataforma Agon no tiene en cuenta los husos horarios ni el horario de verano, por lo que debes considerar la hora configurada como tu hora local.

## `Try`

Sintaxis: `*Try <command>`

`Try` ejecutará el comando indicado, interceptando cualquier error que pueda producirse.  Establecerá `Try$ReturnCode` con el valor del código de retorno del comando y, si se produce un error, establecerá `Try$Error` con la cadena de error correspondiente.

El comando `Try` permite incluir comandos que pueden fallar en archivos de script que se ejecutan mediante [`Exec`](#exec) o [`Obey`](#obey), ya que permiten que la ejecución del script continúe.

Este comando se añadió en MOS 3.0.

## `Type`

Sintaxis: `*Type <filename>`

Muestra el contenido de un archivo de texto en pantalla.

A partir de MOS 3.0, el comando `Type` admite caracteres de control en el archivo, y los mostrará «escapándolos», es decir, mostrándolos como una combinación de dos caracteres formada por un carácter `|` seguido de una letra correspondiente al carácter de control.  Por ejemplo, un retorno de carro se mostrará como `|M`, y un salto de línea como `|J`.  Esto es similar al funcionamiento del comando [`Echo`](#echo)].  Antes de MOS 3.0, el comando `Type` no comprobaba la presencia de caracteres de control y simplemente mostraba el archivo tal cual en la pantalla, lo que podía provocar resultados inesperados.

Al ejecutar MOS 3.0.1 con VDP 2.14.0 o posterior, la salida del comando `Type` puede [paginarse automáticamente](./System-Variables.md#autopaged).  Cuando lapaginación está activada y la salida es más larga que la pantalla, la salida se detendrá al final de una página, y tendrás que pulsar la tecla «Shift» para continuar.

## `Unset`

Sintaxis: `*Unset <variable-name>`

Desactiva una variable del sistema que coincida con el nombre de variable indicado.  Esto funcionará para cualquier variable definida, excepto para las variables de código, que no se pueden desactivar.  Al igual que con el comando [`Show`](#show)], el nombre de la variable especificado puede incluir comodines; en ese caso, se eliminarán todas las variables que coincidan con el patrón de nombre indicado.

## `VDU`

Sintaxis: `*VDU <char1> <char2> ... <charN>`

Escribe un flujo de bytes de caracteres en el VDP.  Esto se puede utilizar para realizar diversas funciones de control, como borrar la pantalla, cambiar el modo de pantalla, establecer la posición del cursor o cambiar el color del texto.  Se puede encontrar más información sobre los comandos VDU en la [documentación del VDP](../VDP.md).

Este comando es similar al comando `VDU` de BBC BASIC, pero en lugar de separar los argumentos con comas, hay que separarlos con espacios.

Antes de la versión MOS 2.2.0, el comando `VDU` solo aceptaba números de 8 bits como argumentos.  Cualquier valor superior a 255 se ignoraba.

A partir de la versión MOS 2.2.0, este comando también admite números de 16 bits como argumentos, así como varias formas diferentes de indicar números hexadecimales. Se admite el estándar de BBC BASIC de añadir un punto y coma al final de un número `;` para indicar un número de 16 bits.  Además del prefijo `&` para números hexadecimales, también se puede utilizar `0x` como prefijo, o `h` como sufijo.  Los números hexadecimales mayores que 255 siempre se tratarán como números de 16 bits.

Como se ha señalado anteriormente, a partir de MOS 3.0 los números pueden introducirse en otros formatos diversos, lo cual es compatible con el comando `VDU`.


