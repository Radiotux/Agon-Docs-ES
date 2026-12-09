# VDU 23, 27: Mapas de bits, sprites y cursor del ratón

VDU 23, 27 está reservado para las funciones de mapas de bits, sprites y cursor del ratón.

A partir de la versión 1.04 del VDP, el sistema de mapas de bits está integrado con la [API de comandos en búfer](Buffered-Commands-API.md).  Los datos de los mapas de bits se almacenan en buffers y pueden manipularse mediante la API de comandos en búfer del VDP.


## Mapas de bits

El sistema de mapas de bits que tenemos en el Agon utiliza comandos inspirados en el sistema Graphics eXtension ROM (GXR) de Acorn.  Se cometieron algunos errores en la interpretación original de los comandos GXR, por lo que, hasta el lanzamiento de la versión 2.2.0 del VDP de Console8, no era posible utilizar en el Agon código escrito para GXR.

En realidad, Acorn solo disponía de dos comandos VDU para lo que denominaba «sprites», que en el Agon consideramos «mapas de bits».  El primer comando se utilizaba para seleccionar un mapa de bits (de modo que pudiera utilizarse posteriormente con un comando PLOT adecuado), y el segundo servía para definir un mapa de bits a partir de un área de la pantalla.

El enfoque adoptado en el Agon (al menos inicialmente) consistió en redefinir el comando «definir mapa de bits a partir de la pantalla» para permitir, en su lugar, la carga de una imagen de mapa de bits binaria.  Al hacerlo, los parámetros del comando cambiaron y el identificador del mapa de bits desapareció de los parámetros del comando. En su lugar, en el Agon es necesario ejecutar siempre un comando «seleccionar mapa de bits» antes de cualquier otro comando relacionado con mapas de bits para establecer el mapa de bits que se va a utilizar.  Además, en el Agon, antes de la versión 2.2.0 de Console8 VDP, el trazado de mapas de bits solo podía realizarse con un comando personalizado, y no con los comandos estándar `PLOT`.

A partir de la versión 2.2.0 de Console8 VDP, ya es posible utilizar código «sprite» al estilo Acorn GXR en un Agon.  Ahora se admite el código `PLOT` para dibujar mapas de bits, y el comando de mapa de bits 1 puede utilizarse para capturar datos de la pantalla en un mapa de bits de forma idéntica a como se hace en el GXR.  La documentación sobre el comando [`PLOT`](PLOT-Commands.md) (`VDU 25`) explica cómo utilizarlo para dibujar mapas de bits.

Además de los dos comandos del GXR, el VDP del Agon dispone de varios comandos más para gestionar mapas de bits, así como de comandos adicionales para gestionar «sprites».

Como se ha señalado anteriormente, los datos de los mapas de bits se almacenan en buffers.  El diseño original de la API de Acorn solo permite un máximo de 255 mapas de bits, ya que utilizaba un identificador de 8 bits; sin embargo, los buffers se identifican con un identificador de 16 bits.  Esto significa que el VDP del Agon puede admitir un número mucho mayor de mapas de bits, en teoría hasta 65 534. Para permitir el acceso a estos mapas de bits adicionales, el VDP del Agon dispone de varios comandos adicionales que trabajan con mapas de bits utilizando identificadores de 16 bits.  Esos identificadores de 16 bits se corresponden directamente con los identificadores de los buffers en los que se almacenan los mapas de bits.  Los mapas de bits con identificadores de 8 bits se asignan automáticamente a identificadores de buffer en el rango 64 000-64 255.

En general, los comandos para gestionar mapas de bits mediante identificadores de 16 bits se numeran 32 más que el comando equivalente que utiliza un identificador de 8 bits (32 es `&20` en hexadecimal).  Por ejemplo, el comando para seleccionar un mapa de bits con un identificador de 8 bits es `VDU 23, 27, 0, n`, mientras que el comando para seleccionar un mapa de bits con un identificador de 16 bits es `VDU 23, 27, &20, bufferId;`.

Almacenar mapas de bits en buffers permite manipular sus datos mediante la API de comandos de buffer.  Esto permite, por ejemplo, cambiar los colores de los mapas de bits, reflejar un mapa de bits o dividirlo en varios mapas de bits.

\* Los comandos marcados con un asterisco solo están disponibles en VDP 2.2.0 o posterior.
\** Los comandos marcados con un doble asterisco solo están disponibles en VDP 2.6.0 o posterior.
\*** Los comandos marcados con un asterisco triple solo están disponibles en VDP 2.12.0 o posterior.

Los comandos para gestionar mapas de bits son los siguientes:

### `VDU 23, 27, 0, n`: Seleccionar mapa de bits n {#select-bitmap-8bit}

Esto selecciona el mapa de bits con el identificador de 8 bits indicado como el mapa de bits «activo» actualmente para los comandos de mapas de bits posteriores.

Como se ha señalado anteriormente, los mapas de bits con identificadores de 8 bits se almacenan en buffers con un identificador de 64000+`n`.

Es necesario seleccionar un mapa de bits antes de poder trazarlo en la pantalla o utilizar cualquier otro comando de mapa de bits.


