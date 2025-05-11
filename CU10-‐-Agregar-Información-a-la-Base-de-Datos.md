## **Actor Principal:**
* Sistema (invocado por un Caso de Uso Padre que es iniciado por un Usuario del Sistema).

## **Precondiciones:**

* Un Caso de Uso Padre ha solicitado agregar nueva información a la base de datos.  
* Los datos a agregar han sido proporcionados por el Caso de Uso Padre.  
* Los datos deben haber sido validados exitosamente por (CU12 \-Validar datos  a Insertar)  
* El sistema tiene acceso a la base de datos con permisos de escritura.

## **Poscondiciones:**

* **Éxito:** La nueva información es registrada exitosamente en la base de datos. Se puede devolver el identificador del nuevo registro.  
* **Fallo:** La información no se agrega debido a datos inválidos (si la validación es parte de este CU), violación de restricciones, o errores de base de datos. Se devuelve un indicador de fallo.

## **Flujo de Eventos Principal (Agregación Exitosa):**

| Sistema |
| :---- |
| Recibe la solicitud de inserción y los datos del nuevo registro del Caso de Uso Padre. |
| Construye la sentencia de inserción para la base de datos. |
| Ejecuta la operación de inserción en la base de datos. |
| Si la operación es exitosa:  Opcionalmente, recupera el identificador del nuevo registro (ej. ID autogenerado). Devuelve un indicador de éxito y, opcionalmente, el ID del nuevo registro al Caso de Uso Padre.    |

## **Flujo de Eventos Alternativo (Fallo en la Agregación):**

| Sistema |
| :---- |
| 2.x. Si las validaciones (paso 2\) fallan: Devuelve un indicador de fallo y los detalles de los errores de validación al Caso de Uso Padre.    |
| 4.x. Si ocurre un error durante la operación en la base de datos (ej. violación de clave única, error de conexión): Registra el error. Devuelve un indicador de fallo y, opcionalmente, detalles del error al Caso de Uso Padre.     |

## **Casos de Excepción:**

* Datos de entrada incompletos o mal formados (si la validación es laxa o externa).  
* Error de conexión o indisponibilidad de la base de datos.  
* Violación de restricciones de la base de datos (claves únicas, claves foráneas, etc.).

## **Reglas de Negocio:**

* Valores por defecto pueden ser aplicados a campos no proporcionados.  
* Se pueden disparar triggers en la base de datos como resultado de la inserción.  
* Reglas de unicidad para ciertos campos o combinaciones de campos.

## **Datos Devueltos (al Caso de Uso Padre):**

* Indicador de estado de la operación (éxito, fallo).  
* Identificador del nuevo registro (si es exitoso y aplica).  
* Mensajes de error o de validación (si aplica).

## **Uso Reutilizado en:**

* Este caso de uso está diseñado para ser **INCLUIDO** (INCLUDE) por cualquier caso de uso que requiera crear nuevos registros en la base de datos (ej. CU01 \- Registro de Deportistas).