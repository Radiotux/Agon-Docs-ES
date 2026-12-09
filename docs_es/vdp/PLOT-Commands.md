# VDU 25: Comandos PLOT

`VDU 25, code, x; y;`

El sistema VDP de Agon admite una serie de comandos `PLOT` a través de `VDU 25`, que se utilizan para dibujar líneas, círculos y otras formas en la pantalla.  El conjunto de comandos se hereda del BBC Micro de Acorn, además de la ROM Graphics eXtension (GXR) de Acorn.

Todos los comandos PLOT enviados al VDP requieren un byte de comando, seguido de dos valores de 16 bits para las coordenadas X e Y.  El byte de comando se utiliza para especificar la operación de dibujo y el modo en el que se lleva a cabo dicha operación.

La mayoría de los comandos PLOT requieren coordenadas adicionales además del único par proporcionado con el comando. El sistema gráfico funciona utilizando el concepto de un «cursor gráfico» y realiza un seguimiento de las últimas posiciones de dicho cursor.  Cada comando PLOT «empuja» una copia de la posición actual del cursor gráfico a una pila (stack) y, a continuación, desplaza el cursor gráfico a la nueva posición.  Los comandos que requieren coordenadas adicionales consultarán las últimas posiciones de la pila (stack) para determinar dichas coordenadas.

La compatibilidad con los comandos PLOT ha ido aumentando con el tiempo y, a partir de la versión VDP 2.16, el Agon admite ahora todas las operaciones disponibles en un BBC Micro con una ROM GXR o en RISC OS. También se admite el conjunto básico completo de modos de dibujo de GCOL, aunque por el momento no están disponibles los rellenos de patrones.

Los comandos PLOT se dividen esencialmente en una operación de dibujo y un modo que controla cómo se realiza dicha operación.  Hay 8 modos diferentes para cada operación.  El byte de comando se divide efectivamente en dos partes: los 3 bits inferiores definen el modo y los 5 bits superiores definen la operación de dibujo.

A continuación se muestra el conjunto completo de códigos PLOT compatibles con el VDP del Agon.

| Código PLOT | (Decimal) | Efecto |
| --------- | --------- | ------ |
| &00-&07 | 0-7 | Línea continua, incluye ambos extremos |
| &08-&0F | 8-15 | Línea continua, se omite el punto final |
| &10-&17 | 16-23 | Línea punteada, incluye ambos extremos, el patrón se reinicia §§§§ |
| &18-&1F | 24-31 | Línea punteada, se omite el punto final, el patrón se reinicia §§§§ |
| &20-&27 | 32-39 | Línea continua, se omite el primer punto |
| &28-&2F | 40-47 | Línea continua, se omiten ambos puntos |
| &30-&37 | 48-55 | Línea punteada, se omite el primer punto, el patrón continúa §§§§ |
| &38-&3F | 56-63 | Línea punteada, se omiten ambos puntos, el patrón continúa §§§§ |
| &40-&47 | 64-71 | Trazado de puntos |
| &48-&4F | 72-79 | Relleno de línea a la izquierda y a la derecha hasta el área que no es fondo §§ |
| &50-&57 | 80-87 | Relleno de triángulo |
| &58-&5F | 88-95 | Relleno de línea a la derecha hasta el fondo §§ |
| &60-&67 | 96-103 | Relleno de rectángulo |
| &68-&6F | 104-111 | Relleno de línea a la izquierda y a la derecha hasta el primer plano §§ |
| &70-&77 | 112-119 | Relleno de paralelogramo |
| &78-&7F | 120-127 | Relleno de línea a la derecha hasta fuera del primer plano §§ |
| &80-&87 | 128-135 | Relleno completo hasta fuera del fondo §§§§§ |
| &88-&8F | 136-143 | Relleno hasta el primer plano §§§§§ |
| &90-&97 | 144-151 | Contorno de círculo |
| &98-&9F | 152-159 | Relleno de círculo |
| &A0-&A7 | 160-167 | Arco circular §§§§ |
| &A8-&AF | 168-175 | Segmento circular §§§§ |
| &B0-&B7 | 176-183 | Sector circular §§§§ |
| &B8-&BF | 184-191 | Copiar/mover rectángulo |
| &C0-&C7 | 192-199 | Contorno de elipse §§§§§ |
| &C8-&CF | 200-207 | Relleno de elipse §§§§§ |
| &D0-&D7 | 208-215 | Sin definir |
| &D8-&DF | 216-223 | Relleno de trazado (Experimental: sin definir en sistemas Acorn) §§§§ |
| &E0-&E7 | 224-231 | No definido |
| &E8-&EF | 232-239 | Trazado de mapa de bits § |
| &F0-&F7 | 240-247 | No definido |
| &F8-&FF | 248-255 | No definido |

