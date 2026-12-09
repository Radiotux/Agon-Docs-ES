# Motor de mosaicos

El motor de mosaicos es un conjunto de rutinas del VDP que permite cargar datos gráficos de mosaicos en un «banco de mosaicos» y definir un «mapa de mosaicos» que el Agon puede mostrar como una «capa de mosaicos». Se proporcionan comandos que permiten desplazar el mapa de mosaicos horizontal y/o verticalmente píxel a píxel, controlados por cualquier lenguaje de Agon que admita la interfaz VDU.

Se accede al motor de mosaicos a través de los comandos ```VDU 23,0,&C2``` (también conocido como ```VDU 23,0,194```). Aunque no todos los comandos VDU que comienzan con esta secuencia se utilizan actualmente, muchos están definidos y reservados para futuras mejoras.

> Nota: La funcionalidad del motor de mosaicos se habilita actualmente mediante el uso de un indicador de características. Para habilitar el motor de mosaicos, ejecuta ```VDU 23,0,248,768;0;``` al inicio de tu código.

## Coordenadas de dibujo

Dado que el motor de mosaicos utiliza mosaicos de caracteres de 8x8, se ha adoptado el sistema de coordenadas de texto de Acorn para especificar la posición de un mosaico en pantalla, con (0,0) en la esquina superior izquierda de la pantalla. Sin embargo, dado que esto se limita a bloques de ocho píxeles, el motor de mosaicos puede aceptar además un parámetro de desplazamiento X e Y para proporcionar un posicionamiento por píxel dentro del bloque especificado.


## Comandos del banco de mosaicos

El banco de mosaicos es un bloque de memoria del VDP que puede almacenar hasta 255 mosaicos de caracteres de 8x8 en formato RGBA2222.

### Inicializar/Restablecer el banco de mosaicos

```VDU 23, 0, &C2, 0, <tilebank>, 0, 0, 0```

Este comando inicializará o restablecerá (borrará) el banco de mosaicos. Debe ejecutarse antes de intentar cargar cualquier mosaico.

A partir de la versión 2.15.0 del VDP, se admiten cuatro bancos de mosaicos (0-3), cada uno con capacidad para 255 mosaicos. Esto permite cargar hasta 1020 mosaicos únicos en el VDP.

### Cargar un mosaico en el banco

```VDU 23, 0, &C2, 1, <tilebank>, <tileid>, b1, b2 ... b64```

Este comando cargará 64 bytes de datos en el identificador de mosaico especificado.

A partir de la versión 2.15.0 del VDP, los valores válidos para ```tilebank``` son del 0 al 3.

Los valores válidos para ```tileid``` son del 1 al 255. No cargues ningún dato en el identificador de mosaico 0 (en ninguno de los bancos de mosaicos), ya que tiene una finalidad especial y no se dibujará.

#### Formato de los mosaicos

Los mosaicos son caracteres de 8x8 píxeles definidos mediante el formato RGBA2222, en el que cada píxel ocupa un byte de memoria. Debido a limitaciones de hardware, el Agon Light puede mostrar un máximo de 64 colores.

El formato real del píxel RGBA2222 es AABBGGRR, donde cada byte tiene dos bits para cada canal:

- A = Alfa (transparencia)
- B = Azul
- G = Verde
- R = Rojo

Para los colores rojo, verde y azul, hay dos bits por canal, lo que permite cuatro tonos (valores 00, 01, 10, 11) por canal y un total de 64 colores disponibles en el Agon.

Aunque hay dos bits para el canal alfa, en el Agon solo se han implementado dos estados de transparencia:

- Si AA = 11, el píxel es opaco
- Si AA = 10, el píxel es opaco
- Si AA = 01, el píxel es opaco
- Si AA = 00, el píxel es transparente

El motor de mosaicos requiere que los píxeles RGBA2222 opacos tengan los bits del canal alfa establecidos en 11, seguidos de los valores de color en orden BBGGRR. Los píxeles transparentes deben tener los bits del canal alfa establecidos en 00 y los valores de color RGB de todos los demás canales establecidos en 00.

A continuación se muestra la posición de cada byte en el mosaico (en hexadecimal), de arriba a abajo y de izquierda a derecha en filas:

```
00 01 02 03 04 05 06 07
08 09 0A 0B 0C 0D 0E 0F
10 11 12 13 14 15 16 17
18 19 1A 1B 1C 1D 1E 1F
20 21 22 23 24 25 26 27
28 29 2A 2B 2C 2D 2E 2F
30 31 32 33 34 35 36 37
38 39 3A 3B 3C 3D 3E 3F
```


### Dibujar un mosaico del banco de mosaicos

```VDU 23, 0, &C2, 6, <tilebank>, <tileid>, 0, <xpos>, <ypos>, <xoffset>, <yoffset>, <attribute>```

Este comando permite dibujar un único mosaico en pantalla.

### Borrar/liberar el banco de mosaicos

```VDU 23, 0, &C2, 7, <tilebank>```

Este comando borrará el banco de mosaicos (si está asignado) y liberará la memoria previamente asignada en el ESP32.

## Comandos del mapa de mosaicos

El mapa de mosaicos es una matriz que contiene un identificador de mosaico de un byte y un byte de atributo asociado.

### Identificador de mosaico

