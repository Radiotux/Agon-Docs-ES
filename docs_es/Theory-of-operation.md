# Introducción a la plataforma informática Agon Light

Agon Light, y sus variantes, es una plataforma informática de estilo retro diseñada para ser económica y fácil de fabricar, utilizando componentes fácilmente disponibles.

La plataforma está diseñada para ser fácil de entender y de programar.  Está concebida como una plataforma adecuada para aprender sobre informática y programación.

Ten en cuenta que esta es una guía preliminar sobre la plataforma Agon Light y que está sujeta a cambios.  La plataforma Agon Light aún se encuentra en fase de desarrollo y esta guía aún se está redactando.


## El hardware de Agon Light

### El procesador principal

El procesador principal en el que se ejecutan los programas es un eZ80. Se trata de un microcontrolador basado en el procesador Zilog Z80, que se utilizó en muchos ordenadores y máquinas recreativas en las décadas de 1970 y 1980.  El eZ80 es una versión moderna del Z80, con algunas mejoras.  Cuenta con 512 KB de RAM, lo que supone una cantidad considerablemente mayor que los 64 KB habituales en la década de 1980.  Además, el chip eZ80 incorpora una interfaz para tarjetas SD, lo que permite utilizar una tarjeta SD como medio de almacenamiento.

El eZ80 fue elegido como procesador principal del Agon Light debido a su histórica omnipresencia y a que todavía se fabrica en la actualidad.  Se trata de un procesador relativamente sencillo, fácil de comprender y programar.

El eZ80 ejecuta un sistema operativo llamado [MOS](MOS.md)]. Se trata de un sistema operativo relativamente sencillo, diseñado para proporcionar funciones básicas a los programas. En el Agon Light se pueden utilizar sistemas operativos alternativos, como el CP/M, pero MOS es el sistema operativo predeterminado.

### El procesador de visualización de vídeo, o VDP

Aunque el eZ80 se sigue fabricando hoy en día, ninguno de los chips de vídeo que se utilizaban en los ordenadores de los años 70 y 80 se sigue fabricando, por lo que se necesita una solución diferente para la salida de vídeo.  Para resolver este problema, el Agon Light utiliza un procesador de vídeo independiente, al que denominamos VDP (Video Display Processor). Este chip se encarga de la salida de sonido y vídeo, así como de la entrada del teclado y el ratón.  Técnicamente, se trata de un chip ESP32-Pico-D4, al que se le ha acoplado un chip de 8 MB de RAM que se utiliza para almacenar mapas de bits, muestras de sonido, fuentes y otros datos.

Sin embargo, los detalles técnicos exactos del VDP no son importantes para la mayoría de los programadores: en la plataforma Agon, desde una perspectiva de software, el VDP está diseñado para utilizarse a través de una [API sencilla](VDP.md), con los detalles de su funcionamiento ocultos.  De hecho, al utilizar un emulador del Agon Light, el chip VDP no se emula en absoluto; en su lugar, el emulador ejecuta una versión compilada del firmware del VDP utilizando el hardware de vídeo y audio del ordenador anfitrión.


En la práctica, el diseño del Agon Light consiste en dos ordenadores en uno.  El eZ80 es el ordenador que se utiliza para ejecutar programas, y el VDP es un ordenador terminal inteligente que dibuja la pantalla, reproduce sonido y gestiona las interfaces del teclado y el ratón[^1].  El eZ80 y el VDP se comunican entre sí mediante una interfaz serie de alta velocidad.


Otros ordenadores de inspiración retro adoptan un enfoque diferente para resolver el problema de la salida de vídeo.  A menudo, esto implica el uso de un chip FPGA, que es un chip que puede programarse para comportarse como cualquier otro chip. Se trata de una solución muy flexible, pero también muy cara. El Agon Light adopta un enfoque diferente, utilizando un chip procesador de vídeo independiente, que es mucho más barato que un FPGA.


El uso de lo que, en la práctica, es un ordenador independiente para el VDP en la plataforma Agon crea una diferencia arquitectónica significativa con respecto a muchos ordenadores domésticos clásicos de la era de los 8 bits, los 16 bits y los primeros 32 bits.  Esos ordenadores clásicos solían utilizar un área compartida de memoria a la que tanto el procesador principal como el procesador de vídeo tenían acceso.  Esta memoria compartida se utilizaba para almacenar la memoria de pantalla, y el procesador principal escribía en ella para actualizar la pantalla.  Este no es el caso de la plataforma Agon.  El eZ80 y el VDP no comparten memoria, y el VDP no tiene acceso a la RAM del eZ80.  Esto significa que el VDP no puede leer directamente la memoria de pantalla, y el eZ80 no puede escribir directamente en ella.  En su lugar, hay que enviar comandos al VDP para que dibuje elementos en la pantalla, y hay que enviar comandos al eZ80 para que lea datos de la pantalla.  Esta es una diferencia significativa con respecto a muchos ordenadores clásicos, y es algo que los programadores deben tener en cuenta a la hora de escribir programas para la plataforma Agon.


