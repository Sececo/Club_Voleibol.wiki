# **CU01 \- Registrar Deportistas y Crear cuenta de usuario**

### **Actor Principal:** 

* Administrador 

### **Precondiciones**: 

* El sistema debe estar activo.   
* El usuario debe estar autenticado con permisos para registrar deportistas y crear cuentas de usuario

### **Poscondiciones**:

#### **Éxito:**

* Los datos personales del deportista (y de su representante legal, si aplica) quedan registrados en el sistema.  
* Se crea una cuenta de usuario para el deportista con credenciales de acceso (nombre de usuario, contraseña gestionada según política) y se le asigna el rol "Deportista".  
* La categoría del deportista se asigna según su edad.  
* (Opcional) El sistema muestra al administrador la contraseña temporal generada o informa que se han enviado instrucciones al deportista.  
* Se muestra un mensaje de éxito consolidado.

#### **Fallo:**

* No se crea el registro del deportista ni la cuenta de usuario.  
* Se despliega un mensaje de error detallando la causa del fallo (ej. datos inválidos, documento duplicado, nombre de usuario duplicado, error de BD).  
* Si el administrador cancela el registro u ocurre algún error, los datos no se guardarán y no generarán credenciales de acceso.

### **Flujo de Eventos Principal:**

| Usuario  | Sistema |
| :---- | :---- |
| Desde el menú principal accede al módulo “Deportistas”.  | Despliega una lista de opciones (Consultar, Agregar, Eliminar). |
| Selecciona la opción “Agregar”.  | Dirige a un formulario unificado para: Datos personales del deportista (Nombre Completo, Fecha de Nacimiento, Sexo, Contacto Telefónico, Documento de Identidad, Email). Datos personales del representante legal (si aplica, mismos campos que deportista). Datos para la cuenta de usuario del deportista: Nombre de Usuario (sugerido o ingresado), opción de manejo de contraseña (generar temporal / usuario establece en primer login). Al final del formulario se despliegan opciones (Guardar, Cancelar). |
| Llena el formulario con todos los datos requeridos para el deportista, representante (si aplica) y la cuenta de usuario del deportista. Selecciona "Guardar". | \<\<INCLUDE\>\> CU12 Validar Datos a insertar (Con los datos del formulario) si la validación es exitosa Después de CU12, si hay un representante: \<\<INCLUDE\>\> CU13 (para el representante). Luego, \<\<INCLUDE\>\> CU13 (para el deportista, pasando el ID del representante). Finalmente, \<\<INCLUDE\>\> CU14 (para la cuenta del deportista, usando el ID del deportista recién creado/obtenido de CU13). Basado en el resultado de CU13 y CU14, despliega el mensaje "Deportista Guardado" o un mensaje de error específico devuelto por el caso de uso en el que se generó el error. Por ejemplo, si la validación inicial (CU12) falló, despliega "Deportista no guardado, datos incompletos o no válidos" o por el contrario; Sistema muestra el mensaje "Deportista y cuenta de usuario registrados exitosamente." Si se generó una contraseña temporal, la muestra al Administrador o informa del envío de email al deportista.  |

### **Flujos Alternativos:**

* **FA1: Representante Legal ya existe:**  
  * Si al intentar registrar al representante, CU13 detecta que ya existe (por su Documento de Identidad), en lugar de crear uno nuevo, recupera y usa el ID\_Representante existente. El flujo principal continúa.  
* **FA2: Fallo en creación de cuenta tras registro de persona (Lógica de Compensación/Rollback):**  
  * Si el Paso(Registro de Deportista) es exitoso, pero el Paso (Crear Cuenta de Usuario) falla por una razón no recuperable:  
    * El sistema intenta eliminar el registro de Persona del Deportista (y del Representante si se creó en este flujo) para mantener la consistencia. (Podría \<\<INCLUDE\>\> CU09 \- Eliminar Información de la BD), O, marca el registro del Deportista como "Pendiente de Creación de Cuenta" para un manejo posterior.  
    * Informa al Administrador del fallo específico y del estado.

### **Casos de Excepción:** 

* Datos incompletos o inválidos (detectados por CU12).  
* Error al guardar datos de Persona (Deportista o Representante) en la base de datos (error devuelto por CU13, que a su vez lo obtuvo de CU10).  
* Documento de Identidad (Deportista o Representante) ya registrado previamente.  
* Error al crear/guardar Cuenta de Usuario (error devuelto por CU14).  
* Nombre de Usuario ya existe.  
* Correo electrónico (para la cuenta) ya registrado para otro usuario.  
* Error general del sistema o de conexión con la base de datos.

### **Reglas de Negocio:**

* La Categoría de cada deportista se define por defecto en base a su fecha de nacimiento.  
* Un Representante Legal puede asociarse a varios deportistas.  
* El identificador único (ID) de cada deportista será su Documento de Identificación.  
* El Documento de Identificación de cada Representante Legal debe ser único.  
* A cada deportista registrado se le creará una cuenta de usuario con el rol "Deportista".  
* El Nombre de Usuario para la cuenta del deportista debe ser único en el sistema.  
* El Correo Electrónico proporcionado para la cuenta del deportista debe ser único en el sistema.  
* Las contraseñas deben cumplir con una política de complejidad mínima (gestionado por CU14 o CU12).  
* La política de generación/establecimiento de contraseña inicial será \[definir: ej., sistema genera temporal, usuario establece en primer login\]


### **Datos a Desplegar:**

| Nombre del Campo | Reglas | Comportamiento |
| :---- | :---- | :---- |
| Nombre Completo Deportista | Obligatorio | Campo de Formulario Validado al enviar |
| Nombre de Usuario Deportista | Obligatorio/Único | Campo de Formulario Validado al enviar |
| Email Deportista | Obligatorio/Único | Campo de Formulario Validado al enviar |
| Fecha de Nacimiento Deportista | Obligatorio | Campo de Formulario Validado al enviar |
| Sexo Deportista | Obligatorio | Lista Desplegable |
| Contacto Telefónico Deportista | Opcional: (si aplica) | Campo de Formulario Validado al enviar |
| Documento de Identidad Deportista | Obligatorio | Campo de Formulario Validado al enviar |
| Nombre Completo Representante Legal | Obligatorio: (si aplica) | Campo de Formulario Validado al enviar |
| Fecha de Nacimiento Representante Legal | Obligatorio: (si aplica) | Campo de Formulario Validado al enviar |
| Sexo Representante Legal | Opcional: (si aplica) | Lista Desplegable |
| Contacto Telefónico Representante Legal | Obligatorio: (si aplica) | Campo de Formulario Validado al enviar |
| Documento de Identidad Representante Legal | Obligatorio: (si aplica) | Campo de Formulario Validado al enviar |
| Contraseña temporal Deportista | Obligatorio | Texto Informativo |

| Nombre del Campo | Reglas | Comportamiento |
| :---- | :---- | :---- |
| Mensaje de Validación | Obligatorio | Texto informativo según resultado |