### `VDU 23, 27, 1, w; h; b1, b2 ... bn`: Cargar datos de mapa de bits en color en el mapa de bits actual

Este comando se utiliza para cargar datos de mapa de bits directamente en el mapa de bits seleccionado actualmente.

Nota: en lugar de utilizar este comando para cargar datos de mapa de bits, se recomienda utilizar el enfoque de la [API de comandos en buffer](Buffered-Commands-API.md#bitmap-buffers)].

Antes de poder cargar datos de mapa de bits en un mapa de bits con este comando, primero debe seleccionar el mapa de bits mediante `VDU 23, 27, 0, n`, donde `n` es el identificador de 8 bits del mapa de bits que se va a cargar, o mediante `VDU 23, 27, &20, bufferId;` utilizando un identificador de buffer de 16 bits.

Los datos del mapa de bits se proporcionan como una serie de bytes como parte del comando en formato RGBA8888, lo que significa que cada píxel está representado por cuatro bytes, uno para cada uno de los componentes rojo, verde, azul y alfa del píxel.  El valor de cada componente está comprendido entre 0 y 255.  Los bytes se especifican en orden de filas, comenzando por la esquina superior izquierda del mapa de bits, y avanzando a lo largo de las filas y, a continuación, a lo largo de las columnas.

La anchura y la altura del mapa de bits deben indicarse en píxeles y deben coincidir con el número de bytes especificado en los datos. Si la anchura y la altura no coinciden con los datos, el comando fallará.

Cabe señalar que, aunque el formato de imagen compatible con este comando es el de imágenes a todo color de 24 bits con 256 niveles de transparencia (alfa) por píxel, el hardware del Agon solo es capaz de mostrar 2 bits por canal de color.  Además, el sistema gráfico no admite realmente la transparencia, por lo que cualquier valor alfa distinto de cero se interpreta como «totalmente visible».  Los datos cargados mediante este comando permanecen en formato RGBA8888 en el VDP, pero se convierten sobre la marcha cuando el mapa de bits se dibuja en la pantalla.

(Dado que RGBA8888 es un formato muy ineficiente, teniendo en cuenta las limitaciones del hardware, ahora hay otras opciones disponibles.  La carga de mapas de bits con este comando puede llevar mucho tiempo, y no es posible intercalar otros comandos, como mostrar el progreso en pantalla, mientras se envían los datos.  Sin embargo, existen formas alternativas de gestionar los datos que evitan estos problemas.  Consulta la sección «Uso de buffers para mapas de bits» en el documento [API de comandos con buffer](Buffered-Commands-API.md) para obtener más información.)

### `VDU 23, 27, 1, n, 0, 0;`: Capturar datos de pantalla en el mapa de bits n *

Este comando, añadido en Agon Console8 VDP 2.2.0, es compatible con el comando Acorn GXR del mismo número.  Captura los datos de pantalla en el mapa de bits con el ID de 8 bits especificado.

Esta versión del comando `VDU 23, 27, 1` difiere de la documentada anteriormente en que no es necesario seleccionar explícitamente un mapa de bits antes de capturar los datos de la pantalla en él. El identificador del mapa de bits se pasa como parámetro a esta versión del comando.

Como habrás podido observar, este comando no incluye ninguna dimensión para el mapa de bits. Estas se establecen a través del sistema gráfico, tomando las dos últimas posiciones del cursor gráfico para definir el rectángulo del mapa de bits.  Cualquier comando del tipo `PLOT` o `VDU 25` desplazará la posición del cursor gráfico; normalmente se utilizan comandos de trazado del tipo «move» para definir el rectángulo.

Para que quede claro, este comando debe ejecutarse _después_ de dos comandos PLOT del tipo «move».

Si ya existe un mapa de bits con el ID indicado, se sobrescribirá; del mismo modo, si ya se ha definido un buffer con el ID 64000+`n`, este también se sobrescribirá.

Hasta la versión 2.5.0 de Console8 VDP, ambos inclusive, los datos del mapa de bits capturados mediante este comando se almacenarán en formato «nativo».  La naturaleza del formato «nativo» varía en función del modo de pantalla.  En todos los modos de pantalla, el mapa de bits utilizará 1 byte por píxel, pero los datos contenidos en ese byte varían.  En los modos de 64 colores, los datos están esencialmente en formato RGB222 sin canal alfa.  Es posible convertir los mapas de bits capturados en modos de 64 colores al formato RGBA2222 utilizando la operación OR del comando «adjust» de la [API de comandos en buffer](Buffered-Commands-API.md), realizando una operación OR entre todos los bytes del buffer del mapa de bits y `&C0` para establecer los bits alfa de los píxeles como «opacos», y, a continuación, recreando el mapa de bits a partir del buffer correspondiente para que tenga el formato RGBA2222 (formato 1).  Para todos los demás modos de pantalla, el byte representa un índice de paleta.  Un efecto indeseado de esto es que un mapa de bits capturado en un modo de pantalla puede no ser compatible con otros modos de pantalla.

Además, hasta la versión 2.5.0 de Console8 VDP, inclusive, los mapas de bits capturados con este comando utilizaban coordenadas «exclusivas», por lo que resultaban 1 píxel más cortos y más estrechos que el área definida por las posiciones del cursor gráfico.  (Esto _no_ es coherente con el comportamiento de este comando en los sistemas Acorn.)

A partir de Console8 VDP 2.6.0, los datos de mapa de bits capturados con este comando se almacenarán en formato RGBA2222, independientemente del modo de pantalla.  Esto tiene como objetivo garantizar que los datos sean coherentes y predecibles, y permitir el uso del mapa de bits en cualquier modo de pantalla.

Los mapas de bits capturados en Console8 VDP 2.6.0 o versiones posteriores también utilizan ahora coordenadas «inclusivas», por lo que serán 1 píxel más altos y más anchos que los mapas de bits capturados en versiones anteriores del VDP.  Esto garantiza que el mapa de bits capture toda el área definida por las posiciones del cursor gráfico.  Esto es coherente con el comportamiento de este comando en los sistemas Acorn.

### `VDU 23, 27, 2, w; h; col1; col2;`: Crear un mapa de bits rectangular de color sólido

Crea un nuevo mapa de bits en formato RGBA8888 con el ancho y la altura indicados, y lo rellena con un color sólido.  El color se especifica mediante dos números de 16 bits, col1 y col2, que se combinan para formar un número de 32 bits en la gama de colores RGBA.

El mapa de bits se crea en el buffer con el ID 64000+`n`, donde `n` es el ID de 8 bits especificado en el comando. `VDU 23, 27, 3, x; y;`: Dibuja el mapa de bits actual en pantalla en la posición de píxeles x, y

Antes de la versión 2.2.0 del VDP de Agon Console8, esta era la única forma de dibujar un mapa de bits en pantalla. En versiones más recientes del VDP, se recomienda encarecidamente utilizar en su lugar el [comando PLOT](PLOT-Commands.md#bitmap-plot).

Antes de poder utilizar este comando, se debe seleccionar un mapa de bits válido mediante `VDU 23, 27, 0, n`, donde `n` es el identificador de 8 bits del mapa de bits que se va a dibujar, o mediante `VDU 23, 27, &20, bufferId;` utilizando un identificador de buffer de 16 bits.

Los parámetros x e y indican la posición en píxeles en la pantalla en la que se dibujará la esquina superior izquierda del mapa de bits.  Esto contrasta con los comandos `PLOT`, que (por defecto) utilizan coordenadas del sistema operativo, donde el origen se encuentra en la esquina inferior izquierda de la pantalla y siempre se considera que la pantalla tiene unas dimensiones de 1280x1024.

Ten en cuenta que este comando no tiene en cuenta la ventana gráfica actual, el sistema de coordenadas seleccionado, el modo de dibujo actual ni ninguna transformación que pueda estar activa para los trazados de mapas de bits.  El mapa de bits simplemente se dibujará en la posición de píxel indicada y _no_ se recortará según la ventana gráfica.  Por estas razones, se recomienda encarecidamente utilizar en su lugar los comandos [PLOT de mapas de bits](PLOT-Commands.md#bitmap-plot) adecuados.

### `VDU 23, 27, &20, bufferId;`: Seleccionar un mapa de bits utilizando un identificador de buffer de 16 bits *

Este comando es esencialmente idéntico a `VDU 23, 27, 0, n`, aunque utiliza un identificador de buffer de 16 bits en lugar de un identificador de mapa de bits de 8 bits.

### `VDU 23, 27, &21, w; h; format`: Crear un mapa de bits a partir del buffer seleccionado *

Este comando crea un nuevo mapa de bits a partir de los datos del buffer seleccionado actualmente.

Aunque los datos del mapa de bits se pueden cargar en un buffer en cualquier momento, antes de que dichos datos se puedan dibujar en pantalla deben convertirse en un mapa de bits.  El VDP necesita conocer la anchura y la altura del mapa de bits, así como el formato de los datos. Este comando realiza dicha conversión.

Los valores válidos para el parámetro de formato son:

| Valor | Significado |
| ----- | ------- |
| 0 | RGBA8888 (4 bytes por píxel) |
| 1 | RGBA2222 (1 byte por píxel) |
| 2 | Mono/Máscara (1 bit por píxel) |
| 3 | Reservado para uso interno del VDP (formato «nativo») |

Cabe señalar que el VDP del Agon no utiliza correctamente el canal «alfa» ni en el formato RGBA8888 ni en el RGBA2222.  Cualquier valor distinto de cero en el canal alfa se interpreta como «totalmente visible».  El VDP de Agon no admite actualmente la transparencia.  El canal alfa sigue almacenándose en los datos del mapa de bits y se utiliza cuando este se dibuja en la pantalla, pero no se emplea para fusionar el mapa de bits con el fondo.  (Si en el futuro mejoramos la compatibilidad con la transparencia, para mantener la compatibilidad lo haremos añadiendo nuevos formatos de mapa de bits, en lugar de cambiar el comportamiento de los formatos existentes).

Los mapas de bits mono/máscara pueden tener cualquier anchura, pero sus datos deben enviarse utilizando un número entero de bytes por fila.  Los mapas de bits Mono/Máscara también deben tener un color y utilizarán el color de primer plano de los gráficos seleccionado actualmente. Si deseas utilizar un color diferente, debes cambiar el color de primer plano de los gráficos antes de crear el mapa de bits.  Los mapas de bits mono/máscara solo dibujan sus píxeles «activados», y los píxeles «desactivados» son transparentes.

El uso del formato «nativo» está reservado para uso interno del VDP.  Presenta algunas limitaciones importantes y no está pensado para uso general.

Al igual que con `VDU 23, 27, 1, w; h; b1, b2...bn`, la anchura y la altura del mapa de bits deben indicarse en píxeles y deben coincidir con el número de bytes especificado en los datos. Si la anchura y la altura no coinciden con los datos, el comando fallará.

Antes de la versión 2.2.0 del VDP de Console8, no se admitían mapas de bits mono/máscara.

### `VDU 23, 27, &21, bitmapId; 0;`

Este comando captura un mapa de bits de la pantalla y lo almacena en el buffer con el identificador de buffer de 16 bits especificado.  Funciona igual que `VDU 23, 27, 1, n, 0, 0;`, pero utiliza un identificador de buffer de 16 bits en lugar de un identificador de mapa de bits de 8 bits.

La compatibilidad con este comando se añadió en la versión 2.2.0 del VDP.


## Sprites

El sistema de sprites del VDP de Agon es una extensión del sistema de mapas de bits.  En todas las versiones del VDP hasta la 2.11.0, ambas incluidas, no se trata de auténticos «sprites de hardware» como los que se pueden encontrar en algunas máquinas o consolas de 8 bits.  En su lugar, es mejor considerarlos como «mapas de bits dibujados automáticamente».  Esto conlleva algunas limitaciones y algunas consideraciones de rendimiento.

A partir de la versión 2.12.0 del VDP, este admite la opción de marcar algunos sprites como «sprites de hardware».  Estos presentan algunas limitaciones y consideraciones de rendimiento diferentes.  Para mayor claridad, cuando necesitemos diferenciar entre los dos tipos de sprites, nos referiremos a los sprites originales como «sprites de software» y a los nuevos como «sprites de hardware».  En la versión 2.12.0 del VDP, la función de sprites de hardware no está habilitada por defecto, y es necesario activar un indicador de prueba utilizando `VDU 23, 0, &F8, 2; 1;` para habilitarlos.

Por motivos de compatibilidad con el software existente, todos los sprites están configurados por defecto como sprites de software.

Técnicamente, el VDP admite hasta 256 sprites.  Deben definirse de forma contigua, por lo que el primer sprite es el sprite 0.  (Por el contrario, los mapas de bits pueden tener cualquier ID comprendido entre 0 y 65534.)  Una vez definida una selección de sprites, puedes activarlos mediante el comando `VDU 23, 27, 7, n`, donde `n` es el número de sprites que se van a activar. Esto activará los primeros `n` sprites, empezando por el sprite 0. Todos los sprites del 0 al n-1 deben estar definidos. Sin embargo, puedes configurar que los sprites dentro del rango «activo» queden ocultos, de modo que no se dibujen.

Un mismo sprite puede tener varios «fotogramas», es decir, diferentes mapas de bits.  (No es necesario que estos mapas de bits tengan el mismo tamaño.)  Esto permite que un sprite incluya una secuencia de animación, que puede reproducirse fotograma a fotograma o seleccionarse en cualquier orden.

Con los sprites de software, se puede utilizar cualquier formato de mapa de bits como fotograma de sprite.  No obstante, cabe señalar que no se recomienda utilizar mapas de bits en formato «nativo» como fotogramas de sprite, ya que no se pueden borrar de la pantalla.  (Como se ha señalado anteriormente, el formato de mapa de bits «nativo» no está realmente pensado para uso general.)  Esto explica, en parte, por qué, a partir de Agon Console8 VDP 2.6.0, los mapas de bits capturados de la pantalla se almacenan ahora en formato RGBA2222.

Los sprites de hardware están limitados al uso de mapas de bits en formato RGBA8888 o RGBA2222.

Para mover los sprites por la pantalla hay que cambiar su posición. Esto puede hacerse bien estableciendo la posición absoluta del sprite, bien desplazándolo un número determinado de píxeles. (Los sprites se posicionan mediante coordenadas de píxeles, y no mediante el sistema de coordenadas lógico del sistema operativo).  Los sprites de software no actualizarán su posición en pantalla hasta que se realice otra operación de dibujo o se ejecute explícitamente el comando `VDU 23, 27, 15`.

Estos son los comandos de sprites:

### `VDU 23, 27, 4, n`: Seleccionar el sprite n

Esto selecciona el sprite con el identificador de 8 bits indicado como el sprite «activo» actualmente para los comandos de sprites posteriores.

### `VDU 23, 27, 5`: Borrar fotogramas del sprite actual

Este comando borra todos los fotogramas del sprite actual. El sprite quedará sin fotogramas y, por lo tanto, no se dibujará en pantalla.

### `VDU 23, 27, 6, n`: Añadir el mapa de bits n como fotograma al sprite actual (donde el ID del buffer del mapa de bits es 64000+`n`)

Este comando añade un mapa de bits como fotograma al sprite actual.  El mapa de bits debe estar ya configurado y disponible para su uso.  Se ignorará cualquier intento de asignar a un fotograma un mapa de bits que aún no se haya definido.

### `VDU 23, 27, 7, n`: Activar n sprites

Este comando activa los primeros `n` sprites, empezando por el sprite 0.  Cualquier sprite dentro de ese rango que se haya configurado como oculto, o que no tenga ningún fotograma definido, no se dibujará.

### `VDU 23, 27, 8`: Seleccionar el siguiente fotograma del sprite actual

Este comando selecciona el siguiente fotograma del sprite seleccionado actualmente. Si el fotograma actual es el último del sprite, se seleccionará el primer fotograma.

### `VDU 23, 27, 9`: Seleccionar el fotograma anterior del sprite actual

Este comando selecciona el fotograma anterior del sprite actualmente seleccionado. Si el fotograma actual es el primero del sprite, se seleccionará el último fotograma.

### `VDU 23, 27, 10, n`: Seleccionar el enésimo fotograma del sprite actual

Este comando selecciona el enésimo fotograma del sprite actualmente seleccionado, contando los fotogramas a partir de cero. Si el número de fotograma está fuera de rango, el comando se ignorará.

### `VDU 23, 27, 11`: Mostrar el sprite actual

Este comando anula un comando «ocultar» anterior y hará que el sprite actual se dibuje en pantalla, siempre que se encuentre dentro del rango de sprites activos.

### `VDU 23, 27, 12`: Ocultar el sprite actual

Este comando hace que el sprite actual se oculte y no se muestre en pantalla. El sprite seguirá estando activo y se podrá volver a mostrar utilizando el comando «mostrar».

### `VDU 23, 27, 13, x; y;`: Mover el sprite actual a la posición de píxeles x, y

Este comando mueve el sprite actual a la posición de píxeles indicada en la pantalla. El sprite se dibujará en la esquina superior izquierda del mapa de bits del sprite, por lo que la posición indicada corresponde a la esquina superior izquierda del sprite.

Nota: en el caso de los sprites de software, es posible que el sprite no se mueva en pantalla inmediatamente después de este comando. Un sprite de software se volverá a dibujar, reflejando su nueva posición, bien cuando se realice otra operación de dibujo, bien cuando se llame al comando `VDU 23, 27, 15`.

Los sprites de hardware se moverán inmediatamente.

### `VDU 23, 27, 14, x; y;`: Mueve el sprite actual x y píxeles

Este comando desplaza la posición actual en pantalla del sprite seleccionado en ese momento el número de píxeles indicado.

Las mismas notas sobre cuándo se actualizarán los sprites en pantalla tras este comando se aplican igual que para el comando `VDU 23, 27, 13` anterior.

### `VDU 23, 27, 15`: Actualizar los sprites en la GPU

Este comando hará que los sprites de software se vuelvan a dibujar en pantalla.

Esto puede ser necesario tras mover un sprite utilizando `VDU 23, 27, 13` o `VDU 23, 27, 14`, ya que los sprites de software no actualizan automáticamente su posición enpantalla hasta que se realice otra operación de dibujo o se llame a este comando.  Ten en cuenta que, si estás moviendo varios sprites, solo necesitas llamar a este comando una vez después de moverlos todos; no es necesario llamarlo después de mover cada sprite, ya que provocaría un gran número de redibujados y podría causar parpadeos.

Si utilizas sprites de hardware, no es necesario llamar a este comando.

### `VDU 23, 27, 16`: Restablecer mapas de bits y sprites

Este comando borrará todas las definiciones de mapas de bits y sprites.  Todos los sprites se desactivarán y se borrarán todos sus fotogramas, y el ID del sprite activo actual se establecerá en cero.  También se borrarán todas las definiciones de mapas de bits, y el mapa de bits activo actual se establecerá en cero (o a `64000` cuando se utilicen identificadores de 16 bits).  Los datos de los mapas de bits almacenados en los buffers relacionados con ellos se mantendrán; simplemente, el buffer ya no estará marcado como mapa de bits, por lo que, si deseas borrar también los buffers, deberás hacerlo por separado.  También se restablecerán todos los usos de los mapas de bits, como la asignación de un carácter a un mapa de bits o el uso de un mapa de bits como cursor del ratón. Este comando también borrará la pantalla.

Cualquier sprite que se hubiera configurado como sprite de hardware se restablecerá como sprite de software, a menos que se haya activado el indicador de prueba para habilitar los sprites de hardware y también se haya activado el indicador de función para utilizar sprites de hardware de forma predeterminada.

### `VDU 23, 27, 17`: Restablecer sprites (solo)

Este comando borrará todas las definiciones de sprites.  Todos los sprites se desactivarán, se borrarán todos sus fotogramas y se establecerá en cero el ID del sprite activo actual.  Al igual que con `VDU 23, 27, 16`, los sprites se restablecerán como sprites de software a menos que se hayan activado las banderas correspondientes.

Este comando no afectará a ninguna definición de mapa de bits.

### `VDU 23, 27, 18, n`: Establecer el modo de pintura GCOL del sprite actual en n **

Este comando establece el modo de pintura del sprite actual.  Consulta la documentación sobre el comando `GCOL` para obtener más información sobre los modos de pintura.  Este comando solo es compatible con sprites de software.

Si utilizas este comando en un sprite que se ha configurado como sprite de hardware, se configurará automáticamente como sprite de software.

Nota: A partir de la versión VDP 2.15.0, los sprites de hardware que utilizan un mapa de bits en formato RGBA2222 pueden admitir el modo de pintura `XOR` (modo 3), que se utiliza para el nuevo cursor de texto basado en sprites de hardware..  No obstante, este comando seguirá configurando el sprite como sprite de software; sin embargo, puedes configurarlo como sprite de hardware utilizando `VDU 23, 27, 19` tras ejecutar este comando, con lo que se conservará el modo de pintura.  Un sprite de hardware configurado para utilizar cualquier otro modo de dibujo, o que esté en formato RGBA8888, se interpretará como si utilizara el modo normal «establecer píxel» (modo 0).

### `VDU 23, 27, 19`: Establece el sprite como sprite de hardware ***

Este comando establece que el sprite seleccionado actualmente se dibuje como un sprite de hardware.  Este comando solo es compatible con VDP 2.12.0 o posterior.

Ten en cuenta que, por el momento, para utilizar sprites de hardware es necesario habilitar la bandera de prueba correspondiente.  Esto se puede hacer mediante `VDU 23, 0, &F8, 2; 1;`.  Hasta que no se active esta bandera, este comando se ignorará.

Los sprites de hardware solo pueden utilizar mapas de bits en formato RGBA8888 o RGBA2222. Si el fotograma actual del sprite no está en uno de esos formatos, el sprite no se dibujará en la pantalla.

Como se ha señalado anteriormente, los sprites de hardware suelen ignorar cualquier modo de pintura que se haya establecido en un sprite.

### `VDU 23, 27, 20`: Establece el sprite como sprite de software ***

Este comando invierte el efecto del comando `VDU 23, 27, 19` y configura el sprite actual para que se dibuje como un sprite de software. Este comando solo es compatible con VDP 2.12.0 o posterior.

### `VDU 23, 27, 21, n`; Sustituye el fotograma actualmente seleccionado del sprite actual por el mapa de bits n ***

Este comando sustituye el fotograma actualmente seleccionado del sprite actual por el mapa de bits con el identificador de 8 bits indicado.  El mapa de bits debe estar ya configurado y disponible para su uso.  Se ignorará cualquier intento de asignar un mapa de bits que aún no se haya definido a un fotograma.  Este comando solo es compatible con VDP 2.12.0 o posterior.

### `VDU 23, 27, &26, n;`: Añade el mapa de bits n como fotograma al sprite actual utilizando un identificador de buffer de 16 bits

Este comando es idéntico a `VDU 23, 27, 6, n`, pero utiliza un identificador de buffer de 16 bits en lugar de un identificador de mapa de bits de 8 bits.

### `VDU 23, 27, &35, n;`: Sustituye el fotograma actualmente seleccionado del sprite actual por el mapa de bits n utilizando un identificador de buffer de 16 bits ***

Este comando sustituye el fotograma actualmente seleccionado del sprite actual por el mapa de bits con el identificador del buffer de 16 bits indicado. El mapa de bits debe estar ya configurado y disponible para su uso. Se ignorará cualquier intento de asignar a un fotograma un mapa de bits que aún no se haya definido.  Este comando solo es compatible con VDP 2.12.0 o versiones posteriores.

 
## Notas sobre los sprites

El sistema de sprites de Agon, hasta la versión 2.11.0 inclusive, implementaba exclusivamente sprites de software.  Estos conllevan algunas limitaciones significativas y consideraciones de rendimiento.  Deben utilizarse con moderación y con precaución.

A partir de la versión 2.12.0 del VDP, este también admitirá sprites de hardware, lo que conlleva un conjunto diferente de limitaciones y consideraciones de uso.

El uso de sprites de software y de hardware puede combinarse para aprovechar las ventajas de cada sistema, de modo que ambos sean visibles en pantalla simultáneamente.

Las siguientes notas tienen por objeto ayudarte a comprender las limitaciones de los sprites de software y las diferencias entre los sprites de software y los de hardware.


### Limitaciones de los sprites de software

Lo mejor es pensar en los sprites de software como «mapas de bits dibujados automáticamente», ya que esa es, en esencia, la forma en que se implementan dentro del VDP.

En los modos de pantalla de buffer único, al realizar una operación de dibujo se ocultan todos los sprites, se lleva a cabo la operación de dibujo y, a continuación, se vuelven a dibujar todos los sprites.  Cuando se dibuja un sprite en pantalla, se realiza una copia del área de la pantalla que cubre y, a continuación, el sprite se dibuja sobre esa área de la pantalla. Cuando se oculta un sprite, el área de la pantalla que cubría se vuelve a copiar en la pantalla.  Esto significa que, si hay muchos sprites activos, se copian grandes cantidades de datos de pantalla.

En los modos de pantalla con buffer único, debido a las ineficiencias en la implementación de los sprites de software, _cualquier_ operación que dibuje algo en la pantalla provocará que _todos_ los sprites se oculten, se realice la operación de dibujo, y, a continuación, se vuelvan a dibujar todos los sprites. (Esto incluye, por ejemplo, el flasheo del cursor de texto.) Los sprites se vuelven a dibujar por orden según su ID al inicio de la pantalla que se está dibujando en el puerto VGA.  Esto significa que, si hay muchos sprites activos, los que aparecen más adelante en la lista se dibujan en el buffer de pantalla más tarde, posiblemente después de que esa parte de la pantalla ya se haya enviado al puerto VGA. Esto, en esencia, es la causa del parpadeo.

Si tienes demasiados sprites de software en pantalla, es posible que observes que algunos parpadean, especialmente si están situados más cerca de la parte superior de la pantalla.  Los sprites siempre se dibujan en orden, por lo que aquellos con ID más bajos parpadearán menos que los que tienen ID más altos.

Una forma de reducir el parpadeo es intentar evitar el uso de sprites cerca de la parte superior de la pantalla.  Esto da más oportunidad de que los sprites se vuelvan a dibujar antes de que la fila que ocupan sea escaneada y enviada por el puerto VGA.

Debido al funcionamiento de los sprites de software, es difícil ofrecer un consejo definitivo sobre cuántos sprites puedes utilizar. El tamaño de los sprites que utilices también será un factor a tener en cuenta. Lo mejor es experimentar y ver qué te funciona mejor.

Los sprites de software también se comportan de forma diferente en los modos de pantalla con doble búfer.  En esos modos, los sprites nunca se «ocultan», sino que se dibujan en pantalla antes de un intercambio de buffer.  Esto significa que tienden a no parpadear, pero hay que tener cuidado para asegurarse de que la pantalla se redibuje correctamente.

En los modos de pantalla con doble buffer, los sprites de software no se ocultan en absoluto, sino que funcionan exactamente como si fueran simples mapas de bits dibujados automáticamente. Esto significa que no parpadearán, pero hay que tener cuidado para asegurarse de que la pantalla se redibuje correctamente.

El rendimiento del emulador Agon difiere significativamente del del hardware real, debido a la forma en que se emula el sistema VDP. Podrás tener más sprites de software en pantalla en el emulador que en el hardware real.

Hasta la versión 2.5.0 de Console8 VDP, inclusive, los sprites que utilizaban mapas de bits capturados de la pantalla no funcionaban correctamente y no se borraban de la pantalla.  Esto se debía a que los mapas de bits se almacenaban en formato «nativo» y el VDP no tenía la capacidad de borrarlos.  Esto se corrigió en la versión 2.6.0 del VDP de Console8, y ahora los mapas de bits capturados de la pantalla se almacenan en formato RGBA2222, por lo que pueden borrarse de la pantalla.

Console8 VDP 2.6.0 también introduce la posibilidad de configurar el modo de pintura GCOL para los sprites de software. Esto permite realizar operaciones de dibujo más sofisticadas con los sprites y conseguir algunos efectos interesantes.

En las versiones del VDP que solo admiten sprites de software, para obtener un rendimiento gráfico totalmente óptimo, suele ser mejor evitar el uso de sprites y utilizar directamente el sistema de mapas de bits.  El uso de un número reducido de sprites puede ser una solución intermedia razonable.

### Limitaciones de los sprites de hardware

Los sprites de hardware son una nueva característica de la versión 2.12.0 del VDP.

A partir de la versión 2.12.0, esta característica todavía se considera experimental, por lo que para utilizar el comando que marca un sprite como «sprite de hardware» es necesario activar un indicador de prueba.  Esto se puede hacer utilizando `VDU 23, 0, &F8, 2; 1;`.

Los sprites de hardware tienen diferentes limitaciones en comparación con los sprites de software, pero también presentan algunas ventajas.

Las principales ventajas de los sprites de hardware son que siempre se muestran con los 64 colores completos, independientemente de la profundidad de color del modo de pantalla en el que te encuentres, y que funcionan como sprites propiamente dichos en modos de pantalla con doble buffer.  Además, los sprites de hardware no parpadean y los cambios que se les apliquen aparecerán inmediatamente en pantalla, sin necesidad de enviar un comando de «actualización de sprites». Aparecen por encima de todos los demás elementos gráficos de la pantalla, incluidos los sprites de software.  Cuando los sprites de hardware se superponen, el sprite con el ID más alto se dibujará encima del sprite con el ID más bajo.

Las limitaciones de los sprites de hardware son que solo se pueden utilizar mapas de bits en formato RGBA8888 o RGBA2222, y no admiten diferentes modos de pintura GCOL: siempre se mostrarán con un estilo de dibujo de «píxel fijo».  También hay limitaciones en cuanto al número de sprites de hardware que se pueden mostrar en pantalla a la vez, y estas limitaciones son complejas y dependen de muchos factores.

Técnicamente, los sprites de hardware funcionan de tal manera que el VDP solo dibuja los sprites durante la generación de la señal VGA.  Dado que no se dibujan en el búfer de fotogramas, esto significa que los sprites de hardware no necesitan ocultarse y redibujarse como ocurre con los sprites de software, por lo que no parpadean.

Las limitaciones exactas sobre el número de sprites de hardware que se pueden mostrar a la vez son complejas y dependen del tamaño de los sprites, su formato de datos, la resolución, la frecuencia y la profundidad de color del modo de pantalla, así como de la posición de los sprites en pantalla.  Las limitaciones se refieren, esencialmente, al número de píxeles que deben dibujarse en una sola línea de barrido de la señal VGA y al tiempo disponible para generar dicha señal. El VDP intentará dibujar todos los sprites de hardware que estén activos, pero si hay demasiados, esto puede llevar demasiado tiempo y provocar problemas en la generación de la señal VGA.  Si hay demasiados píxeles de sprites activos en una fila, la generación de la señal puede fallar, y la señal VGA puede fallar y no mostrarse correctamente. Es posible que se observe una imagen entrecortada o que la pantalla no se muestre en absoluto.

En general, podrás utilizar menos sprites de hardware en una misma línea de barrido en los modos de pantalla de mayor resolución, y más en los modos de menor resolución.  Podrás mostrar más sprites en formato RGBA2222 que en formato RGBA8888.  La profundidad de color del modo de pantalla no influye demasiado en el número de sprites que se pueden mostrar, pero la resolución sí.

A modo de ejemplo, el programa de prueba BASIC `sprites_5.bas` del repositorio `agon-bbc-basic` está escrito para mostrar 32 sprites fantasma, todos ellos de 16x16 píxeles, en formato RGBA8888, y se ejecutan en el modo 8 (64 colores, resolución de 320x240).  Esta demostración suele presentar bastante parpadeo, y algunos de los sprites se vuelven completamente invisibles en la parte superior de la pantalla.  Al convertirla para utilizar sprites de hardware, los 32 fantasmas serán siempre visibles y no parpadearán en absoluto.  Puedes aumentar el número de sprites hasta 64 y seguirán siendo estables.  Incluso si llegas a los 90 sprites, a menudo seguirá siendo estable, aunque es posible que observes algún fallo ocasional en la salida de la pantalla.  Cuanto mayor sea el número de sprites de hardware activos, mayor será la probabilidad de que surjan problemas con la generación de la señal VGA.  Si te pasas, lo cual, según los experimentos, ocurre a partir de unos 140 sprites o más, el VDP puede acabar en un estado en el que sea incapaz de mostrar nada en absoluto, y tendrás que pulsar el botón de reinicio de tu Agon para recuperarlo; de lo contrario, el VDP podría bloquearse.

Por el contrario, al ajustar la misma demo para que se ejecute en cualquiera de los modos 0, 1 o 2 —que son modos de resolución de 640x480 con 16, 4 y 2 colores respectivamente—, el número de sprites que se pueden mostrar en pantalla a la vez se reduce significativamente.  El recuento original de 32 sprites suele provocar bastantes fallos, y aún pueden observarse algunos fallos ocasionales incluso cuando solo se muestran 20 sprites de hardware.

Los sprites más anchos también pueden causar problemas si se utilizan como sprites de hardware.  Las limitaciones exactas dependerán de la resolución del modo de pantalla, pero, en general, es mejor evitar utilizar sprites anchos como sprites de hardware.  Los sprites altos suponen menos problemas, siempre que sean estrechos.

Dado que estas limitaciones son complejas y dependen de muchos factores, el VDP no establece ningún límite explícito en el número de sprites que un usuario puede configurar como sprites de hardware.  Hacerlo supondría una carga adicional para el sistema de salida y restringiría aún más el número de sprites de hardware que se podrían mostrar.  Depende de ti experimentar y ver qué te funciona mejor.


## Cursor del ratón

### `VDU 23, 27, &40, hotX, hotY`: Configurar un nuevo cursor del ratón {#mouse-cursor}

Configura un nuevo cursor del ratón utilizando el mapa de bits seleccionado actualmente, con su posición de zona activa en `hotX`, `hotY`.  El `cursorId` del cursor recién creado será el mismo que el identificador de 16 bits del mapa de bits seleccionado actualmente; por lo tanto, si has [seleccionado un mapa de bits mediante un identificador de 8 bits](#select-bitmap-8bit), entonces el `cursorId` será `64000 + n`, donde `n` es el identificador de 8 bits del mapa de bits.

Una vez configurado un cursor de ratón de esta manera, se puede seleccionar para su visualización utilizando [`VDU 23, 0, &89, 3, bitmapId;`](./System-Commands.md#select-mouse-cursor).

Ten en cuenta que los ID de cursor de ratón del 0 al 18 están reservados para los cursores de ratón del sistema, y no se pueden anular.

A partir de la versión 2.15.0 de VDP, los cursores del ratón se dibujan mediante sprites de hardware.  Esto mejora considerablemente su rendimiento y apariencia, pero implica que solo pueden utilizar mapas de bits en formato RGBA8888 o RGBA2222, por lo que ya no se admiten los mapas de bits mono/máscara.
