# Módulos de MOS

A partir de la versión 3.0, MOS no cuenta con un sistema de módulos. Sin embargo, es muy probable que se introduzca uno en el futuro, seguramente en la versión 3.1 o 3.2 de MOS.

A medida que añadimos nuevas funciones a MOS, su tamaño va aumentando y nos estamos quedando rápidamente sin espacio en la memoria flash de la CPU eZ80, donde se almacena MOS.  Por lo tanto, tenemos dos opciones: dejar de añadir nuevas funciones o encontrar una forma de incorporar esas nuevas funciones sin ocupar más espacio en la memoria flash.

«Dejar de añadir nuevas funciones» no sería una opción muy popular, ya que tenemos muchas ideas de nuevas funciones que nos gustaría añadir a MOS.  Una posibilidad es trabajar muy duro para reducir el tamaño de MOS, pero eso también tendría sus límites.

Una solución mejor es permitir que algunas partes de MOS se carguen y descarguen desde la tarjeta SD en tiempo de ejecución.  Un sistema de módulos.

!!! nota

 Es posible que algunos de los nuevos comandos y API añadidos en MOS 3.0 se trasladen a módulos en el futuro.  Para garantizar que un programa que utilice estas funciones funcione en el futuro, deberás asegurarte de que tu programa sea «seguro para módulos» y de que cuente con un [encabezado adecuado](./Executables.md#advanced-header).

El sistema de módulos de MOS aún se encuentra en fase de diseño y desarrollo, por lo que aún no se han concretado los detalles exactos de su funcionamiento.  No obstante, es probable que se cumplan los siguientes puntos.

## «Core MOS»

«Core MOS» será la parte de MOS que estará siempre presente y que no se podrá descargar.  Aún se están definiendo los detalles exactos de lo que se incluirá en «Core MOS», pero, para garantizar la compatibilidad con los programas existentes escritos para MOS 1 y MOS 2, todos los comandos «star» y las API presentes hasta la versión MOS 2.3, incluida esta, se incluirán en «Core MOS».

Algunas de las nuevas funciones añadidas en MOS 3.0 también se incluirán en el «MOS básico», pero no todas.  Por ejemplo, la funcionalidad subyacente que da soporte a [Variables del sistema](./System-Variables.md) deberá estar presente en «Core MOS», aunque quizá no sea necesario incluir todos los comandos «*» y las API utilizados para gestionarlas. Es posible que algunos de ellos se trasladen a un módulo.

A medida que añadamos nuevas funciones a MOS, tendremos que considerar cuidadosamente qué funciones deben formar parte de «Core MOS» y, por lo tanto, estar siempre presentes, y cuáles pueden implementarse en módulos.

## Qué pueden contener los módulos de MOS

Es muy probable que los módulos de MOS puedan incluir implementaciones de llamadas a la API, comandos «star», así como funciones en C. Es probable que el diseño de los módulos utilice un formato extensible que permita su ampliación futura, lo que nos permitirá añadir nuevos tipos de funcionalidades a los módulos en el futuro.

## Cómo es probable que funcionen los módulos

Es casi seguro que los módulos de MOS se cargarán en el área de memoria denominada [moslet](../MOS.md#memory-map).  Esta zona de memoria se define como la RAM comprendida entre las direcciones `0xB0000` y `0xB7FFF`, con un tamaño de 32 kilobytes, lo que, por lo tanto, constituirá el límite de tamaño de los módulos.

Al intentar utilizar un comando «star» o una llamada a la API implementada en un módulo, MOS se encargará de cargar el módulo en la memoria según sea necesario.  (Este será un comportamiento bastante sofisticado, de modo que permita llamar a funciones de un módulo presentes en otro módulo, y así sucesivamente.)

Sin embargo, la realidad de la plataforma Agon es que el acceso a la RAM desde la CPU eZ80 no está restringido, ni puede estarlo. Por lo tanto, un programa podría utilizar el área de memoria «moslet» si así lo decidiera.

Por lo tanto, es posible que los programas existentes estén utilizando el área «moslet» de la memoria.  Por lo tanto, podrían surgir problemas si se carga un módulo allí, ya que el código o los datos del programa podrían sobrescribirse, provocando que se cuelgue o se comporte de forma inesperada.

La solución a esto será que los programas sean «seguros para módulos».

Con MOS 3.0 se ha introducido un nuevo formato de [encabezado de ejecutable avanzado](./Executables.md#advanced-header) para permitir que los programas indiquen a MOS si son «seguros para módulos» o «compatibles con módulos».

## Programas «seguros para módulos»

Un programa es «seguro para módulos» si no utiliza el área moslet de la memoria.

Esto significa que el programa puede utilizar con total seguridad todas y cada una de las funciones que ofrecen los módulos, y no se verá afectado por la carga de un módulo en la RAM.

## Programas «compatibles con módulos»

Un programa «compatible con módulos» es aquel que utiliza el área «moslet» de la memoria, pero lo hace de forma compatible con los módulos.

Cuando MOS detecta un programa marcado como «compatible con módulos» y este intenta utilizar una función implementada en un módulo, guardará el contenido del área «moslet» de la memoria en el disco antes de cargar el módulo. Cuando el módulo haya terminado de ejecutarse, MOS restaurará el contenido del área «moslet» de la memoria desde el disco.

Un programa «compatible con módulos» debe asegurarse de que ninguna de las llamadas a la API que realice utilice el área de memoria «moslet» para buffers de datos.  Lo ideal sería que las llamadas a la API implementadas en módulos detectaran cuando se les proporciona un buffer que se solapa con el área «moslet» y devolvieran un error, pero esto no se puede garantizar.

Para un programa «compatible con módulos», será seguro utilizar las API de «Core MOS» para que se le pasen buffers que se solapen con el área de memoria de los moslets.

## Uso de módulos desde moslets

Dado que los moslets están diseñados para cargarse en la misma zona de memoria que los módulos, no es posible utilizar las funciones que ofrecen los módulos desde los moslets, y es poco probable que esto sea posible en el futuro.

No obstante, cabe señalar que el objetivo de los moslets era, esencialmente, proporcionar una forma de añadir nuevos comandos «*» a MOS.  Dado que los módulos ofrecen una forma diferente de añadir nuevos comandos «star» a MOS, podría decirse que no es necesario añadir compatibilidad para utilizar módulos desde moslets.

Lamentablemente, esto significa que si hoy escribes un moslet que utiliza una API de MOS 3.0 y que posteriormente se traslada a un módulo, no podrá ejecutarse en futuras versiones de MOS.  Las llamadas a esa API fallarán con un error que indicará que la API no está disponible.  Probablemente tendrás que reescribir tu moslet para convertirlo en un módulo que proporcione un comando «*».

## El futuro de los módulos

Es probable que los detalles exactos del sistema de módulos cambien y evolucionen a medida que se desarrolle el sistema.

Algunas posibilidades para el futuro incluyen:

* Módulos «controladores»
    * Una de las ideas más antiguas que tuvimos para un módulo MOS fue la de un «módulo de joystick».  El concepto consistía en definir un conjunto estándar de API de joystick, pero cargar un módulo controlador específico para la interfaz de joystick que se estuviera utilizando y que implementara dichas API. Aunque la comunidad de Agon se ha decantado _en su mayor parte_ por el sistema de interfaz de joystick utilizado por la Agon Console8, existen otras interfaces.
    * Se podrían considerar otros tipos de módulos «controladores»
* Módulos de E/S
    * Un concepto que se está barajando para una futura versión de MOS es la «E/S unificada», que permitiría realizar muchos tipos diferentes de operaciones de E/S de forma coherente
    * Un módulo de E/S podría contener datos que identifiquen para qué identificador de «flujo» implementa conexiones, e implementar un conjunto de funciones para dar soporte a ese flujo
* Módulos definidos o proporcionados por el usuario
    * En principio, los usuarios deberían poder crear sus propios módulos para ampliar MOS
    * Estos podrían añadir nuevos comandos «star», API o funciones en C, o cualquier otra funcionalidad que admita el sistema de módulos
    * En el caso de las API, es posible que necesitemos un sistema de registro para garantizar que un mismo número de API no tenga múltiples implementaciones diferentes e incompatibles o conflictivas
* Módulos sin código
    * Si los módulos se implementan en un formato extensible, esto podría permitir que se utilizaran para almacenar otros elementos, como archivos de datos, mapas de bits u otros recursos
* Módulos en el espacio de usuario
    * Podría ser posible permitir que los programas utilicen el sistema de módulos para cargar y descargar módulos en su propio espacio de direcciones, en lugar de en el área moslet de la memoria
    * Mediante el uso de módulos en el espacio de usuario, un programa podría, en teoría, cargar y descargar varios módulos simultáneamente, y utilizarlos para ampliar la funcionalidad del programa
    * El uso de módulos que no sean de código podría resultar útil en este caso; por ejemplo, un juego podría utilizar módulos para datos de niveles u otros recursos

## Más información

En el momento de redactar este documento, aún se están definiendo todos los detalles del sistema de módulos MOS. Si deseas obtener más información y ver cómo evolucionan estas ideas, puedes consultar la [tema correspondiente en GitHub](https://github.com/AgonPlatform/agon-mos/issues/2).