Dentro de cada grupo de ocho códigos de trazado, los efectos son los siguientes:

| Código de trazado | Efecto |
| --------- | ------ |
| 0  (8) | Desplazar relativo |
| 1  (9) | Trazar relativo en el color de primer plano actual |
| 2  (A) | Trazar relativo en el color inverso lógico §§§ |
| 3  (B) | Trazar relativo en el color de fondo actual |
| 4  (C) | Mover en posición absoluta |
| 5  (D) | Trazar en posición absoluta con el color de primer plano actual |
| 6  (E) | Trazar en posición absoluta con el color lógico inverso §§§ |
| 7  (F) | Trazar en posición absoluta con el color de fondo actual |

Los códigos 0-3 utilizan los datos de posición proporcionados como parte del comando como una posición relativa, sumando la posición indicada a la posición actual del cursor gráfico.  Los códigos 4-7 utilizan los datos de posición proporcionados como parte del comando como una posición absoluta, estableciendo la posición actual del cursor gráfico en la posición indicada.

Los distintos comandos de trazado «Relleno de línea» tienen un efecto adicional, que consiste en ajustar la posición del cursor gráfico al borde derecho de la línea rellenada, en caso de que se haya dibujado una.

§ Compatibilidad añadida en Agon Console8 VDP 2.1.0<BR>
§§ Compatibilidad añadida en Agon Console8 VDP 2.2.0<BR>
§§§ Compatibilidad añadida en Agon Console8 VDP 2.6.0<BR>
§§§§ Compatibilidad añadida en Agon Console8 VDP 2.7.0<BR>
§§§§§ Compatibilidad añadida en Agon Platform VDP 2.16.0<BR>


## Interacción con los modos de pintura de GCOL

El comando GCOL (`VDU 18, mode, colour`) se utiliza para establecer el modo de pintura del comando PLOT. El modo de pintura se utiliza para controlar cómo interactúa el comando PLOT con los píxeles existentes en la pantalla.

Hasta la versión Console8 VDP 2.6.0, el único modo de pintura GCOL totalmente compatible era el modo 0, que establece el píxel en el valor de color de destino.  Este es el modo predeterminado y se utiliza si no se ha emitido ningún comando GCOL.  Existía una compatibilidad limitada con el modo 4, que invierte el píxel, pero solo se admitía para operaciones de dibujo de líneas rectas.

A partir de Console8 VDP 2.6.0, los siguientes modos están ahora disponibles para todas las operaciones de trazado actualmente compatibles:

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

Los comandos PLOT que utilizan un código de trazado «inverso» son esencialmente idénticos a establecer un modo de pintura GCOL de 4, y anularán temporalmente el modo de pintura GCOL actual si se ha establecido un modo de pintura GCOL diferente.

Nota: actualmente, el Agon no admite números de modo de pintura GCOL fuera del rango 0-7; cualquier comando enviado con un número mayor se ignorará. En los sistemas Acorn, estos números podían utilizarse para otras acciones, como los rellenos de patrones.


## Dibujo de líneas (códigos PLOT &00-&3F)

Para todos los códigos PLOT de dibujo de líneas, la posición indicada con el comando PLOT es el punto final de la línea. El punto inicial de la línea es la última posición de la pila (stack) del cursor gráfico.

En Agon Console8 VDP 2.7.0 se añadió la compatibilidad con el trazado de líneas punteadas.  El patrón predeterminado es 1 píxel encendido, 1 píxel apagado, pero esto se puede modificar mediante el comando `VDU 23, 6, n1-n8`, que admite 8 bytes de datos. La longitud del patrón se puede establecer mediante `VDU 23, 0, 242, n`, donde n es el número de píxeles del patrón.  Si se establece una longitud de cero, se restablecerá el patrón predeterminado con una longitud de 8.  Al trazar una línea, el patrón se repite tantas veces como sea necesario para trazarla y se utilizará a partir del bit más alto de los datos del patrón, repitiéndose tantas veces como sea necesario para trazar toda la línea.


