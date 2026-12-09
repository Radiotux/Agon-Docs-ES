# Entrada del teclado

Existen varios métodos diferentes para leer el teclado desde tu código, cada uno con sus ventajas e inconvenientes, por lo que el método que elijas dependerá de tus necesidades específicas en ese momento del código. No tienes por qué ceñirte a un solo método, sino que puedes elegir el más adecuado para una tarea concreta.

## Método 1 - [`mos_getkey`](./API.md#0x00-mos_getkey)

Esta llamada esperará hasta que se pulse una tecla y devolverá el código ASCII de la tecla pulsada.

Este método debe utilizarse con precaución. Al llamar a este método, se esperará indefinidamente hasta que se pulse una tecla, sin otra forma de salir de este estado, salvo reiniciando el sistema.

En ensamblador, un ejemplo podría ser:

```
LD A, 0           ; put 0 into A
RST.LIL 08h       ; make a MOS call with command 0x00 (mos_getkey).
                  ; system will wait until a key is pressed, then...
                  ; A now contains the ascii code of the pressed key
```

La llamada no se ha implementado en AgonDev C, ya que se podría obtener el mismo resultado con el siguiente método, utilizando un bucle si el resultado es 0.


## Método 2: comprobaciones de teclas individuales

El comando de la API MOS `mos_sysvars` devuelve un puntero a la base del área MOS SysVars (variables de estado del sistema/información) en IXU como un puntero de 24 bits. 

En esta área hay almacenados tres bytes de teclado útiles: `sysvar_keyascii`, `sysvar_keymods` y `sysvar_vkeydown`.

###   [`sysvar_keyascii`](./API.md#sysvars) 

El byte situado en el desplazamiento 05h después de `IXU` proporciona un código ASCII de la tecla que se está pulsando en ese momento (o la más reciente si se han pulsado varias), o 0 si no se ha pulsado ninguna tecla.

Esto resulta útil para comprobar si se ha pulsado una sola tecla. Por ejemplo, en el menú de un juego en el que puede haber varias opciones, pero solo se necesita una decisión para continuar.

En ensamblador, un ejemplo podría ser:

```
LD A, 08h         ; put 08h into A
RST.LIL 08h       ; make a MOS call with command 0x08 (mos_sysvars).
                  ; IXU is now loaded with the base address
LD A, (IX + 05h)  ; A is loaded with the byte at offset +05h from the base address
                  ; A now contains the ascii code of the pressed key, or 0 if no key
```

En AgonDev C, se puede utilizar el siguiente ejemplo:

```
#include "agon/vdp.h"

...

uint8_t theKey = vdp_getKeyCode();      // put ascii code, or 0, into theKey
```

### [`sysvar_keymods`](./API.md#sysvars)  

También es posible comprobar el estado de las teclas modificadoras (SHIFT, CTRL, etc.).

El byte situado en el desplazamiento 06h después de IXU proporciona un código de bits de las teclas modificadoras que están pulsadas.

```
LD A, 08h         ; put 08h into A
RST.LIL 08h       ; make a MOS call with command 0x08 (mos_sysvars).
                  ; IXU is now loaded with the base address
LD A, (IX + 06h)  ; A is loaded with the byte at offset +06h from the base address
                  ; A now contains a bit pattern of any modifier keys pressed
```

Los siguientes bits representan las teclas modificadoras correspondientes:

| Bit |  Hex |Modificadora |
| :---: | :---: | :---: |
| 0     | 01h | CTRL |
| 1     | 02h | SHIFT |
| 2     | 04h | ALT Izq. |
| 3     | 08h | ALT Der. |
| 4     | 10h | Mayús |
| 5     | 20h | |
| 6     | 40h | |
| 7     | 80h | WINDOWS |

### [`sysvar_vkeydown`](./API.md#sysvars)   

También puedes realizar una prueba sencilla para comprobar si hay _alguna_ tecla pulsada.

