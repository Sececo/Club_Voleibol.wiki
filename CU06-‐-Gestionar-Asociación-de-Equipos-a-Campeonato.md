## **Actor Principal:**

* Administrador.

## **Precondiciones:** 

* Debe existir al menos un campeonato y equipos conformados.   
* El Administrador está autenticado y tiene permisos para gestionar campeonatos y equipos.  
* El campeonato seleccionado está en un estado que permite la asociación de equipos (ej. Abierto para inscripción/Planificado).

## **Poscondiciones:** 

* El o los equipos quedan vinculados a un campeonato.   
* Se actualiza el estado del equipo o del campeonato si aplica (ej. número de equipos inscritos en el campeonato).  
* Se muestra un mensaje de éxito o error al Administrador.

## **Flujo de Eventos:** 

| Usuario  | Sistema |
| :---- | :---- |
| Desde el menú principal selecciona el módulo “Campeonatos” | Despliega una lista de opciones (Consultar, Crear, Eliminar) |
| Selecciona la opción “Consultar”.  | Despliega una lista con todos los Campeonatos disponibles. \<\<INCLUDE\>\> CU08 |
| Selecciona el Campeonato deseado. | Despliega los datos del Campeonato seguido de una lista con los equipos disponibles seguidos de un botón (+) o (-) para asociarlos al campeonato seleccionado o retirarlos del mismo\<\<INCLUDE\>\> CU09 (si aplica). \<\<INCLUDE\>\> CU08 |
| Clickea (+) en los equipos deseados. | \<\<INCLUDE\>\> CU08 Asocia los equipos seleccionados al Campeonato actual. \<\<INCLUDE\>\> CU10 |

## **Casos de Excepción:** 

* Equipo ya vinculado.   
* Error de validación.   
* Campeonato no encontrado o no seleccionable.  
* Equipo no encontrado o no seleccionable.  
* El Campeonato ha alcanzado el número máximo de equipos permitidos.  
* El equipo no cumple los criterios para participar en el campeonato (ej. categoría incorrecta).  
* Error al guardar la asociación en la base de datos.  
* Error al desasociar el equipo del campeonato.

## **Reglas de Negocio:**

* Máximo deben haber 3 equipos asociados a un campeonato.  
* Una vez iniciado el campeonato no se pueden asociar equipos.  
* Un mismo equipo puede competir en distintos campeonatos mientras no coincidan en fecha.  
* un equipo es elegible para un campeonato si cumple los requisitos de categoria, sexo y disponibilidad horaria del campeonato/torneo.

## **Datos a Desplegar:**

* **Pantalla de Selección de Campeonato:** Lista de campeonatos (Nombre, Fechas, Categoría, Estado).  
* **Pantalla de Asociación (al seleccionar un campeonato):**  
* Detalles del Campeonato seleccionado.  
* Lista de Equipos *disponibles* para asociar (Nombre del Equipo, Categoría, Género).  
* Lista de Equipos *ya asociados* a este campeonato.  
* Botones o mecanismos para asociar/desasociar.  
* **Mensajes de éxito/error tras la operación.**

