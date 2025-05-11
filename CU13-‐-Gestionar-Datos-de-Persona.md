## **Actor Principal:**

* Sistema (invocado por un Caso de Uso Padre, ej. CU01 \- Registrar Nuevo Deportista).

## **Propósito/Resumen:**
Este caso de uso se encarga de crear o actualizar los datos descriptivos y personales básicos de un individuo (una "Persona") en el sistema. Estos datos son comunes a diferentes tipos de roles como Deportistas, Representantes Legales, Administradores, etc.

## **Precondiciones:**

* Un Caso de Uso Padre ha solicitado la creación o modificación de los datos de una persona.  
* Los datos personales (ej. nombre, documento de identidad, fecha de nacimiento, sexo, contacto) han sido proporcionados por el Caso de Uso Padre.  
* Si es una modificación, el identificador único de la Persona a modificar ha sido proporcionado.  
* El Caso de Uso Padre ha invocado \<\<INCLUDE\>\> CU12 \- Validar Datos a Insertar (o una validación similar si es una edición) y la validación de los datos personales fue exitosa.  
* El sistema tiene acceso a la base de datos con permisos de escritura (para crear) o actualización (para modificar).

## **Poscondiciones:**

* **Éxito (Creación):** Una nueva Persona es registrada en el sistema con los datos proporcionados. Se devuelve el identificador único de la nueva Persona al Caso de Uso Padre.  
* **Éxito (Modificación):** Los datos de la Persona especificada son actualizados en el sistema. Se devuelve un indicador de éxito al Caso de Uso Padre.  
* **Fallo:** La Persona no se crea o modifica debido a una violación de restricciones de la base de datos (ej. documento de identidad duplicado si es clave única y no fue detectado antes) o un error de base de datos. Se devuelve un indicador de fallo y detalles del error al Caso de Uso Padre.

## **Flujo de Eventos Principal (Creación de Persona Exitosa):**

| Sistema |
| :---- |
| Recibe la solicitud de creación y los datos personales validados del Caso de Uso Padre. |
| \<\<INCLUDE\>\> CU10 \- Agregar Información a la Base de Datos, pasándole los datos personales para la entidad "Persona" |
| Si CU10 reporta éxito: Recupera el identificador único (ID\_Persona) de la nueva Persona creada (devuelto por CU10). Devuelve el ID\_Persona y un indicador de éxito al Caso de Uso Padre.     |

## **Flujo de Eventos Principal (Modificación de Persona Exitosa):**

| Recibe la solicitud de modificación, el ID\_Persona y los nuevos datos personales validados del CU Padre. |
| :---- |
| \<\<INCLUDE\>\> CU11 \- Editar Información en la Base de Datos\`, pasándole el ID\_Persona y los nuevos datos para la entidad "Persona". |
| Si CU11 reporta éxito: Devuelve un indicador de éxito al Caso de Uso Padre.  |

## **Flujo de Eventos Alternativo (Fallo en Creación/Modificación):**

| Sistema |
| :---- |
| 2.x. Si \`CU10\` (para creación) o \`CU11\` (para modificación) reportan un fallo (ej. violación de clave única para Documento de Identidad, error de conexión): Registra el error.  Devuelve un indicador de fallo y los detalles del error (provenientes de CU10/CU11) al CU Padre.  |

## **Casos de Excepción:**

1. Datos de entrada no fueron validados previamente por CU12 (o similar) y causan un error que CU10/CU11 no pueden manejar limpiamente (aunque idealmente CU10/CU11 son robustos a esto, la precondición de validación previa es para asegurar datos de calidad).

2. Fallo en la comunicación con CU10 o CU11.

3. Si es modificación: Persona con el ID\_Persona proporcionado no existe (este chequeo lo haría CU11).

## **Reglas de Negocio (Ejemplos para la entidad "Persona"):**

1. El Documento de Identidad debe ser único para cada Persona en el sistema (esta restricción la aplicaría la BD y sería detectada por CU10 o CU11).

2. Los formatos de los datos personales (fecha de nacimiento, sexo, etc.) deben cumplir con los estándares definidos (esto lo asegura CU12).

3. Pueden existir reglas sobre la edad mínima/máxima si aplica a todas las "Personas" del sistema.

## **Datos Clave Manejados (Ejemplos para la entidad "Persona"):**

* ID\_Persona (autogenerado o Documento de Identidad)

* Nombre Completo

* Fecha de Nacimiento

* Sexo

* Tipo de Documento de Identidad

* Número de Documento de Identidad

* Contacto Telefónico

* Correo Electrónico (personal, no necesariamente el de la cuenta de usuario)

* Dirección (opcional)

* Otros datos demográficos comunes.

## **Datos Devueltos (al Caso de Uso Padre):**

* Para creación exitosa: ID\_Persona del nuevo registro, indicador de éxito.  
* Para una modificación exitosa: Indicador de éxito.  
* Para fallo: Indicador de fallo, mensajes de error específicos.

## **Uso Reutilizado en (\<\<INCLUDE\>\>):**

Este caso de uso está diseñado para ser **INCLUIDO** por cualquier caso de uso que necesite crear o modificar los datos básicos de una persona. Ejemplos:

* CU01 \- Registrar Nuevo Deportista (lo incluiría para los datos del deportista y para los datos del representante legal).  
* CU\_16 \- Registrar Nuevo Administrador (lo incluiría para los datos del administrador).

