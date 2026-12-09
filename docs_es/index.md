# Bienvenido a la documentación de la comunidad de la plataforma Agon

Esta es la documentación elaborada por la comunidad sobre la plataforma Agon, que abarca los ordenadores para aficionados Agon Light, Olimex Agon Light 2 y Agon Console8.  Su objetivo es servir de guía completa sobre la Plataforma Agon, incluyendo el Firmware Agon MOS y VDP, así como el hardware y el software con los que es compatible.  Pretende ofrecer una guía sobre todas las características de la Plataforma Agon, con instrucciones sobre cómo programar para ella e información sobre las diversas funciones que ofrecen las diferentes versiones del Firmware.

Este sitio pretende sustituir a la documentación oficial y ofrecer una guía más completa y actualizada sobre la plataforma Agon.  Se concibe como un documento en constante evolución, que se actualizará a medida que se añadan nuevas funciones a la plataforma.

La documentación original del firmware de Quark se puede encontrar [aquí](https://github.com/breakintoprogram/agon-docs/wiki). Esta documentación comunitaria se puso en marcha porque el sistema wiki de GitHub no permite que los usuarios contribuyan fácilmente, y la documentación original contiene algunos errores y omisiones.  Aquí no utilizamos la wiki, sino solo archivos Markdown que también se generan automáticamente en un [sitio web](https://agonplatform.github.io/agon-docs/).

## ¿Quieres colaborar?

Estupendo, ve al [repositorio de GitHub](https://github.com/AgonPlatform/agon-docs) y crea una solicitud de incorporación de cambios (Pull Request) con tus modificaciones.

## ¿Qué es el Agon Light y qué es la Agon Console8?

El Agon Light es un microordenador y microcontrolador moderno, totalmente de código abierto y de 8 bits, todo en una pequeña placa de bajo coste, diseñado por Bernado Kastrup, también conocido como The Byte Attic. Como ordenador, es un dispositivo autónomo que no requiere un PC anfitrión: emite su propia señal de vídeo (VGA) y de audio (2 canales mono idénticos), admite un teclado PS/2 y cuenta con su propio almacenamiento masivo en forma de tarjeta µSD.  El Olimex Agon Light 2 y la edición Agon Light Origins son variantes del diseño original del Agon Light.

La Agon Console8 es una versión de la Agon Light que además incluye dos puertos para mandos compatibles con Atari, un puerto para ratón PS/2 y una elegante carcasa. También fue diseñada por Bernado Kastrup, alias The Byte Attic, y la fabrica Heber Ltd.

La Agon Light, la Olimex Agon Light 2 y la Agon Console8 son totalmente compatibles entre sí. El software escrito para una de ellas funcionará en las demás, y se puede utilizar el mismo firmware en todas. En esta documentación, por lo general, se utiliza el término «Agon Light» para referirse a todas las variantes.

La CPU principal es un eZ80F92, un moderno microcontrolador Zilog Z80 totalmente compatible con versiones anteriores del Z80. Además de funcionar en el modo tradicional de 8 bits con un espacio de direcciones de 64 K, puede funcionar en modo de 24 bits con un espacio de direcciones de 16 MB, y también es capaz de funcionar en un modo híbrido con una combinación de código de 24 y 8 bits.

El eZ80F92 integra varios periféricos estándar, entre los que se incluyen un UART y temporizadores de hardware.

Hay una segunda CPU dedicada a gestionar el vídeo, el sonido y el teclado: un ESP32-Pico-D4. Este coprocesador está conectado al eZ80F92 a través de un UART (un enlace de comunicaciones serie de alta velocidad) y actúa como terminal gráfico.

## ¿Qué es el firmware de la plataforma Agon?

El firmware de la plataforma Agon es el software que se ejecuta en el Agon Light, el Olimex Agon Light 2 y el Agon Console8. Se encarga de gestionar el hardware, proporcionar un entorno de programación y ejecutar aplicaciones.  Consta de tres componentes principales:

* [MOS](MOS.md): Sistema operativo de la máquina
* [VDP](VDP.md): Procesador de visualización
* [BBC BASIC para Agon](BBC-BASIC-for-Agon.md): Una adaptación especial del excelente intérprete BASIC de R. T. Russell

### ¿Qué es Agon Quark?

Agon Quark es el nombre del firmware original del Agon Light, que actualmente está en desuso. Las versiones de firmware de la plataforma Agon son las más recientes disponibles para tu ordenador de la plataforma Agon.

## ¿Cómo puedo obtener más información?

Los siguientes documentos proporcionan más información

* [Teoría de funcionamiento de la plataforma Agon](Theory-of-operation.md)
* [Documentación externa](External-Documentation.md)
* [Uso de GPIO](GPIO.md)
* [GitHub de Agon Projects](Projects.md)
* [Proyectos de terceros](Third-Party-Projects.md)
* [Preguntas frecuentes](FAQ.md)

## ¿Dónde puedo comprar uno?

- [Mouser](https://www.mouser.com/ProductDetail/Olimex-Ltd/AgonLight2?qs=9vOqFld9vZWAIti5ng59Vw%3D%3D)
- [The Pi Hut](https://thepihut.com/products/agonlight2-z80-bbc-basic-retro-single-board-computer)
- [Olimex Ltd](https://www.olimex.com/Products/Retro-Computers/AgonLight2/open-source-hardware)
- [DigiKey](https://www.digikey.com/en/products/detail/olimex-ltd/AGONLIGHT2/19204345)
- [PCBWay](https://www.pcbway.com/project/gifts_detail/Agon_light_3f7ffaa8.html)
- [Agon Light Australia](https://agonlight.au)
- [Agon Light Store (Reino Unido)](http://agon-light.store)
- [Agon Console8 de Heber (Reino Unido)](https://shop.heber.co.uk/agon-console8/)
