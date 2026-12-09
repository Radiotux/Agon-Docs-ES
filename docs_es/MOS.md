# ¿Qué es el MOS?

El MOS es un sistema operativo de máquina de línea de comandos, similar al CP/M o al DOS, que proporciona una interfaz de usuario para el sistema de archivos Agon.

También ofrece la [API de MOS](mos/API.md) para que la utilicen los programadores, la cual proporciona algunas funciones básicas para la entrada/salida de archivos y otras operaciones comunes para BBC BASIC y otras aplicaciones de terceros.

Esta documentación explica las características generales del MOS, así como los comandos que ofrece y cómo utilizarlos.  Abarca la versión Quark 1.04 de MOS, las versiones posteriores de MOS para Console8 y el MOS de la plataforma Agon hasta la versión 3.0, incluida esta. Es posible que las versiones de MOS anteriores a Quark 1.04 carezcan de algunas de las características que se describen a continuación.

Ten en cuenta que, si utilizas Quark 1.04 o una versión anterior, las capacidades de MOS son muy limitadas y no podrás disponer de bastantes de las características descritas en esta documentación.  Se recomienda encarecidamente actualizar a una versión posterior de MOS. Las versiones MOS 2.x y MOS 3.x son totalmente compatibles con el software escrito para Quark 1.04 y ejecutarán todo el software de Quark 1.04 sin necesidad de modificaciones.

## Requisitos del sistema

Para sacar el máximo partido a MOS, necesitarás lo siguiente:

* Una tarjeta micro-SD formateada en FAT32

Técnicamente, MOS funcionará sin una tarjeta SD, pero no podrás hacer gran cosa con él.

## Uso de una tarjeta SD

