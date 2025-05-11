### **CU14 \- Gestionar Cuenta de Usuario**

## **Actor Principal:**

* Sistema (invocado por un Caso de Uso Padre, ej. CU01 \- Registrar Nuevo Deportista, CU\_XX \- Registrar Nuevo Administrador).

## **Propósito/Resumen:**
Este caso de uso se encarga de crear o actualizar la información de la cuenta de usuario (credenciales de acceso y rol) para una "Persona" ya existente o que se está creando concurrentemente en el sistema. Se asegura de la unicidad de identificadores de cuenta y aplica políticas de contraseñas.

## **Precondiciones:**

* Un Caso de Uso Padre ha solicitado la creación o modificación de una cuenta de usuario.  
* El ID\_Persona (identificador de la persona a la que pertenece o pertenecerá la cuenta) es conocido o se proporcionará.  
* Para la creación de cuenta:  
  * Se ha proporcionado un Nombre de Usuario.  
  * Se ha proporcionado un Correo Electrónico (si se usa para login/recuperación).  
  * Se ha proporcionado una Contraseña (o se ha indicado que el sistema la genere, o que el usuario la establezca en el primer login).  
  * Se ha especificado el Rol para el usuario.  
* Para modificación de cuenta (ej. cambio de contraseña, cambio de rol):  
  * Se proporciona el ID\_CuentaUsuario o ID\_Persona para identificar la cuenta.  
  * Se proporcionan los datos específicos a modificar (ej. nueva contraseña, nuevo rol).  
* Los datos de entrada para la cuenta (nombre de usuario, email, contraseña si es ingresada) han sido validados en formato y obligatoriedad básica (podría ser por CU12 o validaciones simples en el CU Padre). Este CU se enfocará en validaciones de unicidad y políticas de seguridad.  
* El sistema tiene acceso a la base de datos con permisos para gestionar cuentas de usuario.

## **Poscondiciones:**

* **Éxito (Creación):** Se crea una nueva cuenta de usuario vinculada a la ID\_Persona, con el nombre de usuario, contraseña (hasheada) y rol especificados. Se devuelve un indicador de éxito (y opcionalmente el ID\_CuentaUsuario).  
* **Éxito (Modificación):** La información de la cuenta de usuario (ej. contraseña, rol) es actualizada. Se devuelve un indicador de éxito.  
* **Fallo:** La cuenta de usuario no se crea o modifica debido a violación de unicidad (nombre de usuario, email), contraseña no cumple políticas, o error de base de datos. Se devuelve un indicador de fallo y detalles del error.

## **Flujo de Eventos Principal (Creación de Cuenta Exitosa):**

