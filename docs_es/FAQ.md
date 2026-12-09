---
hide:
  # Ocultar la tabla de contenidos de la parte derecha, ya que la estamos anulando solo en esta página
  - toc
---
# Preguntas frecuentes sobre Agon

A continuación se incluyen las siguientes preguntas (y respuestas) sobre el uso de la plataforma Agon:

[Índice]

## ¿Están disponibles estos documentos de la comunidad sin conexión o en otro formato?

No, y no hay planes inmediatos de hacerlo para reducir el tiempo dedicado a la documentación.

Sin embargo, toda esta documentación es [de código abierto](https://github.com/AgonPlatform/agon-docs) y está escrita en formato [Markdown](https://www.markdownguide.org).  Siempre se agradecen las solicitudes de incorporación de cambios (pull requests) que sugieran modificaciones en la documentación.

## ¿Es Agon de código abierto?

Sí. Todo el firmware de la plataforma Agon es de código abierto, tanto para [MOS](https://github.com/AgonPlatform/agon-mos) como para el [VDP](https://github.com/AgonPlatform/agon-mos), e incluye también las distintas versiones de BBC BASIC para Agon ([BASIC 4 para Z80](https://github.com/breakintoprogram/agon-bbc-basic), [BASIC 4 para eZ80](https://github.com/breakintoprogram/agon-bbc-basic-adl) y [BASIC V para Z80](https://github.com/breakintoprogram/agon-bbc-basic-v)).

[Bernado Kastrup](https://www.thebyteattic.com), el diseñador original del hardware de la Agon Light, publicó los esquemas completos de la [Agon Light](https://github.com/TheByteAttic/AgonLight) y de la [Agon Light ORIGINS Edition](https://github.com/TheByteAttic/AgonORIGINS) como código abierto.  También diseñó la [Agon Console8](https://heber.co.uk/agon-console8/) de Heber Ltd., disponible en la [tienda](https://shop.heber.co.uk/agon-console8/) de Heber y Retro Collective.

El [Olimex AgonLight2](https://www.olimex.com/Products/Retro-Computers/AgonLight2/open-source-hardware) se basa en el diseño original del Agon Light, que también es un diseño de código abierto.

## ¿Qué más tengo que comprar?

Bien, ya has pedido tu Agon Light y te estás preguntando qué más tendrás que comprar.

Como mínimo, también necesitarás el siguiente hardware adicional:

- Un teclado compatible con PS/2
- Una tarjeta micro USB

!!! nota

 - El Agon Light original requiere un teclado PS/2 o un teclado USB que admita el protocolo PS/2 con un adaptador de USB a PS/2.
    - El Agon Light 2 y el Agon Console8 requieren un teclado USB compatible con el protocolo PS/2, o un teclado PS/2 con un adaptador de PS/2 a USB.

## ¿Es compatible Agon con CP/M?

Oficialmente, no está diseñado para ejecutar CP/M de serie. Sin embargo, hay desarrolladores externos que han portado CP/M a la plataforma, y la versión oficial lo admite.

También hay disponible una [capa de compatibilidad con CP/M](https://github.com/nihirash/zinc), que permite ejecutar algunos programas de CP/M directamente desde la línea de comandos de MOS.

## ¿Hay alguna plantilla disponible para la tarjeta SD que me permita empezar rápidamente?

Echa un vistazo al [repositorio de Popup MOS](https://github.com/tomm/popup-mos); haz clic en el icono verde «Código» y selecciona «Descargar ZIP» en el menú desplegable. Descomprime el archivo y copia todo el contenido de la carpeta «popup-os-main» a una tarjeta SD vacía. La tarjeta debería tener carpetas como demos/docs/games/MOS/utils en la raíz de la misma.

Otra distribución estupenda es [Agon Mite](https://www.agonmite.com), cuyo objetivo es tener un ciclo de lanzamiento mensual.

Estos repositorios son fruto del esfuerzo de voluntarios que recopilan periódicamente las últimas versiones del software disponible. Si necesitas una versión más reciente de algún paquete —ya que, a veces, el desarrollo avanza bastante rápido—, descárgala individualmente en tu tarjeta SD.

## ¿Qué tipo de tarjeta SD debo utilizar?

Cualquier tarjeta micro SD de clase 10 de calidad decente servirá perfectamente

## ¿Qué capacidad de tarjeta SD debo comprar?

Deberías optar por una tarjeta con una capacidad máxima de 32 GB. Se admiten tarjetas de mayor capacidad (utilizando FAT32), pero puedes encontrarte con problemas a la hora de particionarlas y formatearlas.

## ¿Cómo debo formatear la tarjeta SD inicialmente?

Formatea la tarjeta utilizando el sistema de archivos FAT32

## ¿El arranque en BBC BASIC será directo o tendré que descargar el lenguaje en una tarjeta SD?

La mayoría de las distribuciones contienen tanto el binario de BBC BASIC (bbcbasic.bin) como un archivo autoexec.txt en el directorio raíz de la tarjeta SD. Este último contiene comandos para cargar automáticamente BBC BASIC. Si deseas desactivar la carga automática de BBC BASIC, elimínalo o modifica su contenido según tus necesidades.

## ¿Cómo debo alimentar el Agon?

Todas las plataformas Agon pueden alimentarse mediante un cable USB conectado a tu PC o un cargador USB de pared. El consumo es relativamente bajo, normalmente inferior a 200 mA con un teclado conectado. El tipo de cable USB que necesites dependerá de la variante de Agon que compres. Por ejemplo, el Olimex AgonLight2 se alimenta a través de una interfaz USB-C, mientras que el Agon Console8 puede alimentarse mediante una interfaz USB-B. Este último también se puede alimentar mediante un conector jack de 5 V CC.

## ¿Cómo puedo actualizar el Agon?

Depende en gran medida de las versiones actuales del firmware de tu Agon. El Agon contiene firmware tanto para el sistema operativo (MOS) como para la unidad gráfica (VDP).

Encontrarás instrucciones completas sobre cómo actualizar tu Agon en [esta guía detallada](./Updating-Firmware.md).

## ¿Dónde puedo encontrar las últimas versiones del Firmware del Agon para descargarlas?

Las últimas versiones del firmware de la plataforma Agon para MOS y VDP se pueden encontrar aquí:

- [Firmware MOS](https://github.com/AgonPlatform/agon-mos/releases/latest)
- [Firmware VDP](https://github.com/AgonPlatform/agon-vdp/releases/latest)

## ¿Firmware de Quark, Console8 o de la plataforma Agon?

El firmware «oficial» original para el Agon Light fue escrito principalmente por [Dean Belfield](http://www.breakintoprogram.co.uk), con la ayuda de varios colaboradores más, y recibió el nombre de «Quark».

En el momento de redactar este artículo, las últimas versiones del firmware Quark son Quark MOS 1.04 y Quark VDP 1.04, que se lanzaron en noviembre de 2023.  Dean es un hombre muy ocupado, con un trabajo a tiempo completo y una familia que atender, por lo que el tiempo del que dispone para trabajar en el Agon es limitado.  Desde el lanzamiento de esas versiones de firmware, ha centrado sus esfuerzos en el Agon en el desarrollo y mantenimiento de versiones de BBC BASIC para el Agon.

El firmware Agon Console8 comenzó como una bifurcación del firmware Quark, realizada por [Steve Sims](https://www.patreon.com/c/SteveSims)]. Se creó una organización llamada AgonConsole8 en GitHub y se realizaron bifurcaciones duras del firmware Quark.  Hay muchas razones por las que se realizó esta bifurcación que no se analizarán aquí.  Sin embargo, las dos razones más importantes fueron permitir un calendario de lanzamientos más rápido y contar con una organización más amplia encargada de gestionar el firmware, para evitar el riesgo de que un único responsable «sufriera un percance».  Inicialmente, todos los cambios realizados en el firmware de Console8 se planteaban como solicitudes de incorporación de cambios (pull requests) para fusionarlos de nuevo con el firmware de Quark y, en términos generales, las versiones Quark 1.04 y Console8 2.0.0 eran prácticamente idénticas.

Debido al ritmo de desarrollo, a principios de 2024 dejó de ser viable incorporar los cambios realizados en el firmware de Console8 (como se conocía entonces) al firmware de Quark.

A pesar de su nombre, el firmware de Console8 siempre se ha podido utilizar en todas las plataformas Agon, incluidas la Agon Light, la Agon Light 2 y la Agon Origins Edition. Aunque esto siempre ha sido así, el nombre «Console8» ha generado cierta confusión...

«Agon Platform» es el nuevo nombre del firmware de Console8, y también el nuevo nombre de la organización. Este cambio de nombre tuvo lugar en abril de 2025.

## ¿Qué firmware recomendáis actualmente para mi Agon?

Recomendamos utilizar el firmware «Agon Platform», ya que la mayor parte del desarrollo se lleva a cabo actualmente en él, al tiempo que sigue siendo compatible con el software lanzado anteriormente. Es importante mencionar que los juegos más recientes e interesantes hacen uso de funciones que solo están disponibles en el firmware «Agon Platform» (VDP), así que asegúrate de utilizarlo.

## ¿Puedo alternar entre el firmware Quark, el Console8 y el firmware de la plataforma Agon?

Sí, en cualquier sentido.

## ¿Cuál es la función de los jumpers de Agon y cuál es su posición recomendada?

### El jumper ESP

Todas las variantes de Agon tienen una ubicación para un jumper en la placa de circuito impreso marcada como «ESP-PROG» o «ESP-PROG1». Para programar el VDP a través de la interfaz USB, este debe estar **CERRADO**, es decir, ambos pines deben estar conectados mediante el jumper extraíble. Está presente en la placa de circuito impreso para ofrecer la opción de *impedir* que el ESP32 entre en modo de programación al reiniciarse, probablemente debido al comportamiento del controlador serie USB en tu ordenador. Si esto te ocurre de vez en cuando y parece que el Agon no realiza el arranque al reiniciarse, puede que simplemente esté esperando una sesión de programación externa que nunca llega, enviando mensajes a través del puerto serie USB; en ese caso, retira el jumper o déjalo abierto, pero recuerda volver a cerrarlo antes de programarlo externamente a través de USB. La posición de este jumper se ignora al programar el VDP utilizando la herramienta de flash desde el indicador de MOS.
Recomiendo dejar este jumper en la posición **CERRADA**, a menos que experimentes problemas al reiniciar tu Agon.

### El jumper UART

Todas las variantes del Agon cuentan con un jumper para habilitar o deshabilitar el UART entre el eZ80 y el ESP32. Durante el funcionamiento normal del Agon, ambos circuitos integrados deberían poder «comunicarse» entre sí; este jumper se incluyó por si la comunicación entre ellos causara de algún modo problemas durante la programación de cualquiera de los dos circuitos integrados. Que yo sepa, hasta la fecha no ha habido casos en los que esto haya resultado necesario, pero al menos la opción está ahí. Si tu Agon no funciona tras recibirlo de tu proveedor, puedes comprobar la posición de este jumper. Se han dado casos de placas que no funcionaban debido a una configuración incorrecta del jumper de fábrica.

- Las ediciones AgonLight, AgonLight2 y AgonLight Origins tienen este jumper etiquetado como «UART-DIS» o «UART-DIS1», que debe dejarse **ABIERTO** para no desactivar las comunicaciones y que el Agon funcione
- La Agon Console8 tiene este jumper etiquetado como «UART-EN1», que debe dejarse **CERRADO** para habilitar las comunicaciones y que la Agon funcione correctamente.

### El jumper del zumbador

Todas las variantes de Agon cuentan con un jumper para activar o desactivar el zumbador integrado, etiquetado como «BUZ-EN», «BUZ_EN1» o «BUZZER». Dejar el jumper abierto desactiva el zumbador, mientras que cerrarlo lo activa, según prefieras.

## ¿Necesito comprar el cable Zilog SMART para actualizar mi Agon?

No, a menos que vayas a desarrollar tu propio firmware MOS para Agon Y necesites tener la total seguridad de que podrás recuperarlo en CUALQUIER circunstancia. E incluso en ese caso, es muy probable que te basten las opciones que ofrece la comunidad. Los miembros de la comunidad que tienen cables SMART rara vez los utilizan hoy en día.

Como ejemplo de ello, la mayor parte del desarrollo del firmware MOS de la plataforma Agon se ha llevado a cabo sin utilizar el cable Zilog SMART.

Insisto, para las actualizaciones habituales, el cable SMART de Zilog es innecesario y un gasto innecesario. Si lo que te preocupa es que el dispositivo quede inutilizable, hay una [solución sencilla](https://github.com/envenomator/agon-recovery) que solo requiere unos cuantos cables Dupont y un plan claro paso a paso para recuperar tu Agon. En cualquier caso, al menos puedes comprar un Agon nuevo por el precio del cable Zilog SMART. No te preocupes.

## Aún así, me gustaría comprar un cable Zilog SMART. ¿Cuál debería comprar?

Los números de referencia de los productos Zilog compatibles con Agon son:

- ZUS**BSC**00100ZACG (descatalogado)
- ZUS**BAS**C0200ZACG (actual; requiere la versión 5.3.5 o posterior del ZDS-II IDE de Zilog)

!!! Peligro «Atención»

 ¡El cable con el número de producto ZUS**BES**C0200ZACG **NO** es compatible con Agon!

## ¿Puedo volver a una versión anterior del Firmware o hacer un downgrade?

Por supuesto (y esto se ha probado), pero como se puede realizar un flasheo de literalmente CUALQUIER versión, tened cuidado al volver a versiones anteriores. Puede que en el Pleistoceno no haya una toma de corriente para cargar vuestro dispositivo de viaje en el tiempo.

Hacedvos un gran favor y manteneos alejados de cualquier versión anterior a Quark 1.03; de lo contrario, ese cable Zilog ZDS que os dije que no compraseis podría volver a resultar interesante de repente.

## No tengo una Console8, ¿puedo usar igualmente el firmware de la Console8?

Sí, el firmware de Console8 se puede utilizar en cualquier ordenador de la plataforma Agon existente. Esto incluye el Agon Light original, el Olimex Agon Light 2, el Agon Origins Edition, así como el Agon Console8.

No hay ninguna característica en el firmware que sea exclusiva de la Agon Console8. Es posible añadir un puerto PS/2 para ratón y dos puertos para joysticks a los equipos Agon Light de una forma totalmente compatible con el firmware de la Console8.

Para ayudar a reducir esta confusión, en abril de 2025 se ha dejado de utilizar el nombre «Console8» para las versiones de firmware en favor de «Agon Platform».  El firmware de la Console8 se conoce ahora como el firmware de Agon Platform.

## ¿Cómo debo conectar el Agon a mi PC para programar el VDP?

Para actualizar un VDP antiguo (1.03 o anterior) a una versión más reciente, debes conectar el Agon mediante un cable USB (de datos). Algunos cables USB muy baratos pueden tener únicamente cables para alimentar o cargar un dispositivo USB, sin ninguna línea de datos. Afortunadamente, estos son cada vez menos comunes hoy en día, pero, si todo lo demás falla, es posible que estés utilizando el cable equivocado (o que la configuración del jumper sea incorrecta; véase más arriba).

El Agon mostrará un puerto serie virtual (COM) en tu PC, que se comunica directamente con el chip gráfico ESP32 (VDP).

## ¿Cómo puedo averiguar cuál es el puerto COM de mi PC para conectarme al Agon?

Depende del sistema operativo que tengas. En Linux, al conectar el cable USB y escribir «dmesg | grep tty», debería aparecer.

En Windows, debería aparecer en el Administrador de dispositivos o, en PowerShell, escribe «[System.IO.Ports.SerialPort]::getportnames()».

En macOS, puedes escribir «ls /dev/tty.*» en la Terminal para ver una lista de todos los puertos COM conectados actualmente.

## ¿Por qué el modelo XXX de Agon se entrega con un Firmware desactualizado?

Es una pregunta legítima que debes plantear al proveedor correspondiente de tu Agon.

## ¿Qué teclado necesito para mi Agon?

Necesitas un teclado que admita el protocolo PS/2, independientemente del tipo de conexión física que tenga. Algunas variantes del Agon cuentan con una interfaz PS/2, por lo que cualquier teclado con un conector PS/2 debería funcionar.
Sin embargo, algunas variantes del Agon utilizan un conector USB para la interfaz del teclado; en estos casos, necesitarás o bien un teclado USB que siga siendo compatible con el protocolo PS/2 en modo de retrocompatibilidad (y suele ser difícil averiguar si lo es), o bien un teclado PS/2 normal con un adaptador pasivo de PS/2 a USB. Un ejemplo de este último, que se sabe que funciona bien, [es este](https://www.amazon.com/Female-Adapter-Converter-Connector-Mouse/dp/B0BHRPVJZD/ref=sr_1_30?crid=3SG167E0EZITQ&keywords=Passive%20ps2%20adapter&qid=1687116944&sprefix=passive%20ps2%20adapter%2Caps%2C169&sr=8-30&fbclid=IwAR14ReD4S5cFHeTfE6eF03ec5_bbYQ7_NgplqCEzzluxCJY_9oq0uiOHcIQ). Se trata de un conector de paso, que simplemente redirige las señales PS/2 al conector USB. Perfecto para el Agon.

Un conector de PS/2 a USB no puede utilizar lógica activa ni microcontroladores en su interior. Si el conector es muy barato, suele ser pasivo, pero incluso los convertidores activos pueden encontrarse a precios relativamente bajos.

Si un convertidor de PS/2 a USB tiene tanto un cable de teclado PS/2 como uno de ratón PS/2, un conector USB grueso y/o un «bulto» en el centro del cable Y no menciona específicamente el término **PASIVO**, es una señal inequívoca de que se trata de un convertidor activo (no compatible). No compres estos: analizan/convierten las señales PS/2 a un protocolo USB HID que el Agon no admite. Ejemplos que debes evitar: [1](https://www.amazon.com/UCEC-Mouse-Keyboard-Converter-Cable/dp/B00X9QX9MS/ref=sr_1_9?crid=114AET38YBVMF&dib=eyJ2IjoiMSJ9.sD5kOGVjIYYaePDdcac3Zkqa5L5aKdNpzLx-i6lyOI0v9eQEk79fF3DXXJqAwJ0T4H1QiNsePhvnsBHdOqgM4fWvGCJTsZ5bv953oMiQ95lCEOP6zjSqoVS4mshWQjgRNzlGqrHnCJBeCzSqMAiWf3sBl5z_9TXHB1PmOUv4TPAySoDDtXWxcdSOlIsIve9OhejtVS5y2WX4uJJXoE1ZxDW7udIoZ8f1kTpeDt0I5qg.t5T8a8o73hLFRS0P3D_EW0e5KcDVaS7hnT1WdQ6irb4&dib_tag=se&keywords=ps2+to+usb&qid=1710795179&sprefix=ps2+to+us%2Caps%2C178&sr=8-9) y [2](https://www.amazon.com/LEIHONG-Active-Adapter-Keyboard-Converter/dp/B088LPKRLD/ref=sr_1_15?crid=114AET38YBVMF&dib=eyJ2IjoiMSJ9.sD5kOGVjIYYaePDdcac3Zkqa5L5aKdNpzLx-i6lyOI0v9eQEk79fF3DXXJqAwJ0T4H1QiNsePhvnsBHdOqgM4fWvGCJTsZ5bv953oMiQ95lCEOP6zjSqoVS4mshWQjgRNzlGqrHnCJBeCzSqMAiWf3sBl5z_9TXHB1PmOUv4TPAySoDDtXWxcdSOlIsIve9OhejtVS5y2WX4uJJXoE1ZxDW7udIoZ8f1kTpeDt0I5qg.t5T8a8o73hLFRS0P3D_EW0e5KcDVaS7hnT1WdQ6irb4&dib_tag=se&keywords=ps2%2Bto%2Busb&qid=1710795253&sprefix=ps2%2Bto%2Bus%2Caps%2C178&sr=8-15&th=1)

## ¿Me puedes recomendar un teclado PS/2?

Claro, hay una hoja de cálculo colaborativa [aquí](https://docs.google.com/spreadsheets/d/1-6_sz6l-vJW5rFg3M0Y6bwC0hmFS7U6PPNjIZ9plrM8/edit?fbclid=IwAR0SBuM-oCywGE7Km6PupIWpiKnQNXIHQ2hD7iSDo5T7b_LTHXX0JNEe3Fw#gid=0) con una lista de teclados que se sabe que funcionan.

Si tienes uno y no aparece en la lista, no dudes en añadir una entrada.

## ¿Cómo configuro una distribución de teclado diferente?

Puedes utilizar el siguiente comando desde la línea de comandos de MOS, desde BBC BASIC (utilizando el símbolo *), o cargarlo al arranque o reinicio mediante una línea en el archivo autoexec.txt de tu tarjeta SD:

 *SET KEYBOARD n

La distribución de teclado para el Reino Unido es 0 y para EE. UU., 1.

Las distribuciones de teclado que admite tu Agon dependen de las versiones de Firmware que utilices; en el momento de redactar este documento, se admiten 17 distribuciones diferentes.  Encontrarás más información sobre las distribuciones disponibles [aquí](mos/Star-Commands.md#keyboard-layout)

## ¿Cómo salgo a la línea de comandos MOS desde BBC Basic?

Utiliza el siguiente comando:

 *BYE

## ¿Dónde puedo encontrar el manual de usuario/hardware de mi edición de Agon?

Consulta estos enlaces para tu edición concreta de Agon:

- [Byte Attic AgonLight R1.0](https://github.com/TheByteAttic/AgonLight/blob/main/Agon%20light%20R1.0%20Manual.pdf)
- [Byte Attic Agon Origins edition](https://github.com/TheByteAttic/AgonORIGINS/blob/main/Agon%20light%20ORIGINS%20Manual.pdf)
- [Olimex AgonLight2](https://github.com/OLIMEX/AgonLight2/blob/main/DOCUMENTATION/AgonLight2-user-manual.pdf)
- [Agon Console8](https://heber.co.uk/agon-cosole8/)

## ¿Existe una lista comunitaria de software para Agon?

Aquí enumeramos algunos, aunque sin duda habrá otros:

- [Sabotrax/agon-software](https://github.com/sabotrax/agon-software)
- [The Byte Attic - Descripción general de Agon](https://www.thebyteattic.com/p/agon.html)

## ¿Hay algún emulador disponible?

Efectivamente, sí lo hay: el [Fab Agon Emulator](https://github.com/tomm/fab-agon-emulator). Está disponible para Windows, Linux y Mac (o puedes [compilar](https://github.com/tomm/fab-agon-emulator/blob/main/docs/compiling.md) el tuyo propio).

## ¿Cuál es la diferencia entre el Agon Light y el Olimex Agon Light 2?

Las principales diferencias son:

- El conector del teclado es USB, aunque sigue requiriendo un teclado compatible con el protocolo PS/2
- Circuito de carga de la batería LIPO
- Conector UEXT
- Conector de alimentación USB-C
- Conector GPIO de 34 pines con carcasa de plástico

Además, hay algunas revisiones menores en los componentes discretos de la placa. Aparte de eso, es funcionalmente idéntico al diseño original del Agon Light.

## Tengo problemas con algunos modos de vídeo

Históricamente, esto ha sido un problema cuando el firmware del VDP se compilaba utilizando el IDE de Arduino.  Se recomienda encarecidamente utilizar PlatformIO para compilar el firmware del VDP y actualizarlo a las últimas versiones; al hacerlo, ya no deberías tener ningún problema con los modos de pantalla.  PlatformIO se encarga de todas las dependencias y configuraciones, por lo que es mucho más fácil de usar que el IDE de Arduino.  El firmware del VDP de la Agon Console8 (ahora conocido como firmware del VDP de la plataforma Agon) ya no admite la compilación mediante el IDE de Arduino, sino que se compila con PlatformIO para evitar este tipo de problemas.

Si aún así deseas utilizar el IDE de Arduino y estás compilando la variante Quark del firmware del VDP, deberás asegurarte de tener la PSRAM habilitada en la configuración del IDE de Arduino [](https://github.com/breakintoprogram/agon-vdp#arduino-ide-settings)] al compilar y transferir el código del VDP.

Por último, hay algunos modos de pantalla compatibles con Agon que quizá no sean compatibles con un número limitado de pantallas. Si tienes problemas con un modo de pantalla concreto, prueba a utilizar otro modo de pantalla para ver si eso resuelve el problema. Recuerda que siempre puedes pulsar el botón de reinicio.

## Me gustaría empezar a programar en BBC Basic: ¿por dónde puedo empezar?

Echa un vistazo a [esta](https://oldpatientsea.github.io/agon-bbc-basic-manual/0.1/bbc1.html) excelente guía.
También ofrecemos algo de [documentación](./BBC-BASIC-for-Agon.md) en nuestra página de la comunidad.

## ¿Hay algún ejemplo sencillo de BBC BASIC?

Es posible que tu Agon tenga una carpeta llamada «tests» con algunos ejemplos de BBC BASIC; si no es así, los puedes [encontrar aquí](https://github.com/breakintoprogram/agon-bbc-basic/tree/main/tests).

## ¿Es BASIC el único lenguaje de programación disponible?

El Agon viene con BASIC preinstalado, ya que es un buen lenguaje para iniciarse en la programación, pero no estás limitado a él. Se admiten los siguientes lenguajes:

- Forth
- Lenguaje ensamblador (ya sea a través del ensamblador integrado de BBC Basic o de un ensamblador externo)
- C (compilado de forma cruzada desde un PC, mediante las herramientas ZDS, Agondev o AgDev)
- C++ (compilado de forma cruzada desde un PC o un Mac, mediante Agondev o AgDev)

## Me gustaría empezar a programar en ensamblador para la plataforma Agon. ¿Por dónde puedo empezar?

Te recomendamos que veas y aprendas con estos [excelentes tutoriales](https://www.youtube.com/playlist?list=PL-WZxPxo1iaDnvHoGHXeCdKddYqwPaSUk)

Descarga la última versión del [ensamblador integrado](https://github.com/envenomator/agon-ez80asm/releases). No te quedes con el que venía con el paquete de tu tarjeta uSD, las cosas avanzan rápido en este ámbito: utiliza la última versión.

## Me gustaría empezar a programar en C/C++ para la plataforma Agon, ¿por dónde puedo empezar?

Suponiendo que ya tengas algunos conocimientos de C/C++, te recomendamos que descargues y utilices [agondev](https://github.com/AgonPlatform/agondev), ya que es la mejor cadena de herramientas de desarrollo cruzado disponible para la plataforma Agon. Se trata de una cadena de herramientas relativamente nueva y que aún se encuentra en fase de desarrollo activo.

Otra opción es [AgDev](https://github.com/pcawte/AgDev), que es una extensión de la cadena de herramientas CEDev, creada originalmente para permitir la programación de aplicaciones para las calculadoras TI-85 Plus CE y TI-83 Premium CE, que utilizan el mismo procesador eZ80 que el Agon.  Hay varios programas de ejemplo disponibles en el repositorio de AgDev.

Agondev tiene un buen grado de compatibilidad con AgDev, pero tiende a cumplir un poco mejor con los estándares modernos de C y C++.

## Me gustaría empezar a programar en Forth para la plataforma Agon, ¿por dónde puedo empezar?

Hay una excelente implementación de Forth disponible [aquí](https://github.com/lennart-benschop/agon-forth)

## ¿Hay alguna documentación detallada de la API que pueda consultar?

La comunidad está elaborando [un conjunto de documentos en Markdown](https://github.com/AgonPlatform/agon-docs) para detallar varios aspectos. Son extremadamente útiles para un programador.

## ¿Hay algún mapa de memoria documentado disponible para mí como programador?

Puedes encontrar un mapa de memoria [aquí](https://github.com/envenomator/Agon/blob/master/Memory%20map.png)

## Me gustaría leer toda la información sobre el microcontrolador eZ80 de Agon

¡Abróchate el cinturón!

- [Ficha técnica del eZ80F92](https://www.zilog.com/docs/ez80acclaim/ps0153.pdf) :fontawesome-solid-file-pdf: - detalles sobre los periféricos del microcontrolador eZ80F92, como I2C, SPI, memoria Flash, interfaz de depuración y temporizadores
- [Ficha técnica de la CPU eZ80](https://www.zilog.com/docs/um0077.pdf) :fontawesome-solid-file-pdf: - detalles sobre la propia CPU eZ80, su arquitectura, registros, modo de memoria, interrupciones y conjunto de instrucciones
- [Nota de aplicación AN033301-0711](https://www.zilog.com/docs/appnotes/an0333.pdf) :fontawesome-solid-file-pdf: - detalles de la Interfaz Binaria de Aplicaciones (ABI) de ZDS, cómo llamar a funciones en C desde ensamblador y viceversa. También aplicable al entorno AgDev, que es compatible con la ABI.

## ¿Se puede implementar la función {x}?

Todas las sugerencias son bienvenidas, aunque los desarrolladores se centrarán en las funciones clave. Si creemos que tu idea tiene potencial, la añadiremos a la lista.

## ¿Por qué la función {x} no está documentada en ningún sitio?

Quizá hayas encontrado una oportunidad para hacer una valiosa contribución a la comunidad de Agon. Echa un vistazo a la [documentación](https://github.com/AgonPlatform/agon-docs) de la comunidad y crea una solicitud de incorporación de cambios.

## Me gustaría hablar de mi proyecto o mis ideas con gente afín

¿Quizás tienes algunas ideas interesantes y quieres comentarlas con otras personas, o quieres ver a algunos de los desarrolladores hablar, o has seguido todas las instrucciones que hay aquí y has estropeado algo y ahora te gustaría preguntar por ahí para ver si alguien más ha tenido la misma experiencia? Hay un [servidor de Discord](https://discord.gg/sN3vXru26s) disponible para los debates de la comunidad de Agon y Console 8.