## La plataforma de software Agon

Desde el punto de vista del software, una fuente de inspiración importante para el Agon Light fue el BBC Micro, un ordenador muy popular en el Reino Unido en la década de los 80, diseñado y fabricado por Acorn Computers Ltd. (Acorn diseñó posteriormente el procesador ARM, que actualmente es el diseño de procesador más utilizado en el mundo).  El BBC Micro formaba parte del «Computer Literacy Project» de la BBC, un proyecto destinado a acercar los ordenadores a la población del Reino Unido, con especial énfasis en la educación. El BBC Micro se diseñó para que fuera fácil de usar y para que lo utilizaran los niños en los colegios.

Existen varias diferencias significativas entre el Agon Light y el BBC Micro, pero las dos más importantes son el procesador principal y el sistema de vídeo.  El BBC Micro se basaba en la CPU 6502, que competía con el Z80. El 6502 era un procesador más sencillo que el Z80, su fabricación resultaba más económica y, dada su relativa simplicidad, solía ser significativamente más rápido que el Z80.  El 6502 se utilizó en muchos ordenadores y consolas de videojuegos populares de las décadas de 1970 y 1980, entre ellos el Apple II, el Commodore 64 y el Atari 2600.  El Z80 se utilizó en muchos otros ordenadores populares de las décadas de 1970 y 1980, entre ellos el Sinclair ZX80, el Sinclair ZX81, el Sinclair Spectrum, el Amstrad CPC y el MSX.  Sin embargo, el BBC Micro se diseñó desde cero para ser un ordenador capaz de albergar varios procesadores, y la primera opción de segundo procesador disponible para este ordenador fue el Z80.  Se desarrolló una versión de BBC BASIC para el segundo procesador Z80 de Acorn, y esta es la versión de BBC BASIC en la que se basa directamente el Agon Light.


### BBC BASIC

Una parte importante del BBC Micro era el BBC BASIC, una versión muy apreciada del lenguaje de programación BASIC.  En comparación con otras versiones de BASIC, el BBC BASIC era muy potente, ya que incluía muchas características avanzadas, como procedimientos, funciones y recursividad.  También incluía numerosos comandos para gráficos y sonido, lo que facilitaba la creación de juegos y otros programas que utilizaban gráficos y sonido.

La versión original de BBC BASIC para el procesador 6502 del BBC Micro fue escrita por Sophie Wilson, de Acorn.  La versión de BBC BASIC para el Z80 fue escrita por Richard T. Russell y se basó en la versión original de Sophie Wilson.  Concretamente, es prácticamente equivalente al BBC BASIC 4 que se utilizaba en la serie de ordenadores BBC Master. La versión de BBC BASIC para el Agon Light se basa directamente en la versión de R. T. Russell y es en gran medida compatible con la versión para el BBC Micro.

BBC BASIC cuenta con un ensamblador integrado, lo que permite incrustar código máquina en los programas BASIC. Se trata de una característica muy potente que permite escribir programas que aprovechan toda la potencia del procesador. El código máquina puede ejecutarse muchas veces más rápido que el BASIC interpretado.  Cabe señalar que la versión de BASIC para el Z80 que se utiliza en la plataforma Agon tiene un ensamblador para el Z80 integrado, mientras que la versión original de BASIC para el 6502 del BBC Micro incluía un ensamblador para el procesador 6502.  Por lo tanto, los programas escritos para el BBC Micro que incluyan código ensamblador no se ejecutarán en el Agon Light sin reescribir dichas rutinas ensambladas.

#### Versión ADL de BBC BASIC

Actualmente existe una versión más reciente de BBC BASIC para la plataforma Agon conocida como la «versión ADL».  La versión original de BBC BASIC para el Z80 estaba limitada a funcionar con 64 KB de RAM. Esta limitación se debía a que el procesador Z80 solo tiene 16 líneas de dirección (también denominadas «bus de direcciones de 16 bits»), por lo que, técnicamente, solo puede direccionar 64 KB de RAM.

La nueva CPU eZ80 utilizada en el Agon Light cuenta con un bus de direcciones de 24 bits, lo que significa que, en teoría, puede direccionar hasta 16 MB de RAM.  Los equipos Agon Light vienen con 512 KB de RAM conectados a la CPU eZ80.

