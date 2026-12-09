# Actualización del Firmware de Agon

Cuando se publiquen nuevas versiones del Firmware de Agon, tendrás que actualizar tu máquina Agon para poder disfrutar de las nuevas funciones y correcciones de errores. Todos los modelos de máquinas Agon lanzados hasta la fecha pueden ejecutar las últimas versiones del Firmware de la plataforma Agon.  Esto incluye el Agon Light original, el Olimex Agon Light 2, el Agon Console8 y el Agon Light Origins Edition.

El firmware de Agon se compone de dos elementos:

- El Agon MOS (el sistema operativo, que se ejecuta en la CPU eZ80)
- El VDP (el chip gráfico, que se ejecuta en el ESP32)

Estos dos componentes se actualizan por separado.  Los pasos exactos para actualizar tu Agon dependerán de las versiones del firmware que tu Agon esté ejecutando actualmente.

!!! Peligro «Atención»

Antes de continuar, ten en cuenta que si tu Agon ejecuta una versión de MOS anterior a la 1.03, o una versión del VDP anterior a la 1.04RC3, el proceso de actualización es ligeramente diferente. Es importante que sigas las instrucciones que se encuentran [más abajo](#update-old).  De no hacerlo, tu Agon podría quedar inutilizable.  [Existen herramientas de recuperación](#recovery) para restaurar tu Agon a un estado operativo, pero es mejor evitar tener que recurrir a ellas en primer lugar.

La herramienta principal para actualizar el firmware de tu Agon es la [utilidad de actualización de firmware de Agon](https://github.com/AgonPlatform/agon-flash), también conocida como «agon-flash».  Esta herramienta se ejecuta en tu Agon y puede utilizarse para actualizar tanto el MOS como el VDP, siempre que ya estén ejecutando versiones compatibles.  La última versión de esta herramienta se puede [descargar aquí](https://github.com/AgonPlatform/agon-flash/releases/latest).

La actualización del firmware del VDP también se puede realizar mediante el [instalador del VDP de Agon](#vdp-installer) en línea.  Muchos usuarios consideran que esta es la forma más sencilla de actualizar el firmware del VDP.

## Cómo utilizar la utilidad de actualización del firmware de Agon

La utilidad de actualización del firmware de Agon se ejecuta en tu Agon y debe instalarse en la tarjeta SD que utilices con tu Agon.  Dicha tarjeta SD debe estar formateada en FAT32.

1. Asegúrate de crear un directorio **mos** en la tarjeta microSD, si aún no existe.
2. Coloca el archivo [flash.bin](https://github.com/AgonPlatform/agon-flash/releases/latest/download/flash.bin) en el directorio **MOS**
3. Coloca los archivos de firmware en el directorio **raíz** de la tarjeta microSD:
    - Firmware MOS: nombre de archivo predeterminado «MOS.bin» (descargar la [última](https://github.com/AgonPlatform/agon-mos/releases/latest/download/MOS.bin) versión)
    - Firmware VDP: nombre de archivo predeterminado «firmware.bin» (descargar [la última versión]

Una vez que hayas instalado la utilidad de actualización del firmware de Agon y te hayas asegurado de que tienes los archivos de firmware más recientes en tu tarjeta SD, podrás utilizarla para actualizar el firmware de tu Agon.

Como se ha indicado anteriormente, para actualizar MOS con esta herramienta, tu Agon debe tener instalada, como mínimo, la versión 1.03 de MOS. Si tienes una versión anterior de MOS, tendrás que utilizar el método anterior para actualizarlo. Consulta [más abajo](#update-old) para obtener más detalles.

Para actualizar MOS, puede utilizar el siguiente comando desde la línea de comandos de MOS:

```
*flash mos MOS.bin
```

La actualización del VDP mediante esta herramienta requiere una versión del firmware del VDP que admita el proceso de actualización. Se trata de la versión VDP 1.04RC3 o posterior.  Si está utilizando una versión anterior del VDP, deberá utilizar el método anterior para actualizar el VDP.  Consulte [más abajo](#update-old) para obtener más detalles.

Para actualizar el VDP, puede utilizar el siguiente comando desde la línea de comandos de MOS:

```
*flash vdp firmware.bin
```

El proceso de actualización tardará unos segundos y se te pedirá que confirmes que deseas flashear una nueva versión del firmware. Una vez que pulses «Y» para confirmar, comenzará el proceso de actualización y el Agon se reiniciará automáticamente una vez finalizado.

En contadas ocasiones, puede que el Agon no se reinicie automáticamente; es posible que veas la cuenta atrás, pero que luego se quede en la pantalla de actualización. Si esto ocurre, solo tienes que pulsar el botón «reset» del Agon para reiniciarlo, o apagar y volver a encender el Agon.

Al solicitar la confirmación, la herramienta mostrará una suma de comprobación CRC del archivo que estás a punto de instalar; ya no publicamos las sumas de comprobación de los archivos de firmware, ya que, en general, hemos constatado que la mayoría de los usuarios no las encontraban útiles.  (Las versiones anteriores de la herramienta de flasheo exigían introducir manualmente el número CRC como parte del comando de flasheo, lo que resultaba frustrante para los usuarios, ya que era fácil cometer errores al teclear la suma de comprobación.)  Si deseas verificar la suma de comprobación del firmware que estás a punto de instalar, puedes generar una suma de comprobación CRC32 para el archivo de firmware en tu ordenador de sobremesa utilizando una herramienta como `crc32`.

### Problemas al actualizar desde algunas versiones del firmware del Agon VDP utilizando la utilidad de actualización de firmware del Agon

Ha habido tres versiones del firmware de Agon VDP que, lamentablemente, contenían un error que impedía que la utilidad de actualización de firmware de Agon funcionara correctamente. Estas versiones son:

* VDP 2.8.0
* VDP 2.12.0
* VDP 2.13.0



## Cómo utilizar el instalador en línea de Agon VDP {#vdp-installer}

El [instalador en línea de Agon VDP](https://envenomator.github.io/) es una herramienta basada en web que te permite actualizar el firmware del VDP de tu Agon sin necesidad de descargar e instalar la utilidad de actualización de firmware de Agon.

El instalador en línea de Agon VDP funciona con cualquier máquina Agon, independientemente de la versión de Firmware que tenga instalada.  Sin embargo, ten en cuenta que no debes utilizar esta herramienta a menos que tengas instalado al menos MOS 1.03; si tienes una versión anterior de MOS, es muy importante que [actualizarla primero](#update-old).

Hay dos requisitos previos para utilizar esta herramienta.

1. Debes utilizar un navegador web que admita «Web Serial», como Google Chrome/Chromium, Microsoft Edge y Opera.
2. Tu Agon debe estar conectado a tu PC (o Mac) mediante un cable de datos USB. El tipo de cable USB puede variar en función de la plataforma Agon que utilices:
	- el Agon Light original tiene un conector de tipo USB-A *
  - el Olimex Agon Light 2 tiene un conector de tipo USB-C
  - el Agon Console8 tiene un conector de tipo USB-B
  - la edición Agon Origins tiene un conector de tipo USB-B

\* El uso de un conector USB-A en el Agon Light original puede causar algunos problemas, ya que un cable de USB-A a USB-A no es un cable estándar. Si tu PC tiene un conector USB-C, es posible que puedas utilizar un cable de USB-A a USB-C.

Muchas personas alimentan su Agon a través del conector USB del propio dispositivo.  Si lo haces conectando tu Agon a uno de los puertos USB de tu ordenador, siempre que el cable sea un cable de datos y no un cable solo de alimentación, ya deberías poder utilizar el instalador del VDP de Agon.  Si estás utilizando un cable solo de alimentación, tendrás que utilizar otro cable.

Utilizar el instalador en línea es muy sencillo. Solo tienes que acceder al instalador, seleccionar la última versión del firmware VDP y hacer clic en el botón de actualización. Una vez completada la actualización, el Agon se reiniciará automáticamente.

## Actualización desde versiones anteriores del firmware {#update-old}

Si tu Agon ejecuta versiones anteriores del firmware, tendrás que seguir un proceso diferente para actualizarlo.  Esto se debe a que las versiones de MOS anteriores a la 1.03 y las del VDP anteriores a la 1.04RC3 no son compatibles con la utilidad actual de actualización del firmware del Agon.

En general, la forma más sencilla de actualizar tu Agon es seguir estos dos pasos:

1. Actualiza el MOS a la última versión utilizando la [utilidad de actualización de firmware heredado de Agon](https://github.com/AgonPlatform/agon-flashlegacy)
2. Actualiza el firmware del VDP a la última versión utilizando el [instalador en línea del VDP de Agon](https://envenomator.github.io/)

Es muy importante que actualices primero el MOS, ya que en las primeras versiones del firmware se produjo un cambio en la forma en que el MOS y el VDP se comunicaban. Si intentas actualizar primero el VDP, no podrás ejecutar la utilidad de actualización de firmware heredada de Agon y, por lo tanto, no podrás actualizar el MOS.

Tras actualizar el MOS, es posible que tu Agon parezca no funcionar correctamente.  Puede que no se inicie por completo, que solo muestre la línea de la versión del VDP o que parezca realizar el arranque pero no responda a las entradas del teclado.  Esto es normal y es el comportamiento esperado.  Una vez que hayas actualizado el firmware del VDP, tu Agon volverá a funcionar correctamente.

## Otras opciones para actualizar el firmware del VDP

Si por alguna razón no puedes utilizar el instalador en línea del VDP de Agon ni la utilidad de actualización del firmware de Agon, te quedan dos opciones para actualizar el firmware del VDP.  Ten en cuenta que ninguna de estas opciones es recomendable y solo debes recurrir a ellas como último recurso.

Ambas opciones requieren que tu Agon esté conectado al ordenador mediante un cable de datos USB.

### Uso de PlatformIO

El firmware del VDP de Agon se puede compilar a partir de su [código fuente](https://github.com/AgonPlatform/agon-vdp) utilizando la extensión [PlatformIO IDE](https://platformio.org) para [Microsoft Visual Studio Code](https://code.visualstudio.com).  Este es el método que se utiliza para desarrollar y compilar el firmware con vistas a su lanzamiento.

Tendrás que descargar el código fuente, ya sea clonando el repositorio mediante `git`, o descargando el código fuente como archivo ZIP y extrayéndolo.  Cuando abras el código fuente en Visual Studio Code, desde la extensión PlatformIO, en «Tareas del proyecto > esp32dev > General», podrás seleccionar «Subir» para compilar y subir el firmware a tu Agon.

Si no te sientes cómodo utilizando herramientas de desarrollo, probablemente esta no sea la mejor opción para ti.

### Uso de otras herramientas

Puedes [encontrar aquí](https://github.com/envenomator/envenomator.github.io) instrucciones sobre el uso de otras herramientas.

En general, no se recomienda el uso de estas herramientas por parte de los usuarios finales, ya que no son muy intuitivas.

## Recuperación

Normalmente, la actualización del firmware de tu Agon se realizará sin problemas y no tendrás ninguna dificultad.

El proceso de actualización del firmware del VDP está diseñado para ser lo más sencillo y robusto posible, y está pensado para poder recuperarse de cualquier problema.  De hecho, el VDP mantiene instaladas dos copias de su firmware, por lo que, en el improbable caso de que algo salga mal al actualizar el firmware del VDP, este simplemente no cambiará al nuevo firmware.  Esto significa que puedes actualizar tu Agon con total seguridad y sin preocupaciones.  En el caso extremadamente raro de que esto no funcione, se puede utilizar el [instalador en línea del VDP de Agon](https://envenomator.github.io/) puede utilizarse para instalar el firmware más reciente del VDP.

No es posible que el proceso de actualización de MOS sea igual de robusto, ya que no puede mantener dos copias del firmware instaladas. Sin embargo, existe una [utilidad de recuperación de Agon](https://github.com/AgonPlatform/agon-recovery) disponible.

Las instrucciones completas sobre cómo utilizar la utilidad de recuperación se [encuentran aquí](https://github.com/AgonPlatform/agon-recovery#readme).

Las instrucciones te indicarán que, si tienes un Agon Light, un Agon Light 2 o un Agon Light Origins Edition, además de conectar tu Agon al ordenador mediante un cable de datos USB, también necesitarás dos cables Dupont hembra-hembra para realizar algunas conexiones entre los puertos de tu Agon.  Todo el proceso, incluidas las conexiones que hay que realizar, se describe con claridad.

Si tienes una Agon Console8, la recuperación es un poco más compleja.  Necesitarás un ESP32 externo para llevar a cabo la recuperación.  La mayoría de los kits de desarrollo ESP32 sirven perfectamente para este propósito (hay muchas opciones, están ampliamente disponibles y se pueden comprar por menos de 5 dólares en AliExpress), o si dispones de otro sistema Agon Light que también pueda utilizarse como programador para la Agon Console8.  El proceso de recuperación es un poco más complejo, pero sigue estando bien documentado.

## Cómo obtener ayuda

Si tienes algún problema al actualizar el firmware de tu Agon, o si tienes alguna pregunta, no dudes en pedir ayuda en el [servidor de Discord de la comunidad de Agon y Console8](https://discord.gg/sN3vXru26s).
