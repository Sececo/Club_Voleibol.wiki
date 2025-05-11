## **Actor Principal**

* Sistema (invocado por un Caso de Uso Padre que es iniciado por un Usuario del Sistema).

## **Precondiciones:**

* Un Caso de Uso Padre ha solicitado la recuperación de información específica de la base de datos.  
* Los criterios de búsqueda/identificadores necesarios para la consulta han sido proporcionados por el Caso de Uso Padre (y opcionalmente validados por CU07 \- Validar Criterios de Búsqueda).  
* El sistema tiene acceso a la base de datos.

## **Poscondiciones:**

* **Éxito:** La información solicitada es recuperada de la base de datos y devuelta al Caso de Uso Padre.  
* **Fallo:** No se encuentra la información, o ocurre un error durante la consulta. Se devuelve un indicador de fallo y/o un mensaje de error al Caso de Uso Padre.

## **Flujo de Eventos Principal (Información Encontrada):**

| Sistema |
| :---- |
| Recibe la solicitud de consulta y los criterios/identificadores del Caso de Uso Padre. |
| Construye la consulta a la base de datos basada en los criterios recibidos. |
| Ejecuta la consulta contra la base de datos. |
| Si se recuperan uno o más registros que coinciden con la consulta: Formatea los datos recuperados según sea necesario. Devuelve los datos recuperados y un indicador de éxito al Caso de Uso Padre.                 |

## **Flujo de Eventos Alternativo (Información No Encontrada o Error):**

| Sistema |
| :---- |
| 3.a. Si la consulta no devuelve ningún registro: Devuelve un indicador de "no encontrado" al Caso de Uso Padre.    |
| 3.b. Si ocurre un error durante la ejecución de la consulta (ej. error de conexión, SQL inválido): Registra el error. Devuelve un indicador de fallo y, opcionalmente, detalles del error al Caso de Uso Padre.     |

## **Casos de Excepción:**

* Criterios de búsqueda insuficientes o mal formados (asumiendo que la validación previa falló o no fue exhaustiva).  
* Error de conexión o indisponibilidad de la base de datos.  
* Problemas de permisos a nivel de base de datos para la operación de lectura.

## **Reglas de Negocio:**

* Las consultas pueden estar sujetas a optimizaciones de rendimiento (ej. uso de índices).  
* Se pueden aplicar filtros de seguridad a nivel de consulta para asegurar que solo se devuelvan datos autorizados (dependiendo del contexto del Caso de Uso Padre).

## **Datos Devueltos (al Caso de Uso Padre):**

* Conjunto de datos recuperados (si la consulta es exitosa).  
* Indicador de estado de la operación (éxito, no encontrado, error).  
* Mensajes de error (si aplica).

## **Uso Reutilizado en:**

* Este caso de uso está diseñado para ser **INCLUIDO** (INCLUDE) por cualquier caso de uso que necesite leer datos de la base de datos.

