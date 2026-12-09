# VDU 23, 0, &C8: API de gestión de contextos

A partir de la versión 2.8.0 de Console8 VDP, el VDP ahora permite crear y gestionar diferentes contextos gráficos.  Esto te permite cambiar fácilmente entre diferentes configuraciones para dibujar texto y gráficos en el VDP, así como guardar y restaurar estas configuraciones según sea necesario.

Casi todas las configuraciones relacionadas con el sistema de texto y gráficos se almacenan en el contexto.  Entre ellas se incluyen aspectos como las fuentes seleccionadas actualmente para los cursores de texto y gráficos, el comportamiento del cursor de texto, la posición y los ajustes de visualización, el cursor activo (si el contexto se encuentra en modo `VDU 4` o `VDU 5`), el sistema de coordenadas gráficas seleccionado y las últimas posiciones del cursor gráfico, la fuente seleccionada actualmente, las ventanas de visualización, el modo de dibujo GCOL, el mapa de bits seleccionado, etcétera.

Los únicos elementos gráficos que _no_ cambian con el contexto son aquellos que deben considerarse de naturaleza «global».  Esto incluye el contenido de los buffers y los elementos gráficos que hacen uso de ellos, como los mapas de bits y las definiciones de fuentes.  Los sprites también son de naturaleza «global».  Además, los datos relacionados con el modo de pantalla actual y la paleta del sistema son globales en todos los contextos.

Al cambiar el modo de pantalla, se restablecerá el sistema gráfico. Se perderán todos los contextos guardados y se borrará la pila de contextos actual.

## Conceptos relacionados con los contextos

Hay dos conceptos importantes que hay que comprender al trabajar con contextos: concretamente, la idea de una «pila de contextos» y la idea de seleccionar una pila de contextos diferente.

### Pilas de contextos

En cualquier momento puedes optar por guardar el estado actual del sistema gráfico (contexto) en la pila de contextos, o restaurar el último contexto guardado de la pila.

Esto permite guardar de forma sencilla el estado actual del sistema gráfico, realizar cambios temporales y, a continuación, volver al estado anterior.

Se trata de un concepto habitual en las API de programación gráfica. Por ejemplo, en la API de lienzo web de HTML5, puedes guardar el estado actual del lienzo, realizar cambios y, a continuación, restaurar el estado anterior. Del mismo modo, la API Core Graphics de Apple cuenta con este mismo concepto.

Siempre tendrás un contexto activo y una pila de contextos.

### Selección de una pila de contextos diferente

La API de gestión de contextos también ofrece una forma de seleccionar pilas de contextos completamente diferentes.

Esto puede resultar útil si deseas disponer de conjuntos de ajustes totalmente distintos para diferentes áreas de tu programa, o para dibujar diferentes partes de la pantalla.

A partir de la versión 2.12.0 de VDP, la pila de contextos predeterminada es la de ID de contexto 0.  Al cambiar el modo de pantalla, el ID de la pila de contextos seleccionada actualmente se restablecerá a 0.  En versiones anteriores no existía una pila predeterminada, lo que resultaba confuso.

## La API

La API para gestionar contextos es relativamente sencilla y consta de los siguientes comandos:

### `VDU 23, 0, &C8, 0, contextId`: Seleccionar pila de contextos

Este comando seleccionará una pila de contextos diferente para su uso.

Si no existe ninguna pila de contextos con el `contextId` indicado, se creará una copia de la pila de contextos actual y se guardará con ese ID, y se seleccionará la nueva pila de contextos.

Si deseas que el nuevo ID de contexto tenga una pila vacía, debes borrar posteriormente la pila con el comando «clear stack».

Una vez que hayas seleccionado una pila de contexto por su ID, todos los cambios posteriores en tu pila de contexto se guardarán con ese ID.

### `VDU 23, 0, &C8, 1, contextId`: Eliminar pila de contexto

Este comando eliminará la pila de contexto con el `contextId` indicado.

Ten en cuenta que eliminar una pila del almacén no afectará a la pila de contexto actual ni al contexto actual.

A partir de la versión VDP 2.12.0, no se puede eliminar la pila de contexto seleccionada actualmente.  Intentar hacerlo no tendrá ningún efecto.  Esto garantiza que siempre haya al menos una pila de contexto disponible.

### `VDU 23, 0, &C8, 2, flags`: Restablecer

Este comando restablecerá el contexto actual.  Acepta un campo de bits de banderas para especificar qué aspectos de la configuración deben restablecerse.  Si se envía un valor de banderas de `0`, se llevará a cabo el mismo tipo de restablecimiento del contexto que se produce al cambiar el modo de pantalla.

Se admiten las siguientes banderas:

| Bit | Descripción |
| --- | ----------- |
| 0   | Restablecer opciones de dibujo de gráficos |
| 1   | Restablecer la configuración de posicionamiento de gráficos, incluyendo la ventana gráfica y el sistema de coordenadas |
| 2   | Restablecer las opciones de dibujo de texto |
| 3   | Restablecer la configuración visual del cursor de texto, incluida la ventana de visualización de texto |
| 4   | Restablecer el comportamiento del cursor de texto |
| 5   | Restablecer las fuentes seleccionadas actualmente |
| 6   | Restablecer las correspondencias entre caracteres y mapas de bits |
| 7   | Reservado para uso futuro |

Se trata de opciones de restablecimiento generales, que restablecen todos los ajustes de la categoría indicada a sus valores predeterminados.  Existe un control más detallado para restablecer ajustes individuales mediante otros comandos VDU.

Cuando todas las banderas se establecen en `0`, este comando realiza un restablecimiento equivalente a cambiar el modo de pantalla.  El comportamiento del cursor de texto y las asignaciones de caracteres a mapas de bits permanecerán sin cambios, al igual que el sistema de posicionamiento seleccionado.

### `VDU 23, 0, &C8, 3`: Guardar contexto

Este comando guardará una copia del estado actual del estilo gráfico en la pila de contextos, de modo que más tarde puedas revertir cualquier cambio que realices en él mediante una «restauración».

### `VDU 23, 0, &C8, 4`: Restaurar contexto

Este comando restaurará el último contexto guardado de la pila de contextos.

Si no hay contextos guardados en la pila (stack), este comando no realizará ninguna acción.

### `VDU 23, 0, &C8, 5, contextId`: Guardar y seleccionar una copia de un contexto

Guarda el contexto actual en la pila de contextos. Si hay una pila de contextos guardada con el `contextId` indicado, se creará y activará una copia del contexto más reciente en ese `contextId`, sustituyendo al contexto actual.

Si no hay ninguna pila de contextos con el `contextId` indicado, se guardará una copia del contexto actual en la pila (stack) y te quedarás con el contexto actual.

Esto significa que, en ambos casos, el contexto anterior a la ejecución de este comando se guarda en la pila (stack), y para volver a él debes ejecutar el comando «restore context».

Ten en cuenta que esto _no_ modifica la pila (stack) de contextos activa actual, por lo que el ID del contexto activo seguirá siendo el mismo.

### `VDU 23, 0, &C8, 6`: Restaurar todo

Este comando equivale a llamar a «restore» repetidamente hasta que no queden más contextos guardados en la pila (stack).  Vuelve al primer contexto guardado en la pila (stack) actual.

### `VDU 23, 0, &C8, 7`: Borrar pila

Este comando borrará todos los contextos guardados de la pila de contextos actual.  Te quedará el contexto actual aún activo, pero sin historial al que «restaurar».

