# Uso de las funciones C de MOS

MOS 3.0 incorporó una nueva API, [mos_getfunction](./API.md#0x50-mos_getfunction), que permite a los programas obtener la dirección de diversas funciones C. Estas funciones cumplen con las convenciones de llamada de Zilog eZ80 C.

Dado que MOS ya ofrece una API muy completa, la gama de funciones C que proporciona esta API es limitada.  Existen, básicamente, tres razones posibles por las que una función se ha puesto a disposición a través de esta API:

1. La función no puede ponerse a disposición a través de una API tradicional de MOS
2. La API equivalente de MOS es difícil de utilizar desde programas escritos en C (en general, porque utiliza el registro `IX(U)`)
3. El acceso directo a la función puede resultar útil por motivos de eficiencia

Es importante señalar que solo se puede acceder a estas funciones desde programas escritos para ejecutarse en el modo ADL del eZ80.  Los programas en modo Z80 no pueden utilizar la API `mos_getfunction` y, aunque pudieran, no podrían utilizar estas funciones, ya que la convención de llamada no es compatible con el código en modo Z80.

La lista completa de funciones disponibles a través de la API `mos_getfunction` se ofrece en la sección [Funciones MOS en C](#functions) que figura a continuación.

## La convención de llamada a funciones en C

La documentación de Zilog sobre su convención de llamada a funciones en C se describe en un documento con el nombre muy llamativo [ZDS II para eZ80Acclaim!: Llamada a funciones en C desde ensamblador y viceversa](https://www.zilog.com/docs/appnotes/an0333.pdf).  Este documento es, en esencia, un extracto editado del «Manual de usuario de ZiLOG Developer Studio II eZ80Acclaim!®», con algunos ejemplos adicionales.

Al considerar los punteros a funciones devueltos por la API `mos_getfunction`, las notas sobre las convenciones de nomenclatura de funciones que aparecen en la documentación de Zilog no son realmente importantes.

Si utilizas estas funciones desde un programa en C, suponiendo que tu compilador comprenda la convención de llamada C de Zilog eZ80 (lo cual es actualmente cierto para todos los compiladores C de la plataforma Agon), tendrás que indicar a tu compilador el prototipo de la función.

Los detalles subyacentes sobre cómo funciona la convención de llamada de funciones en C no deberían ser importantes para ti si solo utilizas estas funciones desde C. Puedes pasar directamente a las descripciones de las [funciones disponibles](#functions) de la API `mos_getfunction`.

Sin embargo, si utilizas estas funciones desde ensamblador, tendrás que comprender cómo funciona la convención de llamada.

### Pase de parámetros a las funciones

Los parámetros de las funciones se pasan en la pila en orden inverso; es decir, el parámetro situado más a la derecha se empuja primero, y el situado más a la izquierda, en último lugar.  Por lo tanto, el argumento situado más a la izquierda se encuentra en la parte superior de la pila cuando se llama a la función.

Tras una llamada a una función, el llamante es responsable de limpiar la pila (stack).  Esto significa que el llamante debe retirar los argumentos de la pila (stack) una vez que la función haya devuelto el resultado.

Los argumentos de diferentes tipos tienen siempre un tamaño que es múltiplo de 3 bytes, fundamentalmente porque los registros del eZ80 tienen 3 bytes de ancho en modo ADL.  Dado que la mayoría de los tipos de variables no tienen un tamaño múltiplo de 3 bytes, algunos bytes insertados en la pila serán ignorados por las funciones que acepten argumentos de esos tipos. Los compiladores de C que admitan la convención de llamada C del eZ80 lo entenderán automáticamente e ignorarán cualquier byte de relleno adicional en la pila al gestionar los argumentos de las funciones.  Por ejemplo, un tipo `char` tiene un tamaño de 1 byte y se rellenará hasta 3 bytes al pasarse a una función. El compilador ignorará automáticamente los 2 bytes adicionales.

La siguiente tabla ofrece una guía sobre los tipos de argumentos que se pueden pasar a las funciones, su tamaño y cómo se organizan en la memoria de la pila. Dado que los nombres de los tipos pueden variar, la tabla puede mostrar varios nombres comunes utilizados para el mismo tipo subyacente, y no es exhaustiva.  Por ejemplo, la tabla no incluye `int8_t`, `unsigned char` ni `BYTE`, ya que son esencialmente equivalentes a `char` y `uint8_t`.  La columna «memoria» muestra cómo se organizan los valores, desde el byte menos significativo hasta el más significativo.  Siempre es un múltiplo de 3 bytes, y cada byte de valor individual se muestra como `xx`; los bytes que la función ignorará se muestran como `??`.

| Tipo | Tamaño nativo | Tamaño en la pila (stack) | Memoria (de menor a mayor) |
|------|-------------|---------------|----------------------|
| `char`/`uint8_t` | 1 byte | 3 bytes | `xx ?? ??` |
| `short`/`uint16_t` | 2 bytes | 3 bytes | `xx xx ??` |
| `int`/`uint24_t` | 3 bytes | 3 bytes | `xx xx xx` |
| `long`/`uint32_t` | 4 bytes | 6 bytes | `xx xx xx xx ?? ??` |
| `long long`/`uint64_t` | 8 bytes | 9 bytes | `xx xx xx xx xx xx xx xx ??` |
| `float` | 4 bytes | 6 bytes | `xx xx xx xx ?? ??` |
| `double` | 4 bytes | 6 bytes | `xx xx xx xx ?? ??` |
| `void *` (cualquier puntero) | 3 bytes | 3 bytes | `xx xx xx` |

* Como se ha indicado anteriormente, los tipos de esta tabla no son exhaustivos, y los tipos similares de la misma longitud o tamaño se tratarán de la misma manera.
* `uint24_t` no forma parte del estándar C, pero puede ser compatible con algunos compiladores que admiten el eZ80.  Dado que el eZ80 incluye varios registros de 24 bits cuando se encuentra en modo ADL, este es también el tipo entero predeterminado `int` utilizado por estos compiladores.
* El compilador C de Zilog no admite los tipos `long long`/`uint64_t`, y no forma parte de su estándar de convención de llamada en C, pero es una extensión habitual que admiten otros compiladores para el eZ80. Este tipo no lo utiliza actualmente ninguna de las funciones disponibles en la API `mos_getfunction`, pero se incluye para completar la información.
* Debido a las limitaciones de la arquitectura eZ80, tanto `float` como `double` son valores de coma flotante de 32 bits de precisión simple según el estándar IEEE-754 para los compiladores destinados al eZ80.

### Llamada a funciones C desde ensamblador

Dado que los valores se pasan a las funciones mediante la pila (stack), el proceso de llamar a una función C desde ensamblador consiste, por lo general, en apilar los argumentos en orden inverso.  Como se ha señalado anteriormente, todos los argumentos deben tener un tamaño múltiplo de 3 bytes; la naturaleza del eZ80 cuando se ejecuta en modo ADL es tal que, dado que solo se pueden apilar registros anchos en la pila (stack), siempre se apilarán 3 bytes en la pila (stack).  Esto significa que, si tienes un valor de 8 bits en un registro de 8 bits para un argumento de 8 bits (por ejemplo, un `BYTE` o un `char`), solo tienes que asegurarte de que el valor se encuentre en el registro menos significativo de un registro de 3 bytes y, a continuación, apilar ese registro en la pila (stack).  La función ignorará los otros dos bytes.

La API `mos_getfunction` devuelve un puntero a la función solicitada en el registro `HLU`.  En principio, tu programa tiene que «llamar» a esta función, pero el eZ80 no dispone de una versión de la instrucción `CALL` que permita utilizar un registro como dirección de llamada.  Sin embargo, existe una instrucción `JP (HL)`. Hay más de una forma de utilizar esta instrucción para «llamar» a una función, pero la más sencilla es probablemente la siguiente:

```Z80
; Call a function pointer in HL
; use `CALL call_HL` to call the function, ensuring return address is pushed
.call_HL	JP (HL)
```

Una vez hecho esto, para llamar a una función proporcionada por la API `mos_getfunction` desde código ensamblador del eZ80, se haría lo siguiente:

1. Empujar los argumentos a la pila en orden inverso
2. Asegurarse de que el registro `HLU` contenga la dirección de la función que se va a llamar
3. Ejecutar una instrucción `CALL call_HL` para empujar la dirección de retorno a la pila
4. La ejecución continúa tras esa llamada, con el valor de retorno establecido según la convención de llamada
5. Retirar los argumentos de la pila (stack)

El paso 2 aquí podría consistir en una llamada a `mos_getfunction` en ese momento del proceso, o bien podría realizarse antes en el programa.  Sin embargo, ten en cuenta que en el futuro podrían surgir algunos [problemas con el almacenamiento en caché de punteros a funciones](#modules) cuando [los módulos MOS](./Modules.md), por lo que te recomendamos que leas las indicaciones que figuran a continuación.

### Valores de retorno

El valor de retorno de una función se colocará en uno o varios de los registros del eZ80.

Los registros concretos que se utilicen dependerán del tipo del valor devuelto.  La siguiente tabla muestra cómo se devuelven los diferentes tipos de valores de retorno.  Al igual que en la tabla anterior sobre los argumentos, los tipos de esta tabla no son exhaustivos, y los tipos similares de la misma longitud o tamaño se tratarán de la misma manera. Algunos tipos se devuelven en varios registros; la tabla siguiente ilustra el contenido de los registros desde el byte más significativo hasta el menos significativo.

| Tipo | Registros de retorno | Contenido de los registros |
|------|------------------|-------------------
| `char`/`uint8_t` | `A` | `xx` |
| `short`/`uint16_t` | `HLU` | `?? xx xx` |
| `int`/`uint24_t` | `HLU` | `xx xx xx` |
| `long`/`uint32_t` | `E:HLU` | `xx: xx xx xx` |
| `long long`/`uint64_t` | `BC:DEU:HLU` | `?? xx xx: xx xx xx: xx xx xx` |
| `float` | `E:HLU` | `xx: xx xx xx` |
| `double` | `E:HLU` | `xx: xx xx xx` |
| `void *` (cualquier puntero) | `HLU` | `xx xx xx` |

* Como se ha señalado anteriormente, los tipos de esta tabla no son exhaustivos, y los tipos similares de la misma longitud o tamaño se tratarán de la misma manera
* Al igual que en la tabla de argumentos, `uint24_t` no forma parte del estándar C, y el tipo `int` es un valor de 24 bits
* Al igual que en la tabla de argumentos, `long long`/`uint64_t` no forma parte del estándar de convención de llamada de Zilog C, pero es una extensión común que admiten otros compiladores para el eZ80.  Actualmente, ninguna de las funciones disponibles en la API `mos_getfunction` utiliza este tipo, pero se incluye para completar la información.

## Funciones disponibles en la API `mos_getfunction` {#functions}

Las siguientes funciones están disponibles en la [API `mos_getfunction`](./API.md#0x50-mos_getfunction).

Cabe señalar que, aunque las API de MOS devuelven valores de `FRESULT` o valores de «estado» en el registro de 8 bits `A`, la mayoría de las funciones subyacentes devuelven un `FRESULT` o un `int` como estado, que en realidad son valores de 24 bits.  La convención de llamada implica que se devolverán en `HL(U)`.

Esta lista está completa a fecha de la versión 3.0 de MOS, pero puede cambiar en futuras versiones de MOS para incluir funciones adicionales.

### 0x00 - `BYTE	SD_init();`

Inicializa el sistema de gestión de tarjetas SD de bajo nivel. 

### 0x01 - `BYTE	SD_readBlocks(DWORD sector, BYTE *buf, WORD count);`

Lee datos de sector sin procesar de la tarjeta SD.

`DWORD` es un valor de 32 bits, `WORD` es un valor de 16 bits y `BYTE` es un valor de 8 bits.  El puntero `buf` apunta a un buffer de datos que se rellenará con los datos leídos de la tarjeta SD.  El parámetro `count` indica cuántos bytes se deben leer de la tarjeta SD.

### 0x02 - `BYTE	SD_writeBlocks(DWORD sector, BYTE *buf, WORD count);`

Escribe datos de sector sin procesar en la tarjeta SD.

Esta función funciona de manera similar a la función `SD_readBlocks`.  El puntero `buf` es aquí un puntero al buffer de datos utilizado para escribir en la tarjeta SD.

### 0x03 - n/a

La llamada a `mos_getfunction` solicitando este número de función se ejecutará correctamente, pero devolverá un puntero `NULL`.

Reservado para una posible función futura `SD_status`

### 0x04 - n/a

La llamada a `mos_getfunction` solicitando este número de función se realizará con éxito, pero devolverá un puntero a `NULL`.

Reservado para una posible función futura `SD_ioctl`

### 0x05 - `int	f_printf (FIL* fp, const TCHAR* str, ...);`

La función `f_printf` de FatFS. Esta función está documentada en la [documentación de FatFS](http://elm-chan.org/fsw/ff/doc/printf.html).

### 0x06 - `FRESULT	f_findfirst (DIR* dp, FILINFO* fno, const TCHAR* path, const TCHAR* pattern);`

La función `f_findfirst` de FatFS, equivalente a la [`ffs_dfindfirst`](./API.md#0x94-ffs_dfindfirst).  Esta función está documentada en la [documentación de FatFS](http://elm-chan.org/fsw/ff/doc/findfirst.html).

Ten en cuenta que, para las funciones en C, un `FRESULT` es de tipo `int` y, por lo tanto, se devolverá en el registro `HLU`.  Esto difiere de las API MOS para FatFS, que devuelven un valor de 8 bits de tipo `FRESULT`.  No obstante, los valores de retorno son idénticos en el resto de aspectos.

### 0x07 - `FRESULT	f_findnext (DIR* dp, FILINFO* fno);`

La función `f_findnext` de FatFS, equivalente a la llamada a la API [`ffd_dfindnext`](./API.md#0x95-ffs_dfindnext)]. Esta función está documentada en la [documentación de FatFS](http://elm-chan.org/fsw/ff/doc/findnext.html).

Al igual que con la función `f_findfirst`, un `FRESULT` es de tipo `int` y se devolverá en el registro `HLU`.

### 0x08 - `BYTE	open_UART1(UART * pUART);`

Equivalente a la llamada a la API [`mos_uopen`](./API.md#0x15-mos_uopen)].  Consulta la documentación de la API para obtener más detalles sobre la estructura `UART`.

### 0x09 - `int		setVarVal(char * name, void * value, char ** actualName, BYTE * type);`

La función subyacente que utiliza la llamada a la API [`mos_setvarval`](./API.md#0x30-mos_setvarval)].  Consulte la documentación de la API para obtener información sobre los nombres y tipos de las variables.

Ten en cuenta que el funcionamiento de esta función difiere ligeramente del de la API; la API se encarga de crear punteros para algunos argumentos y de obtener los valores de los mismos para devolverlos en registros.

Los parámetros son los siguientes:
- `name` es el nombre de la variable que se va a establecer. Al igual que con la API, si este nombre es un patrón, se establecerá el primer nombre que coincida, a menos que se haya proporcionado un puntero `actualName`.
- `value` es un puntero al valor que se va a establecer o, si se establece una variable de tipo numérico, será el número real que se va a establecer.
- `actualName` es un puntero a un puntero a una cadena.  Proporcionar este puntero es opcional, pero si se establece, en la primera llamada el puntero al que apunta deberá establecerse en `NULL`. Una vez llamada la función, el puntero se establecerá en la cadena de nombre real de la variable que se haya establecido.  Ten en cuenta que es importante no modificar esa cadena de caracteres de ninguna manera.  Si has utilizado un patrón en el parámetro `name` y has proporcionado un puntero `actualName`, las llamadas posteriores a esta función establecerán la siguiente variable que coincida con el patrón, y el puntero `actualName` se actualizará en consecuencia.
- `type` es un puntero a un `BYTE` para el tipo de variable que se va a establecer.  Esto es obligatorio. Este valor se actualizará tras la llamada a la función para reflejar el tipo real de la variable que se ha establecido; ten en cuenta que los tipos de variable 3 y 4 («expandido» y «cadena literal») se sustituirán por «cadena» o «número», según corresponda.

El valor de retorno es un [código de estado MOS](./API.md#status-codes), que se encontrará en el registro `HLU`.

### 0x0A - `int		readVarVal(char * namePattern, void * value, char ** actualName, int * length, BYTE * typeFlag);`

La función subyacente que utiliza la llamada a la API [`mos_readvarval`](./API.md#0x31-mos_readvarval)].

Esta función es muy similar a la función `setVarVal`, y sus argumentos funcionan de manera muy parecida. Estas son las diferencias:

- `value` puede ser `null` para medir la longitud de una variable, pero, por lo demás, siempre debe apuntar a un buffer en el que se leerá o copiará el valor de la variable.  Esto contrasta con la función `setVarVal`, que acepta un número sin formato como valor que se va a asignar a variables de tipo «número».
- Se requiere un puntero a un valor de 24 bits de tipo `length`.  Al inicio, este indica la longitud del buffer de tipo `value`, si se ha proporcionado alguno.  Si se encuentra una variable coincidente, este valor siempre se actualizará para reflejar la longitud total de la variable que se ha leído, o será `0` si no se ha encontrado ninguna variable.
- Se requiere el puntero `typeFlag`. Al inicio, si el valor al que apunta es `3`, la variable que se está leyendo se «expandirá» antes de ser devuelta.  Esto significa que, si la variable que se está leyendo es de tipo «macro», la cadena devuelta será la cadena expandida, en la que las variables a las que hace referencia la macro se habrán sustituido por sus valores. Si la variable que se está leyendo es un «número», se convertirá en una cadena.  Al regresar, este valor se establecerá en el tipo subyacente de la variable que se haya leído, si se ha encontrado alguna variable.

El valor de retorno de esta función es un [código de estado MOS](./API.md#status-codes), que se encontrará en el registro `HLU`.  Si se ha proporcionado un buffer `value` y se ha encontrado la variable, el valor se copiará en dicho buffer.  Si el buffer no era lo suficientemente grande como para contener la variable, se copiará en él la parte de la variable que quepa; el registro `length` reflejará la longitud total de la variable (que será mayor que la parte copiada) y la función devolverá un código de estado de «falta de memoria».

### 0x0B - `int		gsTrans(char * source, char * dest, int destLen, int * read, BYTE flags);`

La función subyacente que utiliza la llamada a la API [`mos_gstrans`](./API.md#0x34-mos_gstrans)].

La funcionalidad «GSTrans» de MOS se utiliza para traducir una cadena de origen que pueda incluir referencias a [variables del sistema](./System-Variables.md) en una nueva cadena con dichas variables expandidas. También puede convertir otras secuencias de caracteres especiales en caracteres no imprimibles.  Se puede encontrar orientación al respecto en la documentación del comando [`echo`](./Star-Commands.md#echo) «star».

Los argumentos de esta función son los siguientes:

- `source` es un puntero a la cadena «plantilla» de origen que se va a traducir
- `dest` es un puntero al buffer de destino donde se escribirá la cadena traducida.  Si se establece en `NULL`, la función no escribirá en el buffer, pero seguirá calculando la longitud de la cadena traducida.
- `destLen` es el tamaño del buffer de destino, si se proporciona uno
- `read` es un puntero a un entero en el que se almacena el número de caracteres traducidos leídos desde la fuente
- `flags` es un conjunto de banderas que controlan cómo se realiza la traducción. Estas banderas se describen en la documentación de la API [`mos_gsinit`](./API.md#0x32-mos_gsinit)].

Los punteros `source` y `read` son siempre obligatorios.  El puntero `dest` es opcional, pero si se proporciona, no puede ser el mismo que el puntero `source`.

El proceso GSTrans realiza, básicamente, una llamada a la [`mos_gsinit`](./API.md#0x32-mos_gsinit) API y, a continuación, llama a [`mos_gsread`](./API.md#0x33-mos_gsread) hasta llegar al final de la cadena de origen.

Esta función devuelve un [código de estado MOS](./API.md#status-codes), que se encontrará en el registro `HLU`. Son posibles varios valores de retorno, que pueden indicar que la cadena de origen no era válida o que se han producido otros errores diversos.

### 0x0C - `int	substituteArgs(char * template, char * args, char * dest, int length, BYTE flags);`

La función subyacente que utiliza la llamada a la API [`mos_substituteargs`](./API.md#0x35-mos_substituteargs) para realizar [la sustitución de argumentos](./Argument-Substitution.md).

Esta función funciona de manera muy similar a su correspondiente llamada a la API. Para obtener información sobre los argumentos de esta función, consulte la documentación de la API.

El valor de retorno de esta función es la longitud total de la cadena sustituida.  Si se ha proporcionado un buffer de destino que no es lo suficientemente grande como para contener toda la cadena sustituida, la función llenará el buffer con la parte de la cadena sustituida que quepa.

### 0x0D - `int	resolvePath(char * filepath, char * resolvedPath, int * length, BYTE * index, DIR * dir, BYTE flags);`

La función subyacente que utiliza la llamada a la API [`mos_resolvepath`](./API.md#0x38-mos_resolvepath)].

La función `resolvePath` resuelve una ruta de archivo.  El uso principal de esta función es tomar una ruta de archivo de estilo MOS que pueda incluir un [prefijo de ruta](./System-Variables.md#path-variables) o utilice otras [variables del sistema](./System-Variables.md), y resolverla en una ruta completa que pueda ser utilizada por el sistema de archivos subyacente, es decir, las [API de FatFS](./API.md#fatfs-commands).  También puede utilizarse para buscar archivos dentro de un directorio que coincidan con un patrón determinado.

Los argumentos de esta función son los siguientes:

- `filepath` es un puntero a la cadena de la ruta de archivo que se va a resolver
- `resolvedPath` es un puntero al buffer donde se escribirá la ruta resuelta.  Si se establece en `NULL`, la función calculará la longitud de la ruta resuelta.
- `length` es un puntero a un entero que, al inicio, indica el tamaño del buffer `resolvedPath`. Al finalizar, se establecerá en la longitud de la ruta resuelta.
- `index` es un puntero a un `BYTE` que se utiliza para llevar un registro de qué versión de un prefijo de ruta se está utilizando.  Se emplea al resolver rutas que utilizan un prefijo cuya variable de sistema correspondiente contiene varios valores.  Si el puntero `index` se establece en `NULL`, solo se devolverá la primera ruta que coincida.  Esto permite recorrer manualmente los prefijos disponibles.
- `dir` es un puntero a un objeto `DIR`. Es opcional, pero si no se proporciona, la función solo podrá devolver la primera ruta que coincida.  Si se proporciona un objeto `DIR`, se pueden realizar llamadas repetidas a esta función para encontrar todas las rutas que coincidan. Esto resulta útil para encontrar archivos que coincidan con un patrón determinado.
- `flags` es un conjunto de banderas que controlan cómo se resuelve la ruta.  Estas banderas se describen en la documentación de la API [`mos_resolvepath`](./API.md#0x38-mos_resolvepath)].

Esta función devolverá un [código de estado MOS](./API.md#status-codes) en el registro `HLU`.  Para obtener más información sobre los posibles valores de retorno, consulta la documentación de la API de la [`mos_resolvepath`](./API.md#0x38-mos_resolvepath).

### 0x0E - `int getDirectoryForPath(char * srcPath, char * dir, int * length, BYTE index);`

La función subyacente que la llamada a la API [`mos_getdirforpath`](./API.md#0x39-mos_getdirforpath)].

Esta función devolverá el directorio correspondiente a una ruta de archivo dada, omitiendo el nombre del archivo final.

Los argumentos de esta función son los siguientes:

- `srcPath` es un puntero a la cadena de ruta del archivo que se va a resolver
- `dir` es un puntero al buffer donde se escribirá la ruta resuelta.  Si se establece en `NULL`, la función calculará la longitud de la ruta resuelta.
- `length` es un puntero a un entero que, al inicio, indica el tamaño del buffer `dir`.  Al salir, se establecerá en la longitud de la ruta resuelta.
- `index` se utiliza para determinar qué versión de un prefijo de ruta se utiliza

Esta función se dedica exclusivamente a la manipulación de cadenas.  No realiza ninguna operación del sistema de archivos, 

Esta función devuelve un [código de estado MOS](./API.md#status-codes), en el registro `HLU`.  Si la ruta contiene un prefijo que no se reconoce, o si el prefijo se ha reconocido pero el valor de `index` está fuera de rango, la función devolverá un código de estado «sin ruta».

### 0x0F - `int resolveRelativePath(char * path, char * resolved, int * length);`

Esta es la función subyacente que utiliza [`mos_api_getabsolutepath`](./API.md#0x3c-mos_getabsolutepath).

Esta función toma una ruta relativa —es decir, una que puede contener componentes de ruta `.` o `..`— y la resuelve en una ruta absoluta.  Ten en cuenta que esta función no realiza una resolución de la ruta de archivo, es decir, no resolverá ningún prefijo de ruta ni variable del sistema.  Sin embargo, esta función verifica que la ruta proporcionada sea válida (al menos en cuanto a si existe el directorio que la contiene) y devolverá un error si no lo es.

En el momento de redactar este documento, esta función requiere que se proporcionen tanto el argumento de origen `path` como un puntero de destino `resolved`.  Para armonizarla con otras funciones, esto podría cambiar en el futuro para permitir que el puntero `resolved` sea `NULL` con el fin de calcular la longitud de la ruta resuelta.  Al igual que con las demás funciones mencionadas anteriormente, el puntero `length` se utiliza para indicar el tamaño del buffer de destino y se actualizará para reflejar la longitud de la ruta resuelta.

Devuelve un [código de estado MOS](./API.md#status-codes), en el registro `HLU`.

### 0x10 - `void * getsysvars()`

Devuelve un puntero al área de variables del sistema. Equivalente directamente a la llamada a la API [`mos_sysvars`](./API.md#0x08-mos_sysvars)].

El puntero a las variables del sistema se devolverá en el registro `HLU`.

### 0x11 - `void * getkbmap()`

Devuelve un puntero al mapa del teclado.  Equivalente directamente a la llamada a la API [`mos_getkbmap`](./API.md#0x1e-mos_getkbmap).

El puntero al mapa del teclado se devolverá en el registro `HLU`.


## Nota para el futuro: módulos MOS {#modules}

Es muy probable que una futura versión de MOS introduzca un [sistema de módulos](./Modules.md) que permita cargar y descargar algunas partes de MOS en tiempo de ejecución.

Esto significa que la dirección de una función devuelta por la API `mos_getfunction` podría no ser válida si el módulo que la proporciona se ha descargado.

Las funciones proporcionadas por «Core MOS» siempre estarán presentes.  Por el momento, aún no se han concretado los detalles exactos de lo que se incluirá en «Core MOS», pero es probable que se incluyan todas las API y los comandos «star» presentes en MOS 2.3.  Aunque es probable que algunas de las nuevas características añadidas en MOS 3.0 también se incluyan en «Core MOS», no todas lo estarán.

Por ahora, la forma más segura de utilizar la API `mos_getfunction` sería llamarla cada vez que se necesite utilizar una función, inmediatamente antes de llamar a la función que devuelve. Esto debería garantizar que el módulo que contiene la función se haya cargado y esté presente en la memoria.

