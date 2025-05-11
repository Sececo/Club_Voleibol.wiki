## **Actor Principal:** 

* Sistema (invocado por un Caso de Uso Padre que es iniciado por un Usuario del Sistema con permisos de edición).

## **Precondiciones:**

* Un Caso de Uso Padre ha solicitado la modificación de información existente en la base de datos.  
* El identificador del registro a modificar ha sido proporcionado por el Caso de Uso Padre.  
* Los nuevos datos (o los datos modificados) para el registro han sido proporcionados por el Caso de Uso Padre.  
* Los datos modificados han sido validados por un componente de validación genérico (CU12 Validar Datos a Insertar).  
* El sistema tiene acceso a la base de datos con permisos de actualización/escritura.

## **Poscondiciones:**

* **Éxito:** La información del registro especificado es actualizada en la base de datos con los nuevos datos.  
* **Fallo:** La información no se actualiza porque el registro no existe, los datos son inválidos (si la validación es parte de este CU o falla una validación final), o por un error durante la operación. Se devuelve un indicador de fallo al Caso de Uso Padre.

## **Flujo de Eventos Principal (Edición Exitosa):**

| Sistema |
| :---- |
| Recibe la solicitud de edición, el identificador del registro y los nuevos datos del Caso de Uso Padre. |
| Verifica si el registro a modificar existe en la base de datos utilizando el identificador proporcionado. |
| Construye la sentencia de actualización para la base de datos. |
| Ejecuta la operación de actualización en la base de datos sobre el registro identificado. |
| Si la operación es exitosa, devuelve un indicador de éxito al Caso de Uso Padre. |

## **Flujo de Eventos Alternativo (Fallo en la Edición):**

| Sistema |
| :---- |
| 2.x. Si el registro a modificar no se encuentra en la base de datos: Devuelve un indicador de "registro no encontrado" al Caso de Uso Padre.     |
| 3.x. Si las validaciones (paso 3\) fallan: Devuelve un indicador de fallo y los detalles de los errores de validación al Caso de Uso Padre.     |
| 5.x. Si ocurre un error durante la operación de actualización en la base de datos (ej. violación de restricciones, error de conexión): Registra el error. Devuelve un indicador de fallo y, opcionalmente, detalles del error al Caso de Uso Padre. |

## **Casos de Excepción:**

* Identificador del registro no proporcionado, mal formado o inválido.  
* Nuevos datos incompletos o mal formados (si la validación es laxa o externa y falla aquí).  
* Error de conexión o indisponibilidad de la base de datos.  
* Problemas de concurrencia (ej. otro usuario modificó el registro mientras tanto, se maneja el versionado o bloqueo optimista/pesimista).  
* Violación de restricciones de la base de datos durante la actualización.

## **Reglas de Negocio (Ejemplos Genéricos):**

* Ciertos campos pueden no ser editables después de la creación inicial.  
* La edición de ciertos campos puede requerir permisos especiales adicionales.  
* Se pueden mantener historiales de cambios (auditoría) para los registros editados.  
* Validaciones para asegurar que los cambios no violen la integridad de los datos o reglas de negocio complejas.

## **Datos Devueltos (al Caso de Uso Padre):**

* Indicador de estado de la operación (éxito, fallo, no encontrado).  
* Mensajes de error o de validación (si aplica).  
* Opcionalmente, el registro actualizado (aunque el Caso de Uso Padre podría ya tener los datos actualizados que envió).

## **Uso Reutilizado en:**

* Este caso de uso está diseñado para ser **INCLUIDO** (INCLUDE) por cualquier caso de uso que requiera modificar datos existentes en la base de datos (ej. "Actualizar Información de Deportista" que podría ser una evolución del CU01, "Modificar Configuración del Sistema", "Editar Detalles de un Pedido").