## Códigos de relleno de líneas (códigos PLOT &48-&4F, &58-5F, &68-6F, &78-&7F)

Estos diversos códigos PLOT rellenarán líneas horizontales en la pantalla. Al ejecutar un relleno de línea, el sistema gráfico escaneará la línea para encontrar las posiciones de inicio y fin adecuadas, en función del código PLOT utilizado y del contenido de la pantalla. La posición final de fin calculada se insertará en la pila del cursor gráfico.


## Códigos de relleno por inundación (códigos PLOT &80-&87, &87-8F)

Estos códigos PLOT realizarán un relleno por inundación a partir de la ubicación inicial especificada.

Nota: debido a la forma en que funciona el sistema gráfico en el Agon, los distintos códigos PLOT de relleno de líneas y relleno en masa se ejecutarán de forma inmediata, lo que provocará que también se realicen cualquier otra operación de dibujo en cola. Esto es necesario para garantizar que la pila del cursor gráfico se mantenga debidamente actualizada.  En el futuro, es posible que ofrezcamos una opción que permita omitir la actualización de la pila del cursor gráfico y que estos PLOT se pongan en cola.


## Triángulos rellenos (códigos PLOT &50-&57)

Los triángulos rellenos se dibujan utilizando las dos últimas posiciones de la pila del cursor gráfico y la posición indicada con el comando PLOT.

El comportamiento del comando de relleno de triángulos ha cambiado ligeramente en Agon Console8 VDP 2.6.0, y es posible que observes algunas diferencias sutiles en los píxeles exactos dibujados al utilizar este comando.  Lamentablemente, el comportamiento anterior no era compatible con los nuevos modos de pintura GCOL, por lo que hubo que modificarlo. Este comportamiento es coherente con las «buenas prácticas» generales para los algoritmos de relleno de triángulos, por lo que debería resultar más predecible y fiable.  A modo de ejemplo, con el nuevo método de trazado de triángulos es posible dibujar un abanico de triángulos utilizando un modo de pintura EOR, y no se observará que los bordes de los triángulos «se anulen entre sí», como ocurría con el comportamiento anterior.

Este nuevo comportamiento no es del todo coherente con el de la BBC Micro o la ROM del GXR, pero sí lo es con los sistemas gráficos modernos y debería resultar más predecible y fiable.  En la práctica, las diferencias son mínimas y no deberían afectar a la mayoría de los programas.


## Rectángulos rellenos (códigos PLOT &60-&67)

Los rectángulos rellenos se dibujan utilizando la última posición de la pila (stack) del cursor gráfico y la posición indicada con el comando PLOT para definir dos vértices de un rectángulo.


## Paralelogramos rellenos (códigos PLOT &70-&77)

Los paralelogramos requieren la definición de tres puntos. Por lo tanto, utilizarán los dos últimos puntos añadidos a la pila (stack) del cursor gráfico, junto con la posición indicada mediante el comando PLOT.

Los tres puntos indicados representan tres vértices cualesquiera del paralelogramo. El primer y el último (tercer) punto se utilizan para definir vértices opuestos del paralelogramo.  El sistema gráfico calculará la cuarta esquina del paralelogramo como un punto opuesto a la segunda esquina y, a continuación, rellenará la figura.


## Dibujo de círculos (códigos PLOT &90-&9F)

Para dibujar un círculo es necesario definir dos puntos. Por lo tanto, se utilizará el último punto insertado en la pila (stack) del cursor gráfico, junto con la posición indicada mediante el comando PLOT. El primer punto es el centro del círculo y el segundo punto es un punto situado en la circunferencia del círculo.


## Arcos, segmentos y sectores (códigos PLOT &A0-&B7) §§§§

Los arcos, segmentos y sectores requieren que se definan tres puntos. Por lo tanto, utilizarán los dos últimos puntos añadidos a la pila (stack) del cursor gráfico, junto con la posición indicada mediante el comando PLOT.

