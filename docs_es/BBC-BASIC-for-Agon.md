# ¿Qué es BBC BASIC para Agon?

La versión original de BBC BASIC fue escrita por Sophie Wilson en Acorn en 1981 para la gama de ordenadores BBC Micro, y se diseñó para apoyar el Proyecto de Alfabetización Informática del Reino Unido. R.T. Russell participó en la especificación de BBC BASIC y escribió su propia versión para Z80, que posteriormente tuvo portabilidad en varias máquinas basadas en Z80. [Recomiendo encarecidamente leer su relato al respecto en su página web para obtener más detalles](http://www.bbcbasic.co.uk/bbcbasic/history.html).

Como nota al margen, R.T. Russell sigue manteniendo BBC Basic y lo ha adaptado a varias plataformas modernas, entre ellas Android, Windows y SDL, que están [disponibles en su página web aquí](https://www.bbcbasic.co.uk/index.html).

El BBC BASIC para Agon es una adaptación de su BBC BASIC para Z80, que ahora es de código abierto, con una serie de modificaciones para que funcione en Agon.

Ten en cuenta que la información de este archivo está desactualizada.  La versión original de BASIC que aquí se describe se basa en la adaptación para Agon realizada por Dean Belfield del BBC BASIC original para Z80 de R.T. Russell.  Esta versión es, en líneas generales, idéntica a la versión 4 de BBC BASIC de Acorn para la serie de ordenadores BBC Master, pero incluye un ensamblador Z80 integrado en lugar del 6502.  Desde entonces, Dean Belfield creó una nueva versión basada en ese trabajo que aprovecha el procesador eZ80 del Agon, lo que permite acceder a los 512 KB de RAM, frente a los 64 KB de la versión original para Z80, y amplía el ensamblador para que admita los nuevos códigos de operación del eZ80.  Richard Russell también revisó su versión original de BASIC para Z80 y la amplió para que admitiera la mayoría de las características del BBC BASIC V de Acorn, y Dean Belfield también la ha adaptado al Agon desde entonces.  El BASIC V para Agon actualmente solo es compatible con el modo Z80.

# Implementación en el Agon Light

El BBC BASIC para Z80 se ejecuta en modo Z80, es decir, dentro de un segmento de 64 K. El intérprete ocupa unos 16 K de RAM, lo que deja unos 48 K disponibles para los programas y datos del usuario.

Si no estás familiarizado con el lenguaje de programación BASIC o necesitas refrescar tus conocimientos sobre BBC BASIC, consulta la [documentación oficial de BBC BASIC para Agon aquí](https://oldpatientsea.github.io/agon-bbc-basic-manual/0.1/index.html).

(Ten en cuenta que esta documentación también está ligeramente desactualizada y contiene algunas imprecisiones.  Por ejemplo, incluye información incorrecta sobre los comandos PLOT.  Es posible que, en algún momento, fusionemos la documentación de BBC BASIC para Agon con la del sitio web de documentación de la comunidad.)

Para ejecutarlo, cárgalo en memoria y ejecútalo de la siguiente manera desde la línea de comandos de MOS:

```
LOAD bbcbasic.bin
RUN
```

Es posible `CHAIN` (cargar y ejecutar) automáticamente un programa de BBC BASIC pasando el nombre del archivo como parámetro:
```
LOAD bbcbasic.bin
RUN . /path/to/file.bas
```

Ten en cuenta que al pasar un «.» como primer parámetro de RUN se indica a MOS que utilice el valor por defecto (&40000).

BBC BASIC necesita un segmento completo de 64 K, por lo que no se puede ejecutar desde la carpeta de MOS como comando «star».


Si utilizas MOS 2.2.0, puedes cargar y ejecutar BBC BASIC desde la línea de comandos de MOS utilizando:

```
bbcbasic
```

Esto supone que tu copia de BASIC se llama `bbcbasic.bin` y se encuentra bien en la raíz de la tarjeta SD, bien en la carpeta `bin`.

Se puede «encadenar» automáticamente un programa de BBC BASIC pasando el nombre del archivo como parámetro:

```
bbcbasic /path/to/file.bas
```


# Resumen de los cambios específicos de Agon Light

## Comandos estrella

Se admiten los siguientes comandos *

### BYE

Sintaxis: `*BYE`

Sale de BASIC y vuelve a MOS.

### EDIT

Sintaxis: `*EDIT linenum`

Trae una línea al editor para editarla.

### FX

Sintaxis: `*FX osbyte, params`

Ejecuta un comando OSBYTE.

Los únicos comandos OSBYTE compatibles por el momento son:

- 19: Esperar al retroceso de línea vertical

Y a partir de MOS 1.03 o superior

- 11: Establecer el retardo de repetición del teclado en ms (250, 500, 750 o 1000)
- 12: Establece la frecuencia de repetición del teclado en ms (entre 33 y 500 ms)
- 118: Configura el LED del teclado (bit 0: Scroll Lock, bit 1: Caps Lock, bit 2: Num Lock); actualmente no cambia el estado, solo el LED

### VERSIÓN

Sintaxis: `*VERSION`

Muestra la versión actual de BBC BASIC

### Comandos MOS

Además, se puede llamar a cualquiera de los comandos MOS anteponiéndoles un *

Consulta la documentación de MOS para obtener más detalles

## BASIC

Las siguientes instrucciones no están implementadas actualmente:

- ENVELOPE
- ADVAL

Las siguientes instrucciones difieren del estándar de BBC Basic:

### REM

REM no tokeniza ninguna instrucción dentro de los comentarios. Esto es para alinearlo con los literales de cadena de caracteres con vistas a la internacionalización.

### LOAD
### SAVE

Se admiten las siguientes extensiones de archivo:

- `.BBC`: LOAD y SAVE en formato tokenizado de BBC BASIC para Z80
- `.BAS`: LOAD y SAVE en formato de texto sin formato (también `.TXT` y `.ASC`)

Si se omite la extensión de archivo, se asume «.BBC».

### MODE

Los modos difieren de los de la serie de microordenadores BBC. La lista completa se puede consultar [aquí](vdp/Screen-Modes.md) en la documentación del VDP.

### COLOR

Sintaxis: `COLOUR c`

Cambia el color actual de salida del texto

- Si c está entre 0 y 63, se establecerá el color de primer plano del texto
- Si c está entre 128 y 191, se establecerá el color de fondo del texto

Sintaxis: `COLOUR l,p`

Establece el color lógico l como el color físico p

Sintaxis: `COLOUR l,r,g,b`

### GCOL

Sintaxis: `GCOL mode,c`

Establece el color gráfico `c` y el «modo» de las operaciones de pintura gráfica.

Los valores de color se interpretan según el comando COLOUR; es decir, los valores inferiores a 128 establecen el color de primer plano, y los valores superiores a 128 establecen el color de fondo.

Las versiones del VDP anteriores a la 1.04 solo admitían el modo 0, en el que todas las operaciones de dibujo se limitaban a establecer píxeles en pantalla.

La versión 1.04 del VDP introdujo una compatibilidad _parcial_ con el modo 4, que invierte el píxel.  El modo 4 solo se aplicaba a las operaciones de dibujo de líneas rectas.  Este modo afectaba a todas las operaciones de trazado aplicables.

A partir de Console8 VDP 2.6.0, se admiten los 8 modos básicos para todas las operaciones de trazado actualmente compatibles. Ahora se gestionan modos de trazado independientes para los colores de primer plano y de fondo, y el modo se aplica a la operación gráfica.

La gama completa de modos disponibles es la siguiente:

| Modo | Efecto |
| ---- | ------ |
| 0 | Establece el píxel en pantalla en el valor de color de destino |
| 1 | Realiza una operación OR con el píxel en pantalla |
| 2 | Realiza una operación AND con el píxel en pantalla |
| 3 | Realiza una operación EOR con el píxel en pantalla |
| 4 | Invierte el píxel en pantalla |
| 5 | Sin operación |
| 6 | Realiza una operación AND entre el inverso del color especificado y el píxel en pantalla |
| 7 | Realiza una operación OR entre el inverso del color especificado y el píxel en pantalla

### POINT

Sintaxis: `POINT(x,y)`

Devuelve el índice de color físico del color en la posición de píxel (x, y)

### PLOT

Sintaxis: `PLOT mode,x,y`

Para obtener información sobre los distintos modos de PLOT, consulta la [documentación del comando VDP PLOT](vdp/PLOT-Commands.md)

### GET$

Sintaxis: `GET$(x,y)`

Devuelve el carácter ASCII situado en la posición x, y

### GET

Sintaxis: `GET(x,y)` (de BBC BASIC 1.05)

Igual que GET$, pero devuelve el código ASCII del carácter situado en la posición x, y

Sintaxis: `GET(p)`

Lee y devuelve el valor del puerto p del Z80

### SOUND

Sintaxis: `SOUND channel,volume,pitch,duration`

Reproduce un sonido a través del zumbador del Agon Light y la toma de salida de audio
- `Pitch`: de 0 a 255
- `Duration`: de -1 a 254 (duración en vigésimas de segundo; -1 = reproducción continua)

### TIME$

Accede a los datos del RTC del ESP32

Ejemplo:

```
  10 REM CLOCK
  20 :
  30 CLS
  40 PRINT TAB(2,2); TIME$
  50 GOTO 40
```

Nota: Se trata de una variable de cadena virtual; por el momento, solo funciona la obtención de la hora. La configuración aún no está implementada.

### VDU

Los comandos VDU del Agon Light resultarán familiares a quienes hayan programado en máquinas Acorn. Consulta la documentación del [[VDP]] para obtener más detalles sobre los comandos VDU compatibles.

## Ensamblador en línea

BBC BASIC para Z80, al igual que su homólogo para 6502, incluye un ensamblador en línea. Para obtener instrucciones sobre su uso, consulta la [documentación original](https://www.bbcbasic.co.uk/bbcbasic/mancpm/bbc3.html#introduction).

Además del conjunto estándar de instrucciones del Z80, se han añadido las siguientes instrucciones eZ80:

- `MLT`

El ensamblador solo compila código Z80 de 8 bits y, por el momento, no hay planes de ampliar mucho más el conjunto de instrucciones en esta versión.

## Integración con el MOS

En su mayor parte, el MOS es transparente para BASIC; se accede a la mayoría de las operaciones a través del MOS y el VDP mediante sentencias normales de BBC BASIC, con las siguientes excepciones:

### Acceso a las variables de sistema (SysVars) del MOS

El MOS dispone de una pequeña zona de memoria para las variables de estado del sistema (sysvars), que se encuentra en una zona de la RAM fuera del segmento de 64K en el que se ejecuta el BBC BASIC. Para acceder a ellas, tendrás que realizar una llamada OSBYTE

Ejemplo: Imprimir el byte menos significativo del contador del reloj interno
```
10 L%=&00 : REM The sysvar to fetch
20 A%=&A0 : REM The OSBYTE number
30 PRINT USR(&FFF4)
```

La documentación con la lista completa de variables de sistema se puede consultar en la [documentación de la API del MOS](mos/API.md#sysvars).

### Ejecución de comandos «star» con variables

El analizador sintáctico del comando «star» no utiliza el mismo evaluador que BBC BASIC, por lo que, aunque los comandos se puedan ejecutar en BASIC, los nombres de las variables se tratan como literales.

Ejemplo: Esto no funcionará
```
10 INPUT "Filename";f$
20 INPUT "Load Address";addr%
30 *LOAD f$ addr%
```

Para hacerlo correctamente, debes llamar al comando «star» de forma indirecta utilizando el comando OSCLI

Ejemplo: Esto funcionará
```
30 OSCLI("LOAD " + f$ + " " + STR$(addr%))
```