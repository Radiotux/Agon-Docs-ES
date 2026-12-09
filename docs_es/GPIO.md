# Pines GPIO del usuario

GPIO, siglas de «General Purpose Input and Output» (entrada y salida de propósito general), es una interfaz de un ordenador que no está dedicada a una única tarea. En el Agon, esto se presenta como una serie de pines a los que el usuario puede conectarse. Pueden utilizarse para controles de entrada, como un joystick o botones, sensores de movimiento, o bien como salidas para controlar las luces del árbol de Navidad, enviar datos a otras pantallas, microprocesadores o incluso conectarse a Internet.

Aunque comparten muchos pines similares, existen algunas variaciones entre los distintos modelos de la gama Agon.

La primera generación de Agon Light cuenta con una doble fila de 32 pines, mientras que la Agon Light 2 tiene una doble fila de 34 pines. El par adicional de pines se ha añadido para la conexión de una fuente de alimentación por batería.

La Agon Console 8 añade unas cuantas filas adicionales para una mayor conectividad con otras partes del procesador ESP.

Puedes encontrar más información sobre el uso de estas funciones en la [documentación de la API de MOS](mos/API.md).


## Disposición de pines GPIO - Agon Light original de Bernardo Kastrup

Vista desde atrás, con la cara de los componentes hacia arriba, y el conector a la derecha de la placa.

![](./images/iopinsAL1.png)


## Disposición de pines GPIO - Agon Light Origins Edition de Bernardo Kastrup

Vista desde atrás, con la cara de los componentes hacia arriba y el conector a la derecha de la placa. Presenta un ligero cambio, con un par adicional de pines en el lado derecho. La numeración de los pines es la misma que la de la Agon Light 2 de Olimex.

![](./images/io_origins.png)

## Disposición de pines GPIO - Agon Light 2 fabricado por Olimex

La disposición general es la misma que la de la Origins Edition, salvo los pines 1 y 2.

![](./images/iopinsAL2.png)

El conector UEXT, propio de Olimex, está montado junto al bus de E/S principal.

Ten en cuenta que, aunque hay pines duplicados expuestos en el conector UEXT y en el bus de E/S principal, están conectados a los mismos pines del chip eZ80. Están ahí por comodidad, pero no proporcionan ningún puerto de hardware adicional.

A veces resulta útil disponer de los pines duplicados para diferentes fines. Por ejemplo, conectar un mando Nunchuck de Nintendo al UEXT utilizando la placa adaptadora de Olimex, y un joystick al bus de E/S principal.

![](./images/io_uext.png)

## Disposición de pines GPIO: Console 8 fabricada por Heber

Vista desde la parte superior frontal, con la cara de los componentes hacia arriba.

La numeración de pines de la Console 8 es diferente y, aunque a primera vista parezcan similares, algunos de los pines no coinciden con los de la Agon Light, por lo que no se debe conectar un periférico de la Agon Light al bus IO de una Console 8.
Los pines marcados con * pasan por un transputer.

![](./images/iopinsC8.png)
