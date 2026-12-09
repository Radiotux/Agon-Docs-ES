# Ejecutables MOS

Hasta la fecha, los programas ejecutables para la plataforma Agon han utilizado habitualmente la extensión de archivo `.bin`. Sin embargo, en principio, cualquier archivo puede utilizarse como ejecutable.

Básicamente, el proceso para ejecutar cualquier ejecutable es el mismo. Se llevarán a cabo los tres pasos siguientes:

1. Se abrirá el archivo del programa y se cargará en la memoria.
2. A continuación, se comprobará si se trata de un ejecutable válido.
3. Si es válido, se ejecutará el programa.

Los detalles exactos de estos pasos pueden diferir y variar ligeramente en función de la versión de MOS que se utilice, pero, en esencia, estos pasos siguen siendo, en líneas generales, los mismos.

MOS admite básicamente dos tipos diferentes de programas: los [moslets](../MOS.md#moslets) y los programas normales.

Los moslets siempre se compilan para cargarse y ejecutarse en la dirección `0x0B0000`, el inicio del espacio de memoria «moslet» en el [mapa de memoria](../MOS.md#memory-map) de la plataforma Agon, y deben tener un tamaño inferior a 32 kilobytes para caber en ese espacio.

Los programas normales suelen compilarse para cargarse y ejecutarse en la dirección `0x040000`, el inicio del área de memoria denominada «RAM de usuario». Esta es la dirección que MOS utilizará automáticamente al cargar y ejecutar un programa.

MOS 2.3 y versiones posteriores comprobarán además que no se pueda cargar en memoria ningún programa que se solape con el área de memoria del sistema MOS.

## Parámetros pasados a los ejecutables {#parameters}

Cuando se ejecuta un programa, ya sea mediante el comando [`Run`](Star-Commands.md#run) o a través de otro mecanismo, MOS configurará los siguientes registros del procesador antes de que se inicie el programa:

- `A` se establecerá en el valor actual del banco de memoria `MB`
- `DE(U)` la dirección de ejecución
- `HL(U)` el puntero a cualquier parámetro adicional de la línea de comandos

Las notas sobre la pila del procesador se pueden [encontrar aquí](../MOS.md#the-stack).

## El formato de archivo ejecutable de MOS

Para facilitar la comprobación de la validez de los ejecutables, MOS utiliza un formato de archivo ejecutable sencillo.

El formato básico requiere que haya un conector en un desplazamiento de 64 bytes dentro del archivo, tal y como se indica a continuación:

| Desplazamiento | Tamaño | Contenido |
|--------|------|----------|
| 0x40   | 3 bytes | la palabra `MOS` en bytes ASCII |
| 0x43   | 1 byte | versión del conector |
| 0x44   | 1 byte | tipo de ejecutable: `0` = Z80, `1` = ADL |

Se observará que este formato de encabezado es muy sencillo y, en esencia, solo incluye un dato: si el código ejecutable debe ejecutarse en modo Z80 o ADL en el procesador eZ80.  Aquí no hay información sobre dónde debe cargarse el programa en la memoria, por lo que no es posible determinar a partir del conector si un programa es un «moslet», un programa normal o algún otro tipo de archivo de programa.

El byte de versión del conector debe establecerse en `0` para todos los programas escritos para MOS 1 y MOS 2. Hasta la versión MOS 3.0, ambos inclusive, el byte de versión no se comprueba realmente.

### El formato de conector «avanzado» {#advanced-header}

A partir de la versión MOS 3.0 se introduce un formato de conector avanzado que permite incluir información adicional en la cabecera.

Ten en cuenta que este formato de conector es compatible con versiones anteriores del formato original, y los programas que utilicen este nuevo formato de conector seguirán pudiendo ejecutarse en versiones anteriores de MOS.

La razón principal de este nuevo formato es prepararse para [MOS Modules](./Modules.md).  Cuando se introduzca el sistema de módulos de MOS, los ejecutables con una versión de conector de `0` no se considerarán «seguros para módulos», y las llamadas a la API, los comandos y las funciones proporcionadas por los módulos no estarán disponibles para ellos.

Algunas API, comandos y funciones introducidos en MOS 3.0 podrían trasladarse a módulos en el futuro.  Para garantizar que un programa que utilice estas características siga funcionando en el futuro, debe asegurarse de que su programa sea «seguro para módulos» y cuente con un conector adecuado.

Dado que las versiones anteriores de MOS no comprueban realmente la versión del conector, es posible utilizar el nuevo formato de conector en programas existentes que puedan ejecutarse en todas las versiones de MOS.  Por lo tanto, debe tener en cuenta que cualquier información o configuración adicional incluida en el conector será ignorada por las versiones anteriores de MOS.  No debe dar por sentado que incluir dicha información garantiza que se interprete correctamente cuando se ejecute su programa.

El nuevo formato de conector es el siguiente:

| Desplazamiento | Tamaño | Contenido |
|--------|------|----------|
| 0x40   | 3 bytes | la palabra `MOS` en bytes ASCII |
| 0x43   | 1 byte | versión del conector (debe ser `1` para «avanzado») |
| 0x44   | 1 byte | tipo de ejecutable: `0` = Z80, `1` = ADL |
| 0x45   | 1 byte | indicadores |
| 0x46   | 1 byte | copia con los bits invertidos del byte de banderas en el desplazamiento `0x45` |
| 0x47   | 3 bytes | dirección opcional de carga/ejecución (little-endian): utilízala solo si está activado el indicador correspondiente |

El byte de indicadores es un campo de bits. Dado que el byte de versión de la cabecera original no estaba bien documentado y no se comprueba de forma activa en versiones anteriores de MOS, es posible que existan algunos programas que tengan el byte de versión de la cabecera establecido en `1`.  Para evitar posibles falsos positivos, se incluye una copia invertida del byte de banderas que permite verificar dicho byte.

Se definen los siguientes bits:

| Bit | Significado | Descripción |
|-----|---------|-------------|
| 0   | Seguro para módulos | El programa es «seguro para módulos», ya que no utiliza el área de memoria «moslet» (donde se cargan los módulos) |
| 1   | Compatible con módulos | El programa utiliza el área «moslet» de la memoria, pero se pueden cargar módulos en dicha área.  Cuando este bit está activado y es necesario cargar un módulo, MOS guardará el área «moslet» de la memoria en el disco antes de cargar el módulo y ejecutar el comando o la API que lo requiera.  Al regresar del módulo, MOS restaurará el área «moslet» de la memoria desde el disco.  Los programas con este bit activado deben asegurarse de que ninguna de las llamadas a la API que realicen utilice el área «moslet» para los buffers de datos que requieran dichas llamadas. |
| 2   | Eliminar espacios finales de los argumentos | Cuando este bit está activado, se eliminarán los espacios finales de la cadena de argumentos pasada al programa.  Tenga en cuenta que este es el comportamiento predeterminado para los ejecutables con una versión de conector `0`, pero el comportamiento predeterminado para los ejecutables con una versión de conector `1` es no eliminar los espacios finales.  Este bit se proporciona para garantizar la compatibilidad con versiones anteriores de MOS. |
| 3   | El conector incluye la dirección de carga/ejecución | La dirección predeterminada para cargar y ejecutar este ejecutable se establece en el desplazamiento 0x47-49.  En el caso de los ejecutables Z80, se ignorará el byte más significativo (en 0x49) |
| 4-7 | Reservado | Estos bits están reservados para uso futuro y deben establecerse a cero | 

Se puede encontrar más información sobre el significado de «seguro para módulos» y «compatible con módulos» en la documentación de [MOS Modules](./Modules.md)].

Las futuras versiones de este conector podrían incluir soporte para más bits en el byte de banderas, con el fin de indicar que se proporciona información adicional. Cuando se añada soporte para nuevas banderas, a menos que exista una buena razón para hacerlo, la versión del conector no se modificará y seguirá siendo `1`.

Cabe señalar también que, aunque este nuevo formato de conector se ha introducido con el lanzamiento de MOS 3.0, la versión MOS 3.0 no reconoce las nuevas extensiones del conector y las ignorará.  Se incluyen y documentan aquí para que los desarrolladores puedan empezar a utilizarlas en sus programas como preparación para futuras versiones de MOS.

Es probable que la próxima versión de MOS reconozca este nuevo formato de conector y, como mínimo, ofrezca compatibilidad con los bits 2 y 3 del byte de banderas (flags). Cuando se introduzcan los módulos MOS, se admitirán los bits 0 y 1.
