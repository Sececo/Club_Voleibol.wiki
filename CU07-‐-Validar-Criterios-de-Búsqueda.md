## **Actor Principal:**

* Sistema (invocado por un Caso de Uso Padre)

## **Precondiciones:**

* Un caso de uso padre ha solicitado la validación de un conjunto de criterios de búsqueda proporcionados por un usuario.  
* Los criterios de búsqueda han sido recibidos por el sistema.

## **Poscondiciones:**

* **Éxito:** Los criterios de búsqueda son considerados válidos según las reglas definidas. El flujo retorna al caso de uso invocador para continuar con la búsqueda.  
* **Fallo:** Se identifica que uno o más criterios de búsqueda son inválidos. Se informa al caso de uso invocador sobre los errores específicos para que puedan ser presentados al usuario.

## *Flujo de Eventos Principal (Validación Exitosa):**

| Sistema |
| :---- |
| Recibe los criterios de búsqueda del caso de uso invocador. |
| Para cada criterio de búsqueda proporcionado: Verifica el tipo de dato esperado (ej. texto, número, fecha, booleano). Verifica el formato del dato (ej. formato de fecha YYYY-MM-DD, formato de correo electrónico). Verifica rangos permitidos (ej. un número entre 1 y 100, una fecha no futura). Verifica la longitud o tamaño del criterio (ej. máximo 50 caracteres). Verifica si el criterio es obligatorio y si ha sido proporcionado (si aplica a la búsqueda). Verifica contra caracteres no permitidos o patrones de inyección (seguridad básica). |
| Si todos los criterios cumplen con las validaciones definidas, determina que los criterios son válidos. |
| Retorna un indicador de éxito al caso de uso invocador.  |

   

## **Flujo de Eventos Alternativo (Validación Fallida):**

| Sistema |
| :---- |
| 2a. Si durante la verificación (paso 2 del flujo principal) algún criterio no cumple una regla de validación: Registra el error específico asociado al criterio inválido (ej. "Formato de fecha incorrecto para 'Fecha Desde'", "El campo 'Nombre' excede la longitud máxima"). |
| 3a. Determina que los criterios de búsqueda son inválidos. |
| 4a. Retorna un indicador de fallo junto con la lista de errores de validación al caso de uso invocador. |

## **Casos de Excepción:**

* No se proporcionaron criterios de búsqueda cuando al menos uno era esperado.  
* Error inesperado durante el proceso de validación.

## **Reglas de Negocio (Los ejemplos pueden variar según el contexto de la búsqueda):**

* Un campo de fecha "Desde" no puede ser posterior a un campo de fecha "Hasta".  
* Si se busca por un identificador numérico, el criterio debe ser un número entero positivo.  
* Ciertos campos pueden no permitir caracteres especiales.  
* La combinación de ciertos criterios puede ser obligatoria (ej. si se selecciona "Rango de Edad", se deben proporcionar "Edad Mínima" y "Edad Máxima").  
* Longitud mínima/máxima para campos de texto libre.

## **Datos a Desplegar (al caso de uso invocador, no directamente al usuario final por este CU):**

* Indicador de estado de la validación (éxito/fallo).  
* Lista de mensajes de error detallados si la validación falla, especificando el criterio y el motivo del error.

## **Uso Reutilizado en:**

* Este caso de uso está diseñado para ser **INCLUIDO** (INCLUDE) por cualquier caso de uso que requiera procesar y validar criterios de búsqueda antes de ejecutar una consulta (ej. CU08 \- Consultar Información en la Base de Datos).