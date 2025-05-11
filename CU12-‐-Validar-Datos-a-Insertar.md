## **Actor Principal:** 

* Sistema (invocado por un Caso de Uso Padre, ej. CU01 \- Registro de Deportistas, CU10 \- Agregar Información a la BD).

## **Propósito/Resumen:**
Este caso de uso se encarga de validar un conjunto de datos de entrada (generalmente provenientes de un formulario) que están destinados a ser insertados como un nuevo registro en la base de datos. Verifica la obligatoriedad, tipo de dato, formato, longitud, rangos permitidos, y otras reglas de negocio específicas definidas para los campos.

## **Precondiciones:**

* Un Caso de Uso Padre (ej. el que maneja la interfaz de usuario para el ingreso de datos) ha recopilado un conjunto de datos.  
* El Caso de Uso Padre invoca este componente, proporcionando los datos a validar y, explícita o implícitamente, el conjunto de reglas de validación que aplican (ej. mediante la identificación del tipo de entidad o formulario).

## **Poscondiciones:**

* **Éxito:** Todos los datos proporcionados cumplen con todas las reglas de validación aplicables. El componente devuelve un indicador de éxito al Caso de Uso Padre.  
* **Fallo:** Uno o más datos no cumplen con las reglas de validación. El componente devuelve un indicador de fallo y una lista detallada de los errores de validación (especificando cada campo erróneo y el motivo del error) al Caso de Uso Padre. Los datos no se consideran aptos para la inserción.

## **Flujo de Eventos Principal (Validación Exitosa):**

| Sistema |
| :---- |
| Recibe el conjunto de datos a validar y el contexto de las reglas de validación del Caso de Uso Padre. |
| Para cada campo y su valor en el conjunto de datos: Verifica la obligatoriedad: Si el campo es requerido, comprueba que se haya proporcionado un valor no vacío. Verifica el tipo de dato: Comprueba que el valor coincida con el tipo de dato esperado (ej. texto, número, fecha, booleano, correo electrónico, URL, etc.). Verifica el formato específico: Si aplica, comprueba que el valor siga un formato particular (ej. \`YYYY-MM-DD\` para fechas, formato de número de teléfono, formato de documento de identidad). Verifica la longitud/tamaño: Comprueba que la longitud del valor esté dentro de los límites mínimo y máximo permitidos (ej. número de caracteres para texto, cantidad de dígitos para números). Verifica rangos permitidos: Si aplica, comprueba que el valor numérico o de fecha esté dentro de un rango aceptable (ej. edad entre 18 y 99, fecha de nacimiento no puede ser futura). Verifica contra listas de valores válidos/enumeraciones: Si el campo debe tomar un valor de un conjunto predefinido (ej. tipo de documento, sexo, categoría), comprueba que el valor esté en la lista. Aplica reglas de negocio específicas del campo: Ejecuta validaciones personalizadas que puedan estar definidas para el campo (ej. un código postal debe corresponder a una ciudad seleccionada, un NIF/DNI debe tener un dígito de control válido). (Opcional) Verifica unicidad preliminar si la regla es simple y puede chequearse sin una consulta compleja a la BD en esta etapa (ej. si se está validando una lista de ítems a agregar de una vez y no puede haber duplicados \*dentro de esa lista\*). La validación de unicidad contra la BD suele ser responsabilidad del CU que intenta la inserción (ej. CU10). |
| 3\. Si todos los campos han pasado todas sus validaciones aplicables, determina que el conjunto de datos es válido. |
| 4\. Devuelve un indicador de éxito al Caso de Uso Padre.                                                                      |

## **Flujo de Eventos Alternativo (Validación Fallida):**

| Sistema |
| :---- |
| 2.x. Durante la verificación de cualquier campo (paso 2 del Flujo Principal), si un valor no cumple con una regla de validación: Registra el error específico: campo afectado, regla incumplida, y un mensaje descriptivo del error. Continuar validando los campos restantes para acumular todos los errores. |
| 3\. Al finalizar el proceso de validación , si se ha registrado al menos un error, determina que el conjunto de datos es inválido. |
| 4\. Devuelve un indicador de fallo y la lista completa de errores de validación registrados al Caso de Uso Padre. |

## **Casos de Excepción:**

* No se proporcionaron datos para validar.  
* El contexto o las reglas de validación para los datos proporcionados no están definidos o no se pudieron cargar.  
* Error interno inesperado durante el proceso de ejecución de una regla de validación compleja.

## **Reglas de Negocio:**

* Las reglas de validación específicas (obligatoriedad, formato, tipo, longitud, rangos, listas válidas, reglas personalizadas) son configurables y dependen del tipo de entidad o formulario cuyos datos se están validando.  
* Los mensajes de error generados deben ser claros, concisos y orientados a ayudar al usuario a corregir los datos.  
* El comportamiento ante múltiples errores (acumular todos o detenerse en el primero) puede ser una configuración global del sistema o específica del contexto de validación.  
* Este componente se enfoca en la validación de los datos en sí mismos. La validación de unicidad contra la base de datos (ej. "este email ya existe") es típicamente manejada por el caso de uso que intenta la inserción (como CU10), ya que requiere una consulta a la BD.

## **Datos Devueltos (al Caso de Uso Padre):**

* Indicador de estado de la validación (Booleano: éxito/fallo, o un Enum: VALIDO, INVALIDO).  
* Si la validación falla: Una colección (lista, mapa) de mensajes de error, donde cada mensaje se asocia al campo específico que falló y describe la naturaleza del error.

## **Uso Reutilizado en:**

* Este caso de uso está diseñado para ser **INCLUIDO** por cualquier caso de uso que capture datos destinados a una nueva inserción o modificación y requiera validación previa de los campos del formulario.