Los arcos, segmentos y sectores se trazan siempre en sentido antihorario, desde un punto inicial hasta un punto final.

El primer punto define el inicio del arco, segmento o sector, que es un punto situado en la circunferencia del círculo.  El segundo punto define el centro del círculo del que forma parte el arco, segmento o sector.  La distancia entre el primer punto y el segundo define el radio del círculo.  El punto final (especificado con el comando PLOT) define el final del arco, segmento o sector.  Este punto no tiene por qué estar en la circunferencia del círculo, y el sistema gráfico calculará el punto de la circunferencia en el que termina el arco, el segmento o el sector. En cambio, el punto final se utiliza, en la práctica, para definir el ángulo del arco.


## Elipses (códigos PLOT &C0-&C7, &C8-&CF)

El dibujo de elipses también requiere la definición de tres puntos. Se utilizan los dos últimos puntos insertados en la pila (stack) del cursor gráfico, junto con la posición indicada mediante el comando PLOT.

El primer punto se utilizará para marcar el centro de la elipse.  El segundo punto es un punto «más exterior» situado a la misma altura que el punto central de la elipse que se desea dibujar.  El último punto proporcionado con el comando PLOT es el punto más alto o más bajo de la elipse.

Esto permite dibujar elipses que no estén alineadas con los ejes; es decir, admite el dibujo de una elipse «deformada».


## Copiar/mover rectángulos (códigos PLOT &B8-&BF)

Estos códigos PLOT se interpretan de forma ligeramente diferente a los demás.  El objetivo de estos comandos es copiar o mover un rectángulo de píxeles de una ubicación a otra.  El rectángulo viene definido por las dos últimas posiciones de la pila (stack) del cursor gráfico, y la posición indicada con el comando PLOT es el destino al que se copiará el rectángulo.

Una operación de «desplazamiento» copiará el rectángulo a la nueva ubicación y, a continuación, borrará el rectángulo original utilizando el color de fondo definido actualmente.  (Nota: el modo de pintura de fondo GCOL _no_ se utiliza al rellenar el rectángulo original; los píxeles se establecerán con el color de fondo).  Una operación de «copia» copiará el rectángulo a la nueva ubicación, pero dejará el rectángulo original en su sitio.

| Código PLOT | Efecto |
| --------- | ------ |
| &B8 | Mover el cursor respecto a la última posición |
| &B9 | Desplazamiento relativo del rectángulo |
| &BA | Copia relativa del rectángulo |
| &BB | Copia relativa del rectángulo |
| &BC | Mover el cursor a una posición absoluta |
| &BD | Desplazamiento absoluto del rectángulo |
| &BE | Copia absoluta del rectángulo |
| &BF | Copia absoluta del rectángulo |


## Rellenar trazado - Experimental (códigos PLOT &D8-&DF) §§§§

La capacidad de dibujar una ruta rellena se añadió en la versión 2.7.0 de Agon Console8 VDP. Este comando no formaba parte del conjunto original de comandos PLOT de Acorn, ni en el BBC Micro, ni en su ROM de extensión gráfica, ni en los sistemas operativos posteriores de Acorn Archimedes.  Por lo tanto, por el momento debe considerarse experimental. Aunque en el momento de redactar esta documentación se considera poco probable que este comando sufra cambios, _sí_ es posible que se elimine o se modifique en futuras versiones.

Este comando rellenará una ruta definida por un número arbitrario de puntos.  La ruta debe tener una longitud mínima de tres puntos.

Dado que la ruta tiene una longitud arbitraria, el funcionamiento de este comando difiere del de otros comandos PLOT.

Todas las nuevas trayectorias comenzarán con los dos últimos puntos añadidos a la pila (stack) del cursor gráfico, más la posición indicada con el comando PLOT.  De este modo, la trayectoria comienza con tres puntos y, por lo tanto, si no se reciben comandos posteriores para ampliarla, se dibujará un triángulo.

Si el siguiente comando VDU recibido inmediatamente después de un comando de trazado de «trayectoria de relleno» es también un comando PLOT de «trayectoria de relleno» coincidente, la trayectoria se ampliará con la nueva posición indicada en el comando PLOT.  Si el siguiente comando VDU no es un comando PLOT de «trayectoria de relleno» coincidente, la trayectoria se considerará completa, es decir, se cerrará conectando el último punto con el primero y el sistema gráfico rellenará entonces el área definida por la trayectoria.

