## **Actor Principal:**

* Administrador

## **Precondiciones:** 

* El Administrador está autenticado y tiene permisos para gestionar equipos.  
* Existen deportistas registrados en el sistema que cumplen los criterios de elegibilidad (ej. al día en pagos, pertenecen a las categorías seleccionables)

## **Poscondiciones:** 

* Es creado un equipo con un número de deportistas que cumple las reglas de conformación.  
* Un nuevo equipo es creado y registrado en el sistema con los deportistas seleccionados, un nombre y un identificador único.  
* Los deportistas seleccionados quedan asociados al nuevo equipo

## **Flujo de Eventos:** 

| Usuario  | Sistema |
| :---- | :---- |
| Desde el menú principal selecciona el módulo “Equipos” | Despliega una lista de opciones (Consultar, Crear, Eliminar) |
| Selecciona la opción “Crear”.  | Despliega el siguiente mensaje “Seleccione la categoría” seguido de las opciones (Benjamín, Mini,  Infantil) |
| Selecciona la categoría deseada | Despliega el siguiente mensaje “Seleccione una opción” seguido de las opciones (Masculino, Femenino, Mixto) |
| Selecciona la opción deseada | Dirige al usuario a una lista ordenada con únicamente aquellos deportistas con un estado de cuenta positivo \<\<INCLUDE\>\> CU08. Cada deportista cuenta con un botón (+) o (-) dependiendo si el usuario desea agregar o eliminarlo del equipo que está conformando. En la parte superior aparece un campo de texto para ingresar el nombre del equipo y un botón con la opción de guardar. |
| Selecciona los deportistas deseados, le pone nombre al equipo y selecciona el botón guardar | Crea un Equipo con el nombre seleccionado por el usuario y los deportistas elegidos por el mismo. \<\<INCLUDE\>\> CU12 \<\<INCLUDE\>\> CU10 |

## **Casos de Excepción:** 

* No hay suficientes deportistas que cumplan los criterios para formar un equipo según las reglas.  
* Fallo en la conexión  
* Nombre de equipo inválido o duplicado.  
* El número de deportistas seleccionados no cumple con el mínimo/máximo permitido.  
* Error al guardar el equipo en la base de datos.  
* Error al asociar deportistas al equipo.

## **Reglas de Negocio:**

* Los equipos deben estar conformados por mínimo 9 deportistas y máximo por 15 deportistas  
* Todo equipo debe tener un nombre o alias que lo diferencie de los otros, además el sistema le asigna un ID.

## **Datos a Desplegar:**

**Pantalla de Selección de Categoría/Género:** Lista de categorías, lista de géneros/opciones.

**Pantalla de Formación de Equipo:**

* Lista de Deportistas elegibles (mostrar: Nombre, quizás algún otro dato relevante para la selección).  
* Campo para "Nombre del Equipo".  
* Contador de deportistas seleccionados.  
* Botón "Guardar Equipo".  
* Mensajes de éxito/error

