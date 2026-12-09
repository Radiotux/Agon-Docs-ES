# Modos de pantalla

El VDP de Agon admite varios modos de pantalla diferentes, que se enumeran a continuación.

Los modos de pantalla se seleccionan mediante `VDU 22, mode`, o en BASIC mediante `MODE mode`.

La lista de modos de pantalla disponibles se revisó y amplió considerablemente en la versión 1.04 del VDP.  La revisión se llevó a cabo principalmente para que los modos de pantalla fueran más compatibles con los estándares VGA y, por lo tanto, con los monitores modernos.  Los modos de pantalla originales siguen estando disponibles, pero ahora se consideran modos heredados.

Cabe señalar que, aunque el sistema de comandos de la pantalla Agon está diseñado para ser compatible con el BBC Micro, los modos de pantalla no lo son. El BBC Micro tiene un conjunto diferente de modos de pantalla, y el VDP de Agon no los admite.

Por defecto, el sistema VDU de Agon utiliza y adopta el sistema de coordenadas «lógicas» del BBC Micro para los gráficos, lo que significa que cada modo de pantalla parece tener una resolución de 1280x1024 para el software, con el origen gráfico en el punto 0,0 situado en la esquina inferior izquierda de la pantalla.  Como resultado, los programas escritos para el BBC Micro suelen poder adaptarse con bastante facilidad.

Este sistema de coordenadas lógicas difiere del del BBC Micro y de los sistemas Acorn posteriores en que todos los sistemas Acorn utilizaban números redondos para el multiplicador entre los sistemas de coordenadas lógicas y físicas.  (Esto significaba que, en los sistemas Acorn posteriores, algunos modos de pantalla utilizaban resoluciones lógicas distintas de 1024x1280, dependiendo de la resolución física del modo.)  En los sistemas Agon, el multiplicador de la resolución vertical casi nunca es un número redondo.

Para sortear las limitaciones del sistema de coordenadas lógicas, es posible configurar el sistema gráfico para que utilice coordenadas físicas en lugar de lógicas.

Existen dos comandos VDU que afectan a los modos de pantalla disponibles y al funcionamiento del sistema de dibujo.

## Comandos VDU

### `VDU 22, mode`

Este comando selecciona un modo de pantalla; dicho modo es un valor de un solo byte y debe ser uno de los que figuran en la lista siguiente.

Los modos de pantalla con números superiores a 128 son de doble búfer, lo que significa que la pantalla se dibuja en un buffer fuera de pantalla y, a continuación, el buffer se copia a la pantalla. Esto evita el parpadeo al dibujar en la pantalla. Los números de los modos de doble búfer equivalen a un modo normal más 128.  Ten en cuenta que, debido a las limitaciones de memoria, no todos los modos de pantalla pueden ser de doble búfer.

Dado que, en un modo de doble búfer, las operaciones de dibujo solo se realizan en el buffer fuera de pantalla, esto significa que la pantalla no se actualizará hasta que se cambie el buffer activo.  Esto significa, por ejemplo, que si se accede a un modo de pantalla con doble buffer en BASIC utilizando `MODE 129`, los comandos que se escriban no serán visibles, ya que la entrada se está escribiendo en el buffer fuera de pantalla.  Los comandos se seguirán procesando, pero solo verás su efecto cuando se cambie el buffer. Los buffers se cambian utilizando `VDU 23, 0, &C3`

En ocasiones, puede que no sea posible cambiar a un modo de pantalla, por ejemplo, porque el VDP ya no dispone de memoria suficiente para admitir dicho modo.  En este caso, el sistema recurrirá al modo actual y, si esto falla, al modo predeterminado, que es el modo 1.  Todos los modos deberían estar siempre disponibles tras un reinicio.

### `VDU 23, 0, &C0, n`

Activa y desactiva el escalado lógico de la pantalla, donde 1 = activado y 0 = desactivado.

Cuando el escalado lógico está desactivado, el sistema gráfico dejará de utilizar el sistema de coordenadas lógicas 1280x1024 y, en su lugar, utilizará coordenadas de píxeles.  El punto de origen de la pantalla en 0,0 pasará a ser la esquina superior izquierda de la pantalla, y el eje Y discurrirá hacia abajo en la pantalla en lugar de hacia arriba.  

Esta función se añadió en la versión 1.03 del VDP.


### `VDU 23, 0, &C1, n`

Activa o desactiva los modos heredados.

Por defecto, los modos de pantalla originales 0-4 no están disponibles y se sustituyen por nuevos modos más compatibles con los monitores modernos.  Para garantizar la compatibilidad con software más antiguo, escrito para sistemas Agon que ejecutan versiones anteriores del firmware del VDP, este comando se puede utilizar para volver a esos modos de pantalla originales (heredados).

Esta función se añadió en la versión 1.04 del VDP


### `VDU 23, 0, &C3`

Intercambia el buffer de pantalla (solo en modos con doble buffer) o espera a la señal VSYNC (en todos los modos).

Este comando intercambiará el buffer de pantalla, si el modo de pantalla actual es de doble búfer, y lo hará en el siguiente VSYNC. Si el modo de pantalla actual no es de doble búfer, este comando esperará a la siguiente señal VSYNC antes de volver. Esto puede utilizarse para sincronizar la pantalla con la frecuencia de refresco vertical del monitor.