Tenga en cuenta que cualquier comando PLOT de «desplazamiento» se interpretará como el cierre de la ruta actual.  Aunque los comandos PLOT de posicionamiento absoluto y relativo pueden combinarse al trazar una ruta, el cambio entre diferentes códigos (como de comandos PLOT de «primer plano» a «fondo») se interpretará como el cierre de la ruta actual y el inicio de una nueva.

Si se reciben otros comandos VDU tras un comando PLOT de «rellenar trazado», se considerará que el trazado está completo y el sistema gráfico rellenará el área definida por el trazado. Del mismo modo, si hay un retraso significativo entre la recepción por parte del VDP de los comandos PLOT de «rellenar trazado» , incluso si el siguiente comando utiliza un código PLOT coincidente, se considerará que el trazado está completo y el sistema gráfico rellenará el área definida por el trazado.

Como consecuencia de este modo de funcionamiento, no es posible introducir de forma interactiva varios comandos PLOT de «rellenar trazado» uno tras otro en el indicador de comandos de BASIC utilizando comandos separados en varias líneas, ya que el sistema interpretará la salida de caracteres para la introducción de comandos como el cierre del trazado actual.  En su lugar, los trazados de relleno deben definirse en una única secuencia de comandos, sin interrupciones por otros comandos VDU, normalmente como parte de un programa.


## Trazados de mapa de bits (códigos PLOT &E8-&EF) {#bitmap-plot}

Los trazados de mapa de bits dibujarán en pantalla el mapa de bits seleccionado actualmente.

Antes de poder utilizar un trazo de mapa de bits, se debe seleccionar un mapa de bits válido mediante `VDU 23, 27, 0, id` o `VDU 23, 27, &20, bufferId;`.

Los trazos de mapa de bits solo dibujarán en pantalla los píxeles no transparentes.  Cuando se utilizan PLOT de «primer plano», el mapa de bits se dibuja en pantalla utilizando el modo de pintura GCOL de primer plano actual y el color del mapa de bits.  Cuando se utilizan PLOT de «fondo», el mapa de bits se dibuja en pantalla utilizando el modo de pintura GCOL de fondo actual y el color de fondo seleccionado en ese momento.  Los modos de trazado inverso invierten los píxeles en pantalla que se corresponden con los píxeles no transparentes del mapa de bits.

A partir de la versión 2.9.0 del VDP de Console8, es posible establecer una matriz de transformación afín que se aplicará a los trazados de mapas de bits.  Esto permite escalar, rotar, inclinar y desplazar los mapas de bits al dibujarlos en pantalla. La matriz de transformación se configura mediante `VDU 23, 0, &96, 1, bufferId;`, tal y como se documenta en la documentación de [Comandos del sistema](System-Commands.md).  La API de comandos almacenados en buffer proporciona comandos para establecer y manipular la matriz de transformación, y está documentada en la documentación de [Comandos almacenados en buffer](Buffered-Commands-API.md).


## Compatibilidad con PLOT anterior a la versión 1.04 de VDP

Antes de la versión VDP 1.04, la compatibilidad con el comando PLOT era muy limitada, no admitía el posicionamiento relativo y presentaba interpretaciones erróneas e incorrectas de algunos de los códigos PLOT. A partir de la versión VDP 1.04, la compatibilidad con el comando PLOT ha mejorado considerablemente y ahora es mucho más compatible con el BBC Micro y la ROM GXR.

El error más significativo era la interpretación errónea de varios comandos «move», que se interpretaban como «draw».  Como resultado, es posible que algunos programas escritos para versiones anteriores del Firmware del VDP ya no funcionen correctamente.  Sin embargo, corregir estos programas suele ser muy sencillo y, por lo general, solo implica cambiar el código PLOT utilizado.


## Compatibilidad

Si el VDP no reconoce una operación de trazado, la ignorará. Esto te permite escribir programas que «detecten» si el VDP admite una operación de trazado concreta y, en caso afirmativo, la utilicen; o, en caso contrario, recurran a una alternativa.