Para permitir que los programas aprovechen esta RAM adicional, así como otras nuevas prestaciones, el eZ80 cuenta con extensiones conocidas como «modo ADL». Este modo amplía la mayoría de los registros del procesador a 24 bits y permite el uso de la RAM adicional.  La versión ADL de BBC BASIC está diseñada para aprovechar esta RAM adicional y permitir la creación de programas que utilicen más de 64 KB de RAM.

La versión ADL de BBC BASIC también incluye modificaciones en el ensamblador para permitir el uso de las nuevas instrucciones de código máquina ADL. Esto significa que los programas escritos para la versión ADL de BBC BASIC pueden no ejecutarse en la versión original de BBC BASIC para Z80.


### Comandos VDU, modos de pantalla y el VDP

La otra diferencia significativa entre el Agon Light y el BBC Micro es el sistema de vídeo. Dado que la salida de vídeo la gestiona un procesador independiente y no hay memoria compartida entre los dos procesadores del Agon Light, el diseño del sistema Agon no permite que el sistema de vídeo funcione de la misma manera que en un BBC Micro.  Sin embargo, desde el punto de vista del software, el Agon Light está diseñado para ser lo más similar posible al BBC Micro, y el sistema de vídeo está concebido para parecerse al máximo al del BBC Micro.  Esto significa que muchos programas escritos para el BBC Micro pueden tener portabilidad al Agon Light con cambios mínimos.

Al utilizar BASIC en un BBC Micro, la forma principal de dibujar elementos en la pantalla era mediante palabras clave sencillas como `PRINT`, `MOVE`, `DRAW`, `PLOT`, `COLOUR` (etc.) y, lo más importante, `VDU`.  Es la palabra clave `VDU` la que enviaba comandos al sistema de vídeo.  En realidad, _todas_ las demás palabras clave que dibujaban en la pantalla (o modificaban los ajustes de dibujo) no son más que una forma abreviada de los comandos `VDU`.

Lo mismo ocurre en el Agon Light. El procesador VDP del Agon ha sido programado para interpretar los mismos comandos `VDU` que el BBC Micro, por lo que las mismas palabras clave que dibujan elementos en la pantalla de un BBC Micro también lo harán en la del Agon Light.  Esto significa que muchos programas escritos en BBC BASIC para el BBC Micro pueden tener portabilidad al Agon Light con cambios mínimos.

El Agon Light también incluye una serie de comandos adicionales `VDU` que no están presentes en el BBC Micro, lo que permite gráficos y efectos de sonido más avanzados. Estos comandos se describen en la sección [VDP](VDP.md) de esta documentación.

#### Modos de pantalla

Otra diferencia importante que hay que tener en cuenta es que los [modos de pantalla](vdp/Screen-Modes.md) disponibles en el Agon Light son diferentes a los del BBC Micro.  La única excepción a esto es el modo 7, el modo de teletexto, que es compatible con ambas plataformas.  Un BBC Micro tenía grandes limitaciones en cuanto a su salida de vídeo, ya que solo admitía 8 modos de pantalla diferentes, utilizando únicamente 4 resoluciones de píxeles distintas y un máximo de 8 colores.  Las máquinas Agon ofrecen una variedad mucho mayor de modos de pantalla, con muchas más resoluciones entre las que elegir y hasta 64 colores en pantalla a la vez.

Aunque los modos de pantalla disponibles en el Agon difieren, el sistema gráfico del Agon utiliza por defecto el mismo espacio de coordenadas de 1280x1024 que el BBC Micro[^2], donde el origen se encuentra en la parte inferior izquierda de la pantalla.  Dado que se trata del mismo espacio de coordenadas que el del BBC Micro, los programas que utilicen este espacio de coordenadas en el BBC Micro funcionarán en el Agon Light sin necesidad de modificaciones.  Dado que las relaciones de pantalla son diferentes en el Agon, es posible que se observen algunas imprecisiones al comparar la salida directamente con la de un BBC Micro, pero las diferencias suelen ser mínimas.

El objetivo de disponer de un espacio de coordenadas uniforme es facilitarte la tarea de adaptar un programa escrito inicialmente para ejecutarse en un modo de pantalla (con una resolución concreta) para que se ejecute en un modo de pantalla diferente con otra resolución, sin tener que modificar las coordenadas utilizadas en el programa.

Es posible que este tipo de espacio de coordenadas te resulte extraño, y además presenta algunas limitaciones si deseas una precisión al píxel a la hora de colocar elementos en pantalla[^3].  Existe un comando que permite cambiar el sistema de coordenadas para utilizar la resolución nativa en píxeles del modo de pantalla, con el origen en la esquina superior izquierda de la pantalla.

