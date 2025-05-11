## **Actor Principal:** 

* Sistema (invocado por un Caso de Uso Padre que es iniciado por un Usuario del Sistema con permisos de eliminación).

## **Precondiciones:**

* Un Caso de Uso Padre ha solicitado la eliminación de información específica.  
* El identificador del registro o la información a eliminar ha sido proporcionado por el Caso de Uso Padre.  
* El Caso de Uso Padre (o el usuario a través de él) ha confirmado la intención de eliminar, si se requiere una confirmación explícita.  
* El sistema tiene acceso a la base de datos con permisos de eliminación.

## **Poscondiciones:**

* **Éxito:** La información especificada es eliminada de la base de datos (o marcada como inactiva, según la estrategia de eliminación).  
* **Fallo:** La información no se elimina debido a que no existe, por restricciones de integridad, o por un error. Se devuelve un indicador de fallo al Caso de Uso Padre.

## **Flujo de Eventos Principal (Eliminación Exitosa):**

| Sistema |
| :---- |
| Recibe la solicitud de eliminación y el identificador del registro del Caso de Uso Padre. |
| Verifica si el registro existe y puede ser eliminado (ej. comprobando dependencias o reglas de negocio). |
| Ejecuta la operación de eliminación (o actualización de estado a "inactivo") en la base de datos. |
| Si la operación es exitosa, devuelve un indicador de éxito al Caso de Uso Padre. |

## **Flujo de Eventos Alternativo (Fallo en la Eliminación):**

| Sistema |
| :---- |
| 2.x. Si el registro no existe: Devuelve un indicador de "no encontrado" al Caso de Uso Padre.    |
| 2.y. Si el registro no puede ser eliminado debido a reglas de negocio o restricciones de integridad: Devuelve un indicador de fallo y el motivo (ej. "dependencias existentes") al Caso de Uso Padre.      |
| 3.x. Si ocurre un error durante la operación en la base de datos: Registra el error. Devuelve un indicador de fallo y, opcionalmente, detalles del error al Caso de Uso Padre.   |

## **Casos de Excepción:**

* Identificador del registro no proporcionado o mal formado.  
* Error de conexión o indisponibilidad de la base de datos.  
* Violación de restricciones de integridad referencial al intentar eliminar.

## **Reglas de Negocio (Ejemplos Genéricos):**

* La eliminación puede ser lógica (marcar un registro como inactivo) en lugar de física.  
* Pueden existir reglas que impidan la eliminación de registros con ciertas dependencias activas.  
* Se pueden registrar auditorías de las operaciones de eliminación.

## **Datos Devueltos (al Caso de Uso Padre):**

* Indicador de estado de la operación (éxito, fallo, no encontrado, no permitido).  
* Mensajes de error o informativos (si aplica).

## **Uso Reutilizado en:**

* Este caso de uso está diseñado para ser **INCLUIDO** (INCLUDE) por cualquier caso de uso que requiera eliminar datos de la base de datos (ej. "Cancelar Pedido", "Dar de Baja Usuario").