El byte en la posición 18h (sysvar_vkeydown) después de `IXU` indica si hay alguna tecla pulsada. Sin embargo, el valor devuelto representa el último evento de pulsación o liberación de tecla, por lo que podría darse el caso de que el último evento fuera una liberación de tecla, pero otra tecla siguiera pulsada.

```
LD A, 08h         ; put 08h into A
RST.LIL 08h       ; make a MOS call with command 0x08 (mos_sysvars).
                  ; IXU is now loaded with the base address
LD A, (IX + 18h)  ; A is loaded with the byte at offset +18h from the base address
                  ; A now contains 1 if any key is pressed, or 0 if the last event was a key up
```

En AgonDev C también hay dos funciones útiles para ayudar al programador que utilizan esta llamada MOS, y cuya función es bastante obvia. Una esperará hasta que se pulse _cualquier_ tecla, y la otra esperará hasta que no haya ninguna tecla pulsada (todas las teclas sueltas):

```
vdp_waitKeyDown();           
vdp_waitKeyUp();
```

Son útiles para ese escenario de «pulsa cualquier tecla para continuar».

## Método  3 - [`mos_getkbmap`](./API.md#0x1e-mos_getkbmap)       

Este es probablemente el método más complejo, pero también el más completo y flexible. 

El comando de la API de MOS `mos_getkbmap` devuelve un puntero a la dirección base del _mapa del teclado virtual_ de MOS en `IXU` como un puntero de 24 bits. 

El mapa del teclado es una matriz de 16 bytes, en la que cada bit de esos bytes contiene el estado actual de cada tecla del teclado: bit = 1 si está pulsada, bit = 0 si no lo está.

Para saber si hay alguna tecla pulsada (incluidas las teclas modificadoras), lee el byte correspondiente con el desplazamiento indicado en `IXU` y, a continuación, comprueba el bit específico para conocer su estado.

Este método resulta útil para detectar pulsaciones de varias teclas a la vez. Por ejemplo, en un juego en el que son posibles varias direcciones (arriba y derecha), o en el que es necesario detectar simultáneamente un movimiento y la pulsación de un botón de disparo. 

Esto también se puede utilizar para detectar combinaciones menos habituales que no devolverían un carácter ASCII estándar, como pulsar ALT IZQUIERDO y la BARRA ESPACIADORA al mismo tiempo para realizar una función especial.

En ensamblador, un ejemplo podría ser:

```
LD A, 1Eh             ; put 1Eh into A
RST.LIL 08h           ; make a MOS call with command 0x1E (mos_getkbmap).
                      ; IXU is now loaded with the base address of the keyboard map
LD A, (IX + 0Ch)      ; A is loaded with the byte at offset +0Ch from the base address
                      ; A now contains the status of 8 differnt keys
BIT 2, A              ; The Z flag register now determines whether the SPACE key (bit 2) is pressed
JP NZ, SPACE_PRESSED  ; do something as a result of key status
```

En AgonDev C, se puede utilizar el siguiente ejemplo:

```
#include "agon/vdp.h"
#define GETBIT(var, bit)	(( var & (1 << (bit) ) ) ? 1 : 0 )

...

uint8_t keyRead = vdp_getKeyMap($0C);   // read the key map from offset +$0C
if (GETBIT(keyRead, 2)) {               // SPACE key
  // do some code here
}
```

 
La siguiente tabla enumera qué tecla está definida para cada _bit_ dentro de cada _byte_, con un desplazamiento desde $00 hasta $0F:


| IX+\Bit |   7    |   6    |     5     |     4     |    3     |    2     |     1     |     0     |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $00     | CTRL R | SHIFT R| ALT L     | CTRL L    | SHIFT L  | | | ALT R     |
| $01     | | | | | | | | |
| $02     | - | F7     | 8 | F4 | 5 | 4 | 3 | q |
| $03     | Desplazamiento | F10    | F12 | F11 | 7 (teclado numérico)  | 6 (teclado numérico)  | | ⇐ |
| $04     | 0 | 9 | I | 7 | T | E | W | PRT SCR   |
| $05     | BK SPC | ` ~    | | 9 (pad)   | 8 (teclado numérico)  | | | ⇓ |
| $06     | P | O | U | 6 | R | D | 2 | 1 |
| $07     | RePág | Inicio   | Insertar    | Intro (teclado numérico) | - (teclado numérico)  | + (teclado numérico)  | ⇧ | [ |
| $08     | ‘(@)   | K | J | Y | F | X | A | Bloq Mayús   |
| $09     | AvPág | Bloq Num. | ./borr(teclado) | / (teclado)   | | | | Intro     |
| $0A     | ; | L | N | H | G | C | S | |
| $0B     | | - (+)  | | *(teclado numérico)    | | | | BORRAR    |
| $0C     | . >    | , <    | M | B | V | ESPACIO    | Z | TAB |
| $0D     | | | 3(pad)    | 1(pad)    | 0(pad)   | Fin | / ? | |
| $0E     | F9     | F8     | F6 | F5 | F3 | F2 | F1 | ESC |
| $0F     | WIN R  | WIN L  | 2(pad)    | 5(pad)    | 4(pad)   | | | ⇨ |

Las teclas situadas en el área del teclado numérico de un teclado ampliado se indican con (pad).

NOTA: Hay algunas lagunas, por lo que puede que haya más teclas, ya que no se han probado todos los teclados.


## Método  4 - [`mos_editline`](./API.md#0x09-mos_editline) 

Puede haber ocasiones en las que quieras que un usuario introduzca algún texto, o incluso solo un número. La API de MOS ofrece un método útil que permite al usuario escribir una cadena de texto sin que el programador tenga que gestionar cada pulsación de tecla.
El programador debe definir un buffer de bytes donde se almacenará la cadena introducida y, a continuación, invocar el comando `mos_editline`. Ten en cuenta que el buffer debe incluir un byte adicional para el carácter de terminación 0. Por lo tanto, un buffer de 32 bytes contendrá 31 caracteres de la cadena, más el carácter de terminación 0.

Una vez completada la llamada, el registro A contendrá el carácter utilizado para salir.
Si el usuario ha pulsado ENTER, será 13, pero si ha pulsado ESC, será 27. Esto puede utilizarse como comprobación para _cancel_.

También se admiten los comportamientos normales de las teclas, como las teclas de cursor, TAB y las flechas arriba/abajo. Ten en cuenta también que cualquier tecla de acceso rápido definida también funcionará mientras la línea de edición esté activa.

Se pueden establecer varios indicadores en función de la funcionalidad requerida:

El bit 0 de los indicadores define si el buffer debe borrarse antes de mostrarse. Esto permite utilizar el historial anterior como valor por defecto o borrarlo.

El bit 1 de las banderas permite utilizar la tecla TAB para la autocompletación de comandos MOS y nombres de archivo.

El bit 2 de las banderas se puede configurar para desactivar las teclas de acceso rápido.

El bit 3 de las banderas se puede configurar para desactivar el historial de entradas.


En ensamblador, un ejemplo podría ser:

```
LD A, 09h         ; put 09h into A
LD HL, myBuffer   ; HL is where the string data will be stored once entered
LD BC, 32         ; BC is the max length of string to be captured
LD E, 1           ; E contains flags. 1 = buffer will be cleared before use
RST.LIL 08h       ; make a MOS call with command 0x09 (mos_editline).
                  ; the data will now be stored at address starting _myBuffer_
                  ; The A regster will contain the charater used to exit, ESC or ENTER

myBuffer:
    .DS 32        ; define 32 bytes of space for the buffer
```


En AgonDev C, se puede utilizar la función `uint8_t exitCode = mos_editline(buffer, length, flags);`.