El ```<tileid>``` hace referencia al mosaico especificado en el banco de mosaicos. Son válidos los valores comprendidos entre 0 y 255. Si se establece un ```<tileid>``` en 0, el mosaico no se dibuja y los píxeles de fondo existentes no se modifican.

### Atributo del mosaico

El byte ```<attribute>``` proporciona instrucciones adicionales sobre cómo mostrar el mosaico. El byte de atributo se configura de la siguiente manera:

| Bit | Descripción |
|-----|---------------------------------|
| 7   | Reservado: debe establecerse en 0   |
| 6   | Reservado: debe establecerse en 0   |
| 5   | Reservado: debe establecerse en 0   |
| 4   | Reservado: debe establecerse en 0   |
| 3   | Banco de mosaicos |
| 2   | Banco de mosaicos |
| 1   | Inversión Y:  0 = sin inversión, 1 = inversión  |
| 0   | Invertir X:  0 = Sin inversión, 1 = Invertir  |

Si ```<tileid>``` se establece en 0, el byte de atributos también debe establecerse en 0 para garantizar que el mosaico no se dibuje.

A partir de la versión 2.15.0 del VDP, los bits 2 y 3 del byte de atributos pueden utilizarse para especificar uno de los cuatro bancos de mosaicos.

### Inicializar/Restablecer el mapa de mosaicos

```VDU 23, 0, &C2, 16, 0, <tilemapsize>, 0, 0```

Este comando se utiliza para inicializar el mapa de mosaicos en el VDP. El tamaño del mapa de mosaicos se puede configurar con las siguientes opciones permitidas para ```<tilemapsize>```:

| Modo del mapa de mosaicos   | Tamaño del mapa de mosaicos |
|-----------------|---------------|
| 0 | 32x32 |
| 1 | 32x64 |
| 2 | 32x128 |
| 3 | 64x32 |
| 4 | 64x64 |
| 5 | 64x128 |
| 6 | 128x32 |
| 7 | 128x64 |
| 8 | 128x128 |

### Establecer propiedades de los mosaicos

```VDU 23, 0, &C2, 17, 0, <xpos>, <ypos>, <tileid>, <attribute>```

Este comando escribe los bytes ```<tileid>``` y ```<attribute>``` en la posición X/Y especificada del mapa de mosaicos.


### Eliminar/liberar el mapa de mosaicos

```VDU 23, 0, &C2, 23, 0```

Este comando elimina y libera la memoria asignada al mapa de mosaicos.


## Comandos de la capa de mosaicos

La capa de mosaicos es la ventana de visualización en la que se muestra el mapa de mosaicos. 


### Inicializar/restablecer la capa de mosaicos

```VDU 23, 0, &C2, 24, 0, <tilelayersize>, 0, 0```

Este comando inicializa o restablece la capa de mosaicos. Debe configurarse para que coincida con el tamaño del modo de pantalla requerido (este comportamiento no es obligatorio, pero la visualización puede resultar extraña si la capa solo ocupa una parte de la pantalla).


| Modo de la capa de mosaicos | Tamaño de la capa de mosaicos | Notas |
|-----------------|-----------------|-------------------|
| 0 | 80x60 | Para modos de 640x480 |
| 1 | 80x30 | Para modos de 640x240 |
| 2 | 40x30 | Para modos de 320x240 |
| 3 | 40x25 | Para modos de 320x200 |



## Establecer los parámetros de desplazamiento de la capa de mosaicos

```VDU 23, 0, &C2, 26, 0, <xpos>, <ypos>, <xoffset>, <yoffset>```

Este comando especifica las posiciones X e Y en el mapa de mosaicos desde las que comenzar a dibujar la capa. Los valores válidos para ```<xpos>``` y ```<ypos>``` dependen del modo del mapa de mosaicos. Los parámetros ```<xoffset>``` y ```<yoffset>``` pueden tomar un valor entre 0 y 7 y se utilizan para el desplazamiento por píxel del mapa de mosaicos.

Por ejemplo, un valor de ```<xpos>``` igual a 10 hará que la capa se empiece a dibujar a partir de la columna 10 del mapa de mosaicos. Un valor de ```<xoffset>``` igual a 4 haría que el dibujo comenzara a partir del cuarto píxel de la columna 10. Esto tiene el efecto de «desplazar» la imagen de derecha a izquierda.

## Actualizar capa de mosaicos

```VDU 23, 0, &C2, 28, 0```

Este comando hará que el motor de mosaicos actualice internamente la capa de mosaicos en función de los parámetros de desplazamiento, pero no dibujará nada en la pantalla.

Si el motor de mosaicos llega al final del mapa de mosaicos antes de completar la capa de mosaicos, la visualización se reanudará desde el principio del mapa de mosaicos.

## Dibujar capa de mosaicos

```VDU 23, 0, &C2, 29, 0```

Este comando hace que el motor de mosaicos dibuje la capa de mosaicos en el buffer de visualización. Dibujará lo que haya actualmente en el buffer de la capa.

Este comando resulta útil para dibujar un fondo estático en la pantalla, ya que no es necesario calcular el contenido de la capa.


## Actualizar y dibujar la capa de mosaicos

```VDU 23, 0, &C2, 30, 0```

Este comando hace que el motor de mosaicos actualice y dibuje la capa de mosaicos en el buffer de visualización. Es una combinación de los dos comandos anteriores que se puede ejecutar con un solo comando.
