## **Actor Principal:**

* Administrador (un administrador ya existente y autenticado con permisos para crear otros administradores)

## **Precondiciones:**

* El sistema debe estar activo.  
* El usuario (Administrador solicitante) debe estar autenticado y tener los permisos específicos para registrar nuevos administradores.  
* El Administrador solicitante ha proporcionado una "clave de autorización" o ha pasado una verificación de seguridad adicional para esta operación sensible.

## **Poscondiciones:**

* **Éxito:**  
  * Los datos personales del nuevo administrador quedan registrados en el sistema.  
  * Se crea una cuenta de usuario para el nuevo administrador con credenciales de acceso (nombre de usuario, contraseña gestionada según política) y se le asigna el rol "Administrador".  
  * El sistema muestra al administrador solicitante la contraseña temporal generada para el nuevo administrador o informa que se han enviado instrucciones al email.  
  * Se muestra un mensaje de éxito consolidado.  
* **Fallo:**  
  * No se crea el registro del nuevo administrador ni su cuenta de usuario.  
  * Se despliega un mensaje de error detallando la causa del fallo.

## **Flujo de Eventos Principal:**

| Usuario  | Sistema |
| :---- | :---- |
| Desde el menú principal accede al módulo “Administradores”.  | Despliega una lista de opciones (Consultar, Agregar, Eliminar). |
| Selecciona la opción “Agregar”.  | Dirige a un formulario unificado para: Datos personales del Administrador (Nombre Completo, Fecha de Nacimiento, Sexo, Contacto Telefónico, Documento de Identidad, Email).. Datos para la cuenta de usuario del Administrador: Nombre de Usuario (sugerido o ingresado), opción de manejo de contraseña (generar temporal / usuario establece en primer login). Al final del formulario se despliegan opciones (Guardar, Cancelar). |
| Llena el formulario con todos los datos requeridos para el administrador y la cuenta de usuario de administrador. Selecciona "Guardar". | \<\<INCLUDE\>\> CU12 Validar Datos a insertar (Con los datos del formulario) si la validación es exitosa \<\<INCLUDE\>\> CU13. Finalmente, \<\<INCLUDE\>\> CU14 (para la cuenta del administrador, usando el ID del administrador recién creado de CU13). Basado en el resultado de CU13 y CU14, despliega el mensaje "Administrador Guardado" o un mensaje de error específico devuelto por el caso de uso en el que se generó el error. Por ejemplo, si la validación inicial (CU12) falló, despliega "Administrador no guardado, datos incompletos o no válidos" o por el contrario; Sistema muestra el mensaje "Deportista y cuenta de usuario registrados exitosamente." Si se generó una contraseña temporal, la muestra al Administrador o informa del envío de email al Administrador.  |

## **Casos de Excepción:**

1. Clave de autorización para crear administradores inválida (si aplica).

2. Datos incompletos o inválidos (detectados por CU12).

3. Error al guardar datos de Persona del nuevo administrador (error en CU13).

4. Documento de Identidad del nuevo administrador ya registrado.

5. Error al crear/guardar Cuenta de Usuario (error en CU14).

6. El nombre de Usuario ya existe.

7. Correo electrónico (para la cuenta) ya registrado para otro usuario.

8. El administrador solicitante no tiene permisos suficientes para esta operación.

## **Reglas de Negocio:**

1. El Documento de Identidad de cada Administrador debe ser único.

2. A cada nuevo administrador se le creará una cuenta de usuario con el rol "Administrador".

3. El Nombre de Usuario para la cuenta del administrador debe ser único.

4. El Correo Electrónico proporcionado para la cuenta debe ser único.

5. Las contraseñas deben cumplir con la política de complejidad del sistema.

6. La política de generación/establecimiento de contraseña inicial será definida temporalmente por el sistema.

7. Se requiere una clave de autorización especial para que un administrador pueda crear otro administrador.

8. En caso de haber un error durante la operación se usa la metodología rollback para evitar incongruencias en la base de datos.

## **Datos a Desplegar (Formulario):**

* Nombre Completo (Nuevo Administrador)

* Documento de Identidad (Nuevo Administrador)

* Contacto Telefónico (Nuevo Administrador)

* Correo Electrónico (Nuevo Administrador \- para datos personales y/o cuenta)

* Campo para "Clave de Autorización"

* Nombre de Usuario (para la cuenta del nuevo admin)

* Opción de Manejo de Contraseña

* Mensajes de validación y de éxito/error/contraseña generada.

## **Uso Reutilizado en:**

* Este es un Caso de Uso Principal. Internamente \<\<INCLUDE\>\> a:  
  * CU12 \- Validar Datos a Insertar  
  * CU13 \- Gestionar Datos de Persona  
  * CU14 \- Gestionar Cuenta de Usuario