| Sistema |
| :---- |
| Recibe del CU Padre: \`ID\_Persona\`, Nombre de Usuario, Email (opcional), datos de Contraseña (o política de generación), y Rol. |
| Validar Unicidad: Verifica que el Nombre de Usuario proporcionado no exista ya en el sistema. (\<\<INCLUDE\>\> CU08).  |
| Validar Unicidad: Verifica que el Correo Electrónico proporcionado no esté ya en uso por otra cuenta (\<\<INCLUDE\>\> CU08). |
| Procesa Contraseña: Si se proporcionó una contraseña: Verifica que cumpla con las políticas de complejidad del sistema. Si se indica generar contraseña: Genera una contraseña temporal segura. Hashea la contraseña final para su almacenamiento.     |
| Si todas las validaciones (pasos 2, 3, 4a) son exitosas: \<\<INCLUDE\>\> CU10 \- Agregar Información a la Base de Datos\` para crear el nuevo registro de CuentaUsuario (con NombreUsuario, HashContraseña, Rol, \`ID\_Persona\` asociado, y estado inicial de la cuenta, ej. "Activa" o "Pendiente de primer login"). Si CU10 reporta éxito: Devuelve un indicador de éxito (y opcionalmente la contraseña temporal si fue generada y el CU Padre debe conocerla).  |

## **Flujo de Eventos Principal (Modificación de Contraseña Exitosa):**
(Similar para otros tipos de modificación como cambio de rol, activación/desactivación)

| Sistema |
| :---- |
| Recibe del CU Padre: \`ID\_CuentaUsuario\`, Nueva Contraseña (y opcionalmente, contraseña actual para verificación). |
| (Si se requiere verificación de contraseña actual) Verifica la contraseña actual. |
| Verifica que la Nueva Contraseña cumpla con las políticas de complejidad. |
| Hashea la Nueva Contraseña. |
| Si las validaciones (pasos 2, 3\) son exitosas: \<\<INCLUDE\>\> CU11 \- Editar Información en la Base de Datos para actualizar el HashContraseña de la cuenta especificada. Si CU11 reporta éxito: Devuelve un indicador de éxito.   |

## **Flujo de Eventos Alternativo (Fallo en Creación/Modificación):**

| Sistema |
| :---- |
| 2.x. Si la validación de unicidad de Nombre de Usuario (paso 2 del flujo de creación) falla: Devuelve indicador de fallo y mensaje "Nombre de Usuario ya existe".  |
| 3.x. Si la validación de unicidad de Email (paso 3 del flujo de creación) falla: Devuelve indicador de fallo y mensaje "Correo Electrónico ya está en uso".   |
| 4.x. Si la contraseña proporcionada no cumple las políticas de complejidad (paso 4a del flujo de creación o paso 3 de modificación): Devuelve indicador de fallo y mensaje "La contraseña no cumple los requisitos de seguridad".  |
| 5.x. Si \`CU10\` o \`CU11\` reportan un fallo al interactuar con la BD: Registra el error. Devuelve un indicador de fallo y los detalles del error (provenientes de CU10/CU11) al CU Padre.     |

## **Casos de Excepción:**

1. ID\_Persona no válido o no encontrado (si la cuenta se asocia a una persona que debe preexistir).

2. Política de contraseñas no definida o no cargada por el sistema.

3. Fallo en el algoritmo de hasheo de contraseñas.

4. Error al consultar la BD para validaciones de unicidad (error en CU08 incluido).

## **Reglas de Negocio (Ejemplos para la "Cuenta de Usuario"):**

1. El Nombre de Usuario debe ser único en todo el sistema.

2. El Correo Electrónico (si se usa como identificador de cuenta o para recuperación) debe ser único.

3. Las contraseñas deben almacenarse siempre hasheadas (nunca en texto plano).

4. Existen políticas de complejidad para las contraseñas (longitud mínima, combinación de caracteres, etc.).

5. Se pueden definir políticas de expiración de contraseñas o bloqueo de cuentas tras intentos fallidos (esto sería parte de un CU de "Autenticar Usuario" o "Gestión Avanzada de Cuentas").

6. Los Roles de usuario disponibles están predefinidos en el sistema (ej. "Administrador", "Deportista", "Entrenador").

7. Una Cuenta de Usuario siempre debe estar asociada a una Persona válida.

## **Datos Clave Manejados (Ejemplos para la entidad "CuentaUsuario"):**

* ID\_CuentaUsuario (autogenerado)  
* ID\_Persona (clave foránea a la tabla Personas)  
* NombreDeUsuario (único)  
* CorreoElectronicoCuenta (único, puede ser el mismo que el personal de la Persona o uno diferente para la cuenta)  
* HashContraseña  
* SalContraseña (salt para el hasheo)  
* ID\_Rol (clave foránea a tabla Roles)  
* FechaCreacionCuenta  
* FechaUltimaModificacionContraseña  
* EstadoCuenta (Activa, Inactiva, Bloqueada, PendienteConfirmacionEmail, PendientePrimerLogin)

## **Datos Devueltos (al Caso de Uso Padre):**

* Indicador de éxito/fallo.  
* Si la creación fue exitosa y se generó contraseña: Contraseña temporal (si el CU Padre la necesita).  
* Si falló: Lista de mensajes de error específicos (ej. "Nombre de usuario no disponible", "Email en uso", "Contraseña insegura").

## **Uso Reutilizado en (\<\<INCLUDE\>\>):**

Este caso de uso está diseñado para ser **INCLUIDO** por CUs principales que necesiten crear o gestionar las credenciales y roles de los usuarios. Ejemplos:

* CU01 \- Registrar Nuevo Deportista (para crear la cuenta del deportista).  
* CU16 \- Registrar Nuevo Administrador (para crear la cuenta del nuevo administrador).