Esperar a VSYNC puede resultar útil para garantizar una animación gráfica fluida, ya que evitará el «tearing» de la pantalla.

(En BASIC, al ejecutar un comando `*FX 19` también se esperará a VSYNC, pero no se intercambiará el buffer de pantalla.)

Esta función se añadió en VDP 1.04


## Modos de pantalla

Los modos superiores a 128 tienen doble buffer

### A partir de la versión 1.04 o posterior

| Modo | Horizontal | Vertical | Columnas | Refresco |
|-----:|-----:|-----:|-----:|--------:|
|*** 0 |  640 |  480 |   16 |    60 Hz |
|  * 1 |  640 |  480 |    4 |    60 Hz |
|    2 |  640 |  480 |    2 |    60 Hz |
|    3 |  640 |  240 |   64 |    60 Hz |
|    4 |  640 |  240 |   16 |    60 Hz |
|    5 |  640 |  240 |    4 |    60 Hz |
|    6 |  640 |  240 |    2 |    60 Hz |
| ** 7 |  n/a |  n/a |   16 |    60 Hz |
|    8 |  320 |  240 |   64 |    60 Hz |
|    9 |  320 |  240 |   16 |    60 Hz |
|   10 |  320 |  240 |    4 |    60 Hz |
|   11 |  320 |  240 |    2 |    60 Hz |
|   12 |  320 |  200 |   64 |    70 Hz |
|   13 |  320 |  200 |   16 |    70 Hz |
|   14 |  320 |  200 |    4 |    70 Hz |
|   15 |  320 |  200 |    2 |    70 Hz |
|   16 |  800 |  600 |    4 |    60 Hz |
|   17 |  800 |  600 |    2 |    60 Hz |
|   18 | 1024 |  768 |    2 |    60 Hz |
| § 19 | 1024 |  768 |    4 |    60 Hz |
| § 20 |  512 |  384 |   64 |    60 Hz |
| § 21 |  512 |  384 |   16 |    60 Hz |
| § 22 |  512 |  384 |    4 |    60 Hz |
| § 23 |  512 |  384 |    2 |    60 Hz |
| §§ 24 | 640 |  512 |   16 |    60 Hz |
| §§ 25 | 640 |  512 |    4 |    60 Hz |
| §§ 26 | 640 |  512 |    2 |    60 Hz |
| §§ 27 | 640 |  256 |   64 |    60 Hz |
| §§ 28 | 640 |  256 |   16 |    60 Hz |
| §§ 29 | 640 |  256 |    4 |    60 Hz |
| §§ 30 | 640 |  256 |    2 |    60 Hz |
|  129 |  640 |  480 |    4 |    60 Hz |
|  130 |  640 |  480 |    2 |    60 Hz |
|  132 |  640 |  240 |   16 |    60 Hz |
|  133 |  640 |  240 |    4 |    60 Hz |
|  134 |  640 |  240 |    2 |    60 Hz |
|  136 |  320 |  240 |   64 |    60 Hz |
|  137 |  320 |  240 |   16 |    60 Hz |
|  138 |  320 |  240 |    4 |    60 Hz |
|  139 |  320 |  240 |    2 |    60 Hz |
|  140 |  320 |  200 |   64 |    70 Hz |
|  141 |  320 |  200 |   16 |    70 Hz |
|  142 |  320 |  200 |    4 |    70 Hz |
|  143 |  320 |  200 |    2 |    70 Hz |
| § 145 |  800 |  600 |    2 |    60 Hz |
| § 146 | 1024 |  768 |    2 |    60 Hz |
| § 149 |  512 |  384 |   16 |    60 Hz |
| § 150 |  512 |  384 |    4 |    60 Hz |
| § 151 |  512 |  384 |    2 |    60 Hz |
| §§ 153 | 640 |  512 |    4 |    60 Hz |
| §§ 154 | 640 |  512 |    2 |    60 Hz |
| §§ 156 | 640 |  256 |   16 |    60 Hz |
| §§ 157 | 640 |  256 |    4 |    60 Hz |
| §§ 158 | 640 |  256 |    2 |    60 Hz |

\* El modo 1 es el modo «predeterminado» y es el que utilizará el sistema al iniciarse.  También es el modo al que recurrirá el sistema si no fuera posible cambiar al modo solicitado.

\** El modo 7 es el modo «Teletexto» y, en esencia, funciona de manera muy similar al modo Teletexto del BBC Micro, que también era el modo 7.

\*** A partir de Console8 VDP 2.8.0, el modo 0 es ahora el modo que utilizará el VDP al arrancar. El modo de reserva cuando el modo solicitado no está disponible sigue siendo el modo 1.

§ En Console8 VDP 2.10.0 se añadió la compatibilidad con los modos de pantalla 19-23, 145-146 y 149-151

§§ En Console8 VDP 2.13.0 se añadió compatibilidad con los modos de pantalla 24-30 y 153-158

### Modos heredados (anteriores a la versión 1.04)

| Modo | Horizontal | Vertical | Columnas | Frecuencia de actualización |
|-----:|-----:|-----:|-----:|--------:|
| 0    | 1024 |  768 |    2 | 60 Hz    |
| 1    |  512 |  384 |   16 | 60 Hz    |
| 2    |  320 |  200 |   64 | 75 Hz    |
| 3    |  640 |  480 |   16 | 60 Hz    |