Aunque el BBC Micro solo podía mostrar 8 colores en pantalla a la vez, sí disponía de un modo de pantalla de «16 colores» en el que la mitad de los colores realizaban un flash. El Agon no ofrece ningún modo de pantalla con soporte directo para colores que realizan un flash, pero es posible simular estos modos en versiones posteriores del firmware del VDP del Agon.

#### Limitaciones

La naturaleza de la separación entre MOS y VDP en la plataforma Agon conlleva algunas limitaciones que debes tener en cuenta.

El VDP es, esencialmente, un procesador de flujos.  Acepta un flujo de datos procedente del eZ80 y lo interpreta como una serie de comandos y datos.  En el uso habitual, no existe ningún comando que indique el inicio de un flujo de comandos, ni tampoco ninguno que indique su fin. Los comandos VDU que interpreta el VDP tienen una longitud variable, que va desde un solo byte hasta, potencialmente, más de 64 kb.  Una sola instrucción `VDU` en BASIC podría ser un comando completo desde la perspectiva del VDP, o bien la primera parte de un comando que continúa en la siguiente instrucción `VDU`.  En el caso de los comandos destinados a enviar una gran cantidad de datos, como un mapa de bits o una muestra de sonido, los datos suelen enviarse mediante una serie de instrucciones `VDU`, cada una de las cuales forma parte del mismo comando.

Por lo tanto, hay que tener cuidado de garantizar que se envíen comandos completos al VDP y que los comandos no se entremezclen.  Por ejemplo, al transferir una muestra de sonido, puede resultar tentador utilizar instrucciones `PRINT` o `DRAW` para mostrar el progreso.  Esto no funcionará, ya que el VDP interpretará las instrucciones `PRINT` o `DRAW` (que se habrán traducido a un flujo de bytes de comando VDU sin procesar) como parte de los datos de la muestra de sonido.

Para resolver este problema, el VDP proporciona una [API de comandos en buffer](vdp/Buffered-Commands-API.md).  Esto permite enviar datos al VDP en fragmentos discretos, que se envían a uno de los más de 65 000 buffers.  Una vez enviados todos los datos, se puede enviar un comando al VDP para que utilice los datos del buffer, ya sea para emplearlo como muestra de sonido, como mapa de bits o como secuencia de comandos de pantalla.  Así pues, para mostrar una barra de progreso mientras se envía una muestra de sonido, se enviarían los datos de la muestra de sonido a un buffer, bloque a bloque, utilizando el comando «add block» de la API de comandos en buffer, y tras cada bloque se utilizarían comandos de dibujo para actualizar la barra de progreso.  Una vez enviados todos los datos de la muestra de sonido, se enviaría un comando al VDP para identificar esos datos como una muestra de sonido y/o se utilizarían otros comandos para reproducir dicha muestra.



[^1]: En el momento de redactar este artículo, el único modelo de Agon que viene con un puerto PS/2 para ratón integrado es el Agon Console8. A todos los demás modelos de Agon se les puede añadir uno mediante un sencillo circuito conectado a algunos pines GPIO.

[^2]: Técnicamente, el sistema de coordenadas del BBC Micro no era realmente de 1280x1024; ese era simplemente el espacio de coordenadas de todos los modos gráficos de pantalla que admitían la mayoría de los modelos de BBC Micro. Las coordenadas reales del sistema operativo en un BBC Micro se basan en la resolución en píxeles de la pantalla, con un factor de conversión aplicado a las dimensiones X e Y.  Un BBC Micro fabricado para el mercado británico estaba diseñado para funcionar con televisores PAL, y todos sus modos de pantalla tenían una resolución vertical de 256 líneas, con un factor de conversión para la dimensión Y de 4.  Un BBC Micro fabricado para el mercado estadounidense (que eran muy escasos) tenía el mismo factor de conversión de 4, pero una resolución vertical de 200 líneas, ya que estaban diseñados para funcionar con televisores NTSC.  Los ordenadores Acorn posteriores, como el Archimedes, utilizaban el mismo sistema de factores de conversión, pero, dado que ofrecían una mayor variedad de resoluciones de píxeles, algunos modos de pantalla empleaban espacios de coordenadas diferentes.

[^3]: El uso de un espacio de coordenadas del sistema operativo estrictamente de 1280x1024 ha supuesto que, en todos los modos de pantalla del Agon, el factor de conversión vertical para la dimensión Y _nunca_ sea un número entero, sino que siempre incluya una fracción.
