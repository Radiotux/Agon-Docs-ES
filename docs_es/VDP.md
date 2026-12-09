# ¿Qué es el VDP?

El VDP es el procesador de visualización del Agon. Se encarga de:

* La salida de vídeo a través del conector VGA
* La salida de audio a través del zumbador integrado y la toma de audio
* La entrada de teclado a través de un conector PS/2
* La entrada del ratón a través de un conector PS/2 (en el Agon Console8, o con un adaptador en el Agon Light)

Funciona con el coprocesador ESP32-Pico-D4 y utiliza una variante de la biblioteca FabGL (conocida como VDP-gl) para dar soporte a esas funciones.

A un nivel superior, su entrada es un flujo de bytes procedente de la CPU principal eZ80F92 a través de una conexión UART interna de alta velocidad a 1 152 000 baudios (384 000 baudios para las versiones de MOS/VDP anteriores a la 1.03). Este flujo contiene una mezcla de texto y caracteres de control. Estos caracteres de control se asignan a los caracteres de control de la VDU de BBC BASIC, una elección motivada por el hecho de que BBC BASIC para Agon es el lenguaje de programación preinstalado en Agon.  Por ello, nos referimos a los comandos que entiende el VDP como comandos de la VDU.

El ESP32 también envía datos de vuelta al eZ80F92, por ejemplo, datos del teclado e información de la pantalla a través de un protocolo serie personalizado.

## Ejecución de una secuencia VDU

### Desde BBC BASIC

La instrucción `VDU` en BBC BASIC significa, en esencia, «envía estos datos al VDP».  Acepta cualquier número de argumentos enteros entre 0 y 255, separados por comas. Si un valor va seguido inmediatamente de un punto y coma `;` en lugar de una coma, entonces el valor es una palabra en formato little-endian comprendida entre 0 y 65535.

Ejemplo:

`VDU 25, 69, 640; 512;`: Traza un punto en el centro de la pantalla

`VDU 65`: Imprime la letra «A», sin salto de línea

Una sola instrucción `VDU` en BASIC puede contener potencialmente varios comandos que el VDP debe interpretar, o bien un comando VDU podría dividirse en varias instrucciones `VDU`. Otras palabras clave de BASIC que generan salida en pantalla son, en realidad, meras envolturas de secuencias de comandos VDU.

Por ejemplo, los siguientes fragmentos de código son todos directamente equivalentes y dan lugar al envío de un flujo de comandos idéntico al VDP:

```
PLOT 69, 640, 512
PRINT "A";
```
```
VDU 25, 69, 640; 512; 65
```
```
VDU 25
VDU 69
VDU 640; 512;
VDU ASC("A")
```
```
VDU 25, 69, 128, 2, 0, 2, 65
```

### Desde la línea de comandos de MOS (versión 1.03 o superior)

MOS también admite un comando VDU que puede utilizarse para enviar comandos VDU al VDP. Esto resulta útil para probar el VDP sin tener que escribir un programa en BASIC. Su comando es más sencillo que el equivalente en BASIC, ya que solo acepta valores enteros de 8 bits entre 0 y 255, separados por espacios.

Ejemplo:

`VDU 17 15`: Establece el color de primer plano del texto en 15

A partir de la versión 2.2.0 de MOS, el comando `VDU` es ahora más sofisticado y admite el envío de valores de 16 bits, además de los de 8 bits.  Se puede encontrar más información en la [documentación de MOS](MOS.md).

### Desde código ensamblador en MOS

MOS ofrece dos formas de enviar comandos VDU desde código ensamblador.  La primera consiste en utilizar la llamada `RST 10h`, que envía el byte del registro A al VDP.  La segunda consiste en utilizar la llamada `RST 18h`, que sirve para enviar varios bytes al VDP a la vez.  (Ninguna de estas llamadas requiere que se incluya la cadena `VDU` en los datos enviados al VDP, y ambas requieren que se envíen valores binarios sin procesar, en lugar de una cadena ASCII.)

