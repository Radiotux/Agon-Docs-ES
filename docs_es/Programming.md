# Programación del ordenador Agon

Aunque hay un montón de programas estupendos que puedes descargar y ejecutar en tu Agon, también puedes escribir tus propios programas. ¡Y esta es probablemente la razón por la que compraste tu Agon!

Hay varios lenguajes de programación disponibles, para todos los gustos, desde principiantes hasta expertos… o para aquellos que simplemente quieren revivir sus recuerdos de los años 80.

Algunos de los lenguajes se ejecutan directamente en tu ordenador Agon. Otros se ejecutan en tu PC con Windows, Mac o Linux para luego transferirlos a tu Agon. Además, hay algunos que puedes ejecutar tanto en el Agon como en tu PC.

La mayoría de los lenguajes disponibles te permiten programar en el modo _ADL_ tradicional de 16 o 24 bits, en el que se dispone de toda la memoria, sin limitarse a 64 k.

Para ayudarte a acelerar el desarrollo, también hay un emulador que te permite programar y probar la _mayor parte_ del código rápidamente en tu PC, antes de transferirlo al Agon.

No importa qué modelo tengas de la gama de ordenadores de la plataforma Agon: por dentro son todos iguales y pueden ejecutar exactamente el mismo software. Lo único que podría reducir la compatibilidad de tu software es que utilices funciones de las últimas versiones del sistema operativo, en caso de que otro usuario no haya actualizado su sistema. Si tienes intención de compartir tus programas, asegúrate de especificar los requisitos mínimos de sistema para MOS/VDP.

Todos los lenguajes que se enumeran aquí incluyen ejemplos para ayudarte a dar los primeros pasos.



## Los lenguajes

### BBC BASIC

Este popular lenguaje lo instalan muchos usuarios de Agon y es una forma estupenda de empezar a programar rápidamente tu ordenador Agon. Muchos de los ejemplos de esta documentación sobre los comandos VDU del VDP están escritos en BBC BASIC.