MOS admite el uso de una tarjeta SD para almacenar archivos y [programas](./mos/Executables.md).  La tarjeta SD debe estar formateada en FAT32.  En esta documentación se recomendaba anteriormente que la tarjeta tuviera un tamaño de 32 GB o menos; sin embargo, varios usuarios informan de que han utilizado con éxito tarjetas de 64 GB. MOS admite la [ejecución automática de un archivo de script al arrancar](#boot-script) y una forma de añadir nuevos comandos.

### Moslets

Los «moslets» son un tipo especial de programa destinado a ampliar la funcionalidad de MOS mediante la incorporación de nuevos comandos.

Por convención, los moslets se almacenan en una carpeta especial denominada `mos` en el nivel superior de la tarjeta SD.  Cuando intentas utilizar un comando que no está integrado en MOS, el sistema busca en la carpeta `mos` un archivo con el mismo nombre que el comando y con la extensión `.bin`.  Si encuentra uno, ejecutará ese archivo como si se tratara de un comando integrado.

Los moslets tienen un requisito especial: deben estar diseñados para ejecutarse a partir de la dirección de memoria `0x0B0000`. El uso de esta dirección tiene como objetivo permitir que los moslets se ejecuten sin afectar al espacio del programa principal del usuario.  La idea es que esto te permita utilizar moslets desde BASIC (o desde otros programas) sin tener que preocuparte de que sobrescriban tu programa.

A partir de MOS 3.0, es posible especificar un directorio diferente, o varios directorios, para la ubicación de los moslets en tu sistema.  Esto se hace configurando la `Moslet$Path` [variable de sistema](mos/System-Variables.md#system-path-variables).  Por defecto, esta variable está establecida en `/mos/` para garantizar la compatibilidad con versiones anteriores de MOS.

### La «ruta de ejecución»

MOS 2.2.0 introdujo de hecho el concepto de «ruta de ejecución» en MOS, que sería utilizada por la CLI para buscar comandos no integrados en MOS o para ejecutar programas.  En las versiones de MOS 2.2.0 a 2.3.2, el orden de búsqueda de los directorios era fijo: primero se buscaba en la carpeta `mos` para encontrar moslets, a continuación en el directorio actual y, por último, en la carpeta `bin`.  En MOS 2.x no era posible modificar este orden. MOS 3.0 ofrece la posibilidad de cambiarlo.

Se espera que los programas ubicados fuera de la carpeta «moslet» sean programas totalmente independientes que se ejecutarán en la dirección de memoria predeterminada `0x040000` y, por lo tanto, sobrescribirán los programas existentes.

Nota: actualmente no hay forma de controlar la dirección de memoria en la que se carga automáticamente un programa, por lo que, si tienes un programa que debe cargarse en una dirección específica, tendrás que utilizar el comando `Load` para cargarlo manualmente y, a continuación, utilizar el comando `Run` para iniciar el programa.

Cabe señalar que MOS siempre ejecutará el primer programa que encuentre con el mismo nombre que el comando que hayas introducido.  Esto significa, por ejemplo, que si tienes un «moslet» con el mismo nombre que un programa en la carpeta `bin`, se ejecutará el «moslet» en lugar del programa.

A partir de MOS 3.0, el orden de búsqueda de los directorios viene determinado por la variable de sistema `Run$Path` [system variable](mos/System-Variables.md#system-path-variables). Por defecto, se trata de una variable de macro establecida en `<Moslet$Path>, ./, /bin/` para garantizar la compatibilidad con versiones anteriores de MOS.  Esta variable se puede modificar para buscar en el orden que se desee, y puede incluir varios directorios. Al modificar esta variable, se puede, por ejemplo, hacer que se busque en la carpeta `bin` antes que en la carpeta `mos`, o añadir directorios adicionales en los que buscar.

### Ejecución automática de un script al arranque {#boot-script}

MOS permite ejecutar automáticamente un archivo de script al arranque (al encender el dispositivo o al reiniciar el sistema).  Lo que haga exactamente este script depende de ti, pero podría utilizarse para configurar tu Agon de una forma concreta o para ejecutar un programa automáticamente.

El archivo exacto que se ejecutará y la forma en que se ejecute varían en función de la versión de MOS que utilices.

A partir de MOS 3, el sistema buscará primero un archivo de arranque llamado `!boot.obey` y lo utilizará como script de arranque preferido, ejecutándolo mediante el comando [`obey`](mos/Star-Commands.md#obey)].  Si ese archivo no está presente, buscará un archivo llamado `autoexec.obey` y lo ejecutará. Si ninguno de ellos está presente, recurrirá a un funcionamiento similar al de Quark MOS 1.04 y MOS 2.x.  Si estás ejecutando MOS 3 y tienes instalada una versión del firmware del VDP debidamente actualizada, puedes evitar que se ejecute el script de arranque manteniendo pulsada la tecla «Shift» izquierda del teclado durante el encendido o el reinicio.

Las versiones de Quark 1.04 y Console8 MOS 2.x buscarán, al iniciar, un archivo llamado `autoexec.txt` en la carpeta raíz de la tarjeta SD.  La forma en que se ejecuta este archivo difiere ligeramente entre Quark 1.04 y las versiones posteriores de Console8.  Quark ejecutará los comandos sin más y continuará en silencio si encuentra un error, sin que se notifiquen dichos errores. Las versiones de Console8 MOS 2.x ejecutan el archivo `autoexec.txt` utilizando el [`Exec` comando](mos/Star-Commands.md#exec) y detendrán la ejecución si hay un error en el archivo, informando del error y de la línea en la que se produjo.

Si no se encuentra ningún archivo de script que coincida, el sistema realizará un arranque en la línea de comandos.

A continuación se muestra un ejemplo de script, compatible con Quark 1.04 y todas las versiones posteriores de MOS. Este script configurará el teclado en el formato de EE. UU., cargará BBC BASIC desde la carpeta raíz, cambiará a la carpeta «test» y, a continuación, ejecutará BASIC.

```
SET KEYBOARD 1
LOAD bbcbasic.bin
CD test
RUN
```

Si utilizas MOS 2.2.0 o una versión posterior, y `bbcbasic.bin` se encuentra en tu ruta de ejecución (lo más probable es que esté en un directorio `/bin`), este script podría simplificarse de la siguiente manera:

```
SET KEYBOARD 1
cd test
bbcbasic
```

MOS 3.0 permite una gran personalización de tu entorno MOS, incluida la posibilidad de configurar alias de comandos personalizados, establecer «tipos de ejecución» para permitir que todo tipo de archivos se ejecuten directamente desde la línea de comandos, un indicador de comandos personalizado, ajustar la «ruta de ejecución» en la que se buscarán los comandos y los ejecutables, y muchas otras funciones. Muchas de estas funciones se controlan mediante el uso de [variables de sistema](mos/System-Variables.md). Es habitual disponer de un archivo `!boot.obey` que configure las variables de sistema para personalizar tu entorno MOS.

El uso preferente de `!boot.obey` en MOS 3.0 significa que, si tienes más de un ordenador Agon con diferentes versiones de MOS, puedes utilizar la misma tarjeta SD en todos ellos.  Esto permitiría que tu sistema MOS 3 utilizara en su archivo `!boot.obey` comandos que no están disponibles en Quark MOS 1.04 o MOS 2, y esos sistemas seguirían ejecutando el archivo independiente `autoexec.txt`.  Tu archivo `!boot.obey` podría incluir comandos específicos de MOS 3 y terminar con el comando `exec autoexec.txt` para ejecutar el archivo de arranque utilizado por versiones anteriores de MOS.

## Arranque suave

Al pulsar `CTRL+ALT+DEL` se realizará el arranque de MOS en el eZ80. (`CTRL+SHIFT+ESC` para MOS 1.02 o versiones anteriores)

Nota: Esto supone que MOS sigue comunicándose con el VDP, ya que es el VDP el responsable de detectar las pulsaciones de teclas. Por lo tanto, a veces la combinación de teclas para el reinicio suave no funcionará y es posible que tengas que pulsar el botón de reinicio de tu Agon.

Si utilizas una versión de MOS anterior a la 2.2.0, un reinicio suave no intentará ejecutar el script de arranque. Para asegurarte de que el script de arranque se ejecute, tendrás que realizar un «arranque duro» apagando y volviendo a encender tu Agon, o pulsando el botón de reinicio.

## La interfaz de línea de comandos de MOS

MOS proporciona una interfaz de línea de comandos (CLI) que te permite interactuar con el sistema de archivos del Agon y realizar algunas operaciones básicas de control sobre tu ordenador Agon.

La CLI de MOS se inspira libremente en el Acorn MOS presente en el BBC Micro y en sistemas informáticos posteriores de Acorn, como el Archimedes.  Las características y funciones que admite la línea de comandos de MOS han evolucionado con el tiempo, y MOS 3.0 admite muchos más comandos que las versiones anteriores de MOS.

MOS funciona junto con el VDP del Agon, utilizando las funciones del VDP para mostrar texto en la pantalla y aceptar entradas del teclado.  El VDP ofrece algunas funciones útiles, como un «modo por páginas» que detiene el desplazamiento de la pantalla hasta que se pulsa la tecla `SHIFT` para continuar, o `ESCAPE` para salir.  El modo por páginas se puede activar y desactivar pulsando `CTRL+N` y `CTRL+O`, respectivamente.

En MOS 3 (cuando se utiliza con VDP 2.14.0 o posterior), la CLI de MOS también puede [utilizar automáticamente el modo por páginas](mos/System-Variables.md#autopaged) con comandos que generan una gran cantidad de salida.

### El editor de línea de MOS

MOS ofrece un sencillo editor de línea que te permite editar la línea de comando actual antes de enviarla al sistema.  Este mismo editor de línea está disponible para que lo utilicen aplicaciones de terceros, como BBC BASIC.

El editor de línea te permite mover el cursor por la línea de texto actual, insertar y borrar caracteres, y enviar la línea al sistema. Aunque gran parte de la funcionalidad de Agon se inspira en el BBC Micro, el editor de línea es diferente: en Agon no existe el sistema de cursor de «copia».  Este editor de línea es similar a los que se encuentran en sistemas operativos modernos como macOS, Linux o Windows.

El editor de línea de la CLI de MOS también ofrece un historial básico de comandos, que registra los últimos 16 comandos introducidos por el usuario.  Al pulsar la tecla de flecha `UP` cuando te encuentres al principio de una línea, se sustituirá la línea actual por el último comando introducido. Del mismo modo, al pulsar la tecla de flecha `DOWN` al final de una línea, se recorrerá el historial de comandos en sentido contrario.  Las teclas `HOME` y `END` desplazarán el cursor al principio y al final de la línea actual, respectivamente.

La versión 2.2.0 de Console8 MOS también añade compatibilidad con las teclas `PAGE UP` y `PAGE DOWN` para desplazarse rápidamente por el historial de comandos.

También se ha añadido a la versión 2.2.0 la «autocompletación con la tecla Tab». Si empiezas a escribir un comando y luego pulsas la tecla `TAB`, MOS intentará completar el comando por ti.  Esto incluye tanto los comandos integrados como los «moslets» que se encuentran en la carpeta `mos`, los programas del directorio actual y los programas de la carpeta `bin`, así como los nombres de archivos del directorio actual.  A partir de MOS 3.0, la autocompletación con la tecla Tab utiliza la variable `Run$Path` para determinar dónde buscar los comandos.

En la versión 2.2.0 también se admiten teclas de función programables.  Para obtener más información al respecto, consulta el comando [`Hotkey` command](mos/Star-Commands.md#hotkey).

### El indicador de comandos de MOS

En las versiones de MOS anteriores a la 2.2.0, el indicador de comandos de MOS es un simple carácter `*`.  Este es el punto en el que puedes introducir comandos en el sistema.

A partir de la versión 2.2.0 de Console8 MOS, el indicador se ha ampliado para incluir el directorio actual.  Esto te ayuda a saber en qué parte del sistema de archivos te encuentras.  El indicador tendrá un aspecto similar a este:

```
/programs *
```

MOS 3.0 te permite personalizar el indicador mediante la variable de sistema [`CLI$Prompt`. Por defecto, está configurada con una macro para mostrar un indicador idéntico al introducido en MOS 2.2.0.  Si esta variable no está definida, el indicador volverá a ser el simple carácter `*`.

## Comandos de MOS

MOS ofrece una serie de comandos integrados que te permiten interactuar con el sistema de archivos de Agon y controlar tu ordenador.

Los distintos comandos disponibles en MOS se describen en la [Referencia de comandos de MOS](mos/Star-Commands.md).  El conjunto exacto de comandos integrados disponibles ha cambiado con el tiempo, ya que se han añadido nuevos comandos y se han incorporado nuevas funciones a los comandos existentes.

A partir de MOS 3.0, el intérprete de comandos se ha vuelto bastante sofisticado.  Admite [alias de comandos](mos/System-Variables.md#command-aliases) definidos por el usuario y el uso de [variables de sistema](mos/System-Variables.md).  Además de la capacidad de ejecutar [moslets](#moslets) y archivos de programa directamente (tal y como se [ha descrito anteriormente](#the-run-path)), ahora también puede ejecutar directamente cualquier archivo que tenga un [tipo de ejecución](mos/System-Variables.md#file-type-variables), con solo escribir el nombre del archivo.

## Variables del sistema MOS

A partir de MOS 3.0, MOS admite el concepto de [variables del sistema](mos/System-Variables.md).  Estas pueden utilizarse en programas de usuario, además de proporcionar formas de obtener información sobre el sistema y controlar el comportamiento de MOS.

## Archivos de script

Todas las versiones de MOS para Agon Platform y Console8 admiten el concepto de archivo de script.  Se trata de un archivo que contiene una serie de comandos de MOS que pueden ejecutarse de forma secuencial.  Esto resulta útil para automatizar tareas o para configurar tu Agon de una manera concreta.  Cuando se ejecuta un archivo de script, si se produce un error, el sistema dejará de ejecutar el script e informará del error, así como de la línea en la que se ha producido.

El primer tipo de archivo de script es un archivo «Exec», que es un sencillo archivo de texto que contiene una serie de comandos MOS, uno por línea.  Se puede ejecutar un archivo Exec utilizando el comando [`Exec`](mos/Star-Commands.md#exec).

MOS 3.0 ha añadido un segundo tipo de archivo de script, que  es un archivo «Obey», que se ejecuta mediante el comando [`Obey`](mos/Star-Commands.md#obey).  Esto es muy similar a un archivo «Exec», pero al ejecutar un archivo «Obey», el sistema establecerá una [variable de sistema](mos/System-Variables.md#obey-files) para indicar el directorio en el que se encuentra el archivo «Obey», y también admitirá la [sustitución de argumentos](mos/Argument-Substitution.md).

Quark MOS 1.04 solo admite un único archivo de script, `autoexec.txt`, que se ejecutará al inicio del sistema, y no ofrece ningún comando para ejecutar un archivo de script.

## Programas y módulos

Los archivos de programa ejecutables en MOS deben tener un formato específico. Esto se describe en la documentación sobre el [formato de archivos ejecutables](mos/Executables.md)].

Es probable que una futura versión de MOS admita también el concepto de [módulos](mos/Modules.md).  Esto supondrá una forma de ampliar la funcionalidad de MOS para añadir nuevas características, ya sean comandos, API u otros elementos.  Los detalles exactos del sistema de módulos aún se encuentran en fase de desarrollo.

## Mapa de memoria

Las direcciones son de 24 bits, salvo que se especifique lo contrario

- `&000000 - &01FFFF`: MOS (ROM)
- `&040000 - &0AFFFF`: RAM de usuario *
- `&0B0000 - &0B7FFF`: Espacio de memoria de [Moslet](#moslets)/[Módulo](mos/Modules.md)
- `&0B8000 - &0BBFFF`: Reservado para MOS
- `&0BC000 - 0BFFFFF`: Heap y pila globales (MOS)
- ...
- `&B7E000 - &B7FFFF`: Los 8 kb de RAM interna (rápida) del eZ80

\* Técnicamente, los programas de usuario pueden utilizar todo el espacio de RAM desde `&040000` hasta `&0BBFFF`, pero los programas que utilicen memoria por encima de `&0AFFFF` pueden tener limitaciones.  Por ejemplo, un programa que utilice el espacio de memoria de moslet/módulo no podrá utilizar comandos basados en moslet y, cuando se introduzcan módulos, tendrá limitaciones en el acceso a las funcionalidades que estos proporcionen.  Los programas deberían indicar en su [encabezado](mos/Executables.md#advanced-header) si son «seguros para módulos» o «compatibles con módulos».  Se proporcionarán instrucciones sobre cómo hacer que tu programa sea «seguro para módulos» en la documentación de [MOS Modules](mos/Modules.md).

## La pila (stack)

Hasta la versión MOS 3.0, incluida, MOS configura un puntero de pila para su propio uso.  Dado que MOS está escrito para ejecutarse en el modo «ADL» del eZ80, esto significa que se configura el registro `SPL`, la versión de `SP` visible para el código en modo ADL.  Los programas que se ejecutan en modo ADL verán este puntero de pila al iniciarse. Por lo tanto, hay que tener cuidado de que el programa no corrompa el puntero de pila, ya que esto afectará al funcionamiento de MOS y de cualquier otro programa que se ejecute después de él.

La arquitectura del eZ80 implica que los programas que se ejecutan en modo Z80 ven una versión diferente del registro del puntero de pila `SP`, conocida como `SPS`. Este valor _no_ lo configura MOS, sino que se deja a cargo del programa del usuario.  Los programas deben tratar el valor de `SP` en modo Z80 como indefinido al iniciarse.

Las futuras versiones de MOS podrían modificar el comportamiento del puntero de pila para el código en modo ADL con el fin de proporcionar una mayor protección a la pila de MOS.  Para garantizar la compatibilidad con el software existente, se seguirá configurando un puntero de pila para los programas que utilicen el modo ADL, pero este podría asignarse dentro del espacio de heap de MOS.