Se puede encontrar más información al respecto en la [documentación de la API de MOS](mos/API.md#rst).


## Secuencias de caracteres VDU

El objetivo es que el VDP del Agon sea lo más compatible posible con el comando VDU del BBC Micro, así como con los comandos VDU compatibles con las versiones posteriores de los BBC BASIC de Acorn y R.T. Russell.  Cuando ha sido necesario, se han añadido algunas extensiones para facilitar las características y la arquitectura propias del Agon.

Para obtener una descripción más detallada de los comandos VDU compatibles con el VDP del Agon, consulta [Comandos VDU](vdp/VDU-Commands.md).

A continuación se ofrece una lista general de las secuencias VDU compatibles:

- `VDU 0`: Nulo (sin operación)
- `VDU 1`: Enviar el siguiente carácter a la «impresora» (si la «impresora» está activada) §§
- `VDU 2`: Activar la «impresora» §§
- `VDU 3`: Desactivar la «impresora» §§
- `VDU 4`: Escribir texto en el cursor de texto
- `VDU 5`: Escribir texto en el cursor gráfico
- `VDU 6`: Activar la pantalla (lo contrario de `VDU 21`) §§
- `VDU 7`: Emitir un pitido corto (BEL)
- `VDU 8`: Mover el cursor un carácter hacia atrás
- `VDU 9`: Mover el cursor un carácter hacia delante
- `VDU 10`: Mover el cursor una línea hacia abajo
- `VDU 11`: Mover el cursor una línea hacia arriba
- `VDU 12`: Borrar el área de texto (`CLS`)
- `VDU 13`: Retorno de carro
- `VDU 14`: Activar modo página *
- `VDU 15`: Desactivar modo página *
- `VDU 16`: Borrar el área de gráficos (`CLG`)
- `VDU 17, colour`: Definir color de texto (`COLOUR`)
- `VDU 18, mode, colour`: Definir color de gráficos (`GCOL mode, colour`)
- `VDU 19, l, p, r, g, b`: Definir color lógico (`COLOUR l, p` / `COLOUR l, r, g, b`)
- `VDU 20`: Restablecer la paleta y los colores de texto/gráficos, así como los modos de dibujo §§
- `VDU 21`: Desactivar pantalla (desactiva el procesamiento de comandos del monitor, excepto para `VDU 1` y `VDU 6`) §§
- `VDU 22, n`: [Seleccionar modo de pantalla](vdp/Screen-Modes.md) (`MODE n`)
- `VDU 23, n`: Reprogramar el carácter de visualización / Comandos del sistema
- `VDU 24, left; bottom; right; top;`: Establecer la ventana gráfica **
- `VDU 25, mode, x; y;`: [Comando PLOT](vdp/PLOT-Commands.md)
- `VDU 26`: Restablecer las ventanas gráficas y de texto **
- `VDU 27, char`: Mostrar un carácter en pantalla §
- `VDU 28, left, bottom, right, top`: Establecer la ventana de texto **
- `VDU 29, x; y;`: Establecer el origen de gráficos
- `VDU 30`: Posicionar el cursor en el origen
- `VDU 31, x, y`: Mover el cursor de texto a la posición x, y (`TAB(x, y)`)
- `VDU 127`: Retroceso

Todos los demás caracteres, es decir, los comprendidos entre 32 y 126 y entre 128 y 255, se envían a la pantalla como ASCII, sin modificaciones.

Cualquier comando de pantalla que el VDP no reconozca (como `VDU 2` al ejecutarse en Quark 1.04) será ignorado.

 \* Requiere VDP 1.03 o superior<BR>
 \** Requiere VDP 1.04 o superior<BR>
 § Requiere Console8 VDP 2.3.0 o superior<BR>
 §§ Requiere Console8 VDP 2.5.0 o superior<BR>


## Comandos VDU 23

`VDU 23` tiene, básicamente, una doble finalidad.  La primera es redefinir los caracteres de visualización de la fuente del sistema, y la segunda es enviar comandos al VDP para controlar y acceder a un comportamiento más sofisticado.

Para obtener más información sobre estos comandos y consultar una lista completa, consulta la sección `VDU 23` del documento [Comandos VDU](vdp/VDU-Commands.md).  Esto incluye la [API de mapas de bits y sprites](vdp/Bitmaps-API.md).

Entre ellos también encontrarás [comandos del sistema](vdp/System-Commands.md), que comienzan por `VDU 23, 0`, la mayoría de los cuales son exclusivos de la plataforma Agon.  Dentro del conjunto de comandos del sistema encontrarás la [API de audio](vdp/Enhanced-Audio-API.md), [API de comandos en buffer](vdp/Buffered-Commands-API.md), [API de fuentes](vdp/Font-API.md), [API de gestión de contexto](vdp/Context-Management-API.md) y [motor de mosaicos](vdp/Tile-Engine.md).