La versión Z80 de BBC BASIC fue creada inicialmente por Richard Russell para el segundo procesador Z80 de Acorn destinado al BBC Micro en la década de los 80.  También estaba disponible en sistemas CP/M y, desde entonces, ha dado lugar a [muchas otras versiones](https://www.rtrussell.co.uk/).  El BBC BASIC para Z80 se diseñó para ser compatible con las versiones 2, 3 y 4 del BBC BASIC de Acorn, basadas en el 6502, para los modelos originales de ordenador BBC Micro B, B+ y la serie Master.  Es casi totalmente compatible con el BBC BASIC 4 del BBC Master, con solo algunas excepciones muy menores.

El código fuente original del BBC BASIC para el segundo procesador Z80 del BBC Micro de 1987 fue publicado como código abierto por Richard Russell hace varios años, y fue adaptado al Agon por Dean Belfield como parte del firmware original de Quark.

Las versiones de BBC BASIC para el Agon ofrecen un lenguaje familiar a la par que potente, utilizado tanto por principiantes como por expertos. Se ejecuta directamente en el ordenador Agon y, a menudo, muchos usuarios lo inician automáticamente mediante un comando en su [script de arranque del sistema](./MOS.md#boot-script).

Hay dos versiones de BBC BASIC disponibles para el Agon, basadas en la versión original para Z80.  En primer lugar, está la [versión pura para Z80](https://github.com/breakintoprogram/agon-bbc-basic), que se ejecuta en modo Z80 y está limitada a 64 k de memoria.  En segundo lugar, existe una [versión ADL](https://github.com/breakintoprogram/agon-bbc-basic-adl), que se ha adaptado para utilizar el modo ADL del eZ80 del Agon.  Esto le permite acceder a los 512 kb de memoria disponible en tu Agon, y el ensamblador integrado se ha ampliado para admitir las nuevas instrucciones del eZ80.

La última versión de BBC BASIC para Z80 se puede [descargar aquí](https://github.com/breakintoprogram/agon-bbc-basic/releases/latest), y la versión ADL se puede [descargar aquí](https://github.com/breakintoprogram/agon-bbc-basic-adl/releases/latest).

A finales de 2024, Richard Russell revisó su BBC BASIC para Z80 y lo actualizó para incluir muchas de las nuevas características que Acorn añadió a BBC BASIC V para el Acorn Archimedes y RISC OS, que muchas de sus otras versiones de BBC BASIC ya admitían.  Esto incluye compatibilidad con nuevas construcciones de programación estructurada, así como varias palabras clave nuevas para simplificar la programación.

[BASIC V](https://github.com/breakintoprogram/agon-bbc-basic-v) también ha sido adaptado para ejecutarse en el Agon por Dean Belfield.  Por el momento, solo funciona en modo Z80, por lo que está limitado a utilizar únicamente 64 kb de memoria. Se puede [descargar aquí](https://github.com/breakintoprogram/agon-bbc-basic-v/releases/latest).


### Ensamblador Z80

Si alguna vez has escrito software en ensamblador Z80 para el Sinclair ZX81, el ZX Spectrum, el MSX, el Amstrad CPC, el TRS-80, la Nintendo Game Boy o incluso las calculadoras de Texas Instruments, entonces esto te resultará familiar.

Además del ensamblador integrado en BBC BASIC, también hay disponible un ensamblador específico en forma de [`ez80asm`](https://github.com/AgonPlatform/agon-ez80asm).

Puedes escribir tu código en cualquier editor de texto que prefieras y, a continuación, ensamblar tu código fuente con `ez80asm`.  El ensamblador se puede ejecutar de forma nativa en el propio Agon, o en Mac, Windows, Linux e incluso en Raspberry Pi.

La última versión de este ensamblador se puede [descargarse aquí](https://github.com/AgonPlatform/agon-ez80asm/releases/latest).


### C o C++

A muchos programadores les gusta programar en C o C++. Este lenguaje también está disponible y existen varias opciones para programar en tu ordenador de sobremesa, para luego compilarlo y transferirlo a tu Agon para ejecutarlo.

[AgonDev](https://github.com/AgonPlatform/agondev) es un moderno conjunto de herramientas de desarrollo para el Agon basado en LLVM y el ensamblador GNU AS. Hay versiones disponibles para Macs basados en ARM y para sistemas Linux ARM y x86_64.  Los usuarios de Windows pueden ejecutar AgonDev bajo WSL (Subsistema de Windows para Linux).

AgonDev sigue en fase de desarrollo activo y cada día es más avanzado.

La última versión de AgonDev se puede [descargar aquí](https://github.com/AgonPlatform/agondev/releases/latest).


### B Simple

B era un lenguaje que, como era de esperar, existía antes que el C y se basaba en el anterior BCPL.

[B Simple](https://github.com/nihirash/bsimple-ez80-compiler) se inspira en el lenguaje B original. Es un lenguaje compilado sin tipos y de propósito general que debería resultar familiar a los programadores de C.

El enfoque de B Simple es el de un compilador cruzado: primero convierte el código fuente de B Simple a lenguaje ensamblador eZ80 y, a continuación, lo ensambla utilizando `ez80asm` para obtener un ejecutable binario que se puede ejecutar en tu ordenador Agon. 

Aunque B Simple tiene un conjunto limitado de tipos de variables, es rápido y fácil de usar. Además, se puede ampliar fácilmente escribiendo bibliotecas personalizadas en ensamblador Z80.

B Simple está disponible para ejecutarse directamente en tu ordenador Agon, así como en ordenadores Mac, Windows o Linux.  La última versión se puede [descargar aquí](https://github.com/nihirash/bsimple-ez80-compiler/releases/latest).

### Forth

El [lenguaje de programación Forth](https://en.wikipedia.org/wiki/Forth_(programming_language)) es un lenguaje basado en pila (stack) que difiere bastante de la mayoría de los demás lenguajes de programación.  En los inicios de la informática doméstica, gozó de bastante popularidad en algunos sistemas especializados y se utilizó como sistema operativo en el [Jupiter ACE](https://en.wikipedia.org/wiki/Jupiter_Ace).

Su enfoque diferente de la programación resulta atractivo para muchos programadores, y existe una comunidad dedicada de programadores de Forth en todo el mundo.  Los programas en Forth pueden ser muy eficientes, y la naturaleza compacta del lenguaje básico lo convierte en la opción ideal como primer lenguaje para nuevos sistemas informáticos.

[Agon Forth](https://github.com/lennart-benschop/agon-forth) se ejecuta en el propio Agon y ofrece una forma estupenda de aprender el lenguaje.  Dispone de versiones tanto para el modo Z80 como para el modo eZ80, e incluye varias bibliotecas y programas de ejemplo para ayudarte a dar los primeros pasos.

## El emulador

Si creas tus programas en tu PC (o Mac/Linux), el emulador te permite probarlos allí mismo, antes de descargarlos en tu Agon.
Existen algunas limitaciones, como el uso de hardware adicional (por ejemplo, dispositivos I2C o puertos de E/S), pero la mayoría de las demás funciones son totalmente operativas, y se actualiza periódicamente para mantenerse al día con la última versión del sistema operativo MOS/VDP de Agon.

Descarga la última versión de [El emulador de Agon](https://github.com/tomm/fab-agon-emulator)

## Cómo pasar tu código al Agon

Si has estado desarrollando tu programa para Agon en un PC (o Mac/Linux), existe una herramienta llamada `Hexload` que te ayudará a transferir el binario a tu Agon.

Más información y descarga de [Hexload](https://github.com/AgonPlatform/agon-hexload)


Buena suerte con tu programación. Hay mucha ayuda y apoyo de la comunidad disponibles en el [servidor de Discord de la comunidad de Agon y Console8](https://discord.com/invite/sN3vXru26s)

También hay varias guías de introducción en Internet, así como vídeos de YouTube, como los de [AgonBits](https://www.youtube.com/@AgonBits)


