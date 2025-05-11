## **Actor Principal:**

* Administrador

## **Precondiciones:**

* Deben existir equipos conformados.   
* El Administrador está autenticado y tiene permisos para consultar equipos.

## **Poscondiciones:** 

* El sistema muestra una lista de equipos filtrada por la categoría y género seleccionados.  
* El sistema muestra todos los equipos si no se aplican filtros específicos.

## **Flujo de Eventos:** 

| Usuario  | Sistema |
| :---- | :---- |
| Desde el menú principal selecciona el módulo “Equipos” | Despliega una lista de opciones (Consultar, Crear, Eliminar) |
| Selecciona la opción “Consultar”.  | Despliega el siguiente mensaje “Seleccione la categoría” seguido de las opciones (Benjamín, Mini,  Infantil). Además despliega la un botón con el siguiente mensaje “Filtrar por campeonato”  |
| Selecciona la categoría deseada | Despliega el siguiente mensaje “Seleccione una opción” seguido de las opciones (Masculino, Femenino, Mixto) |
| Selecciona la opción deseada | Dirige al usuario a una lista ordenada con únicamente aquellos equipos que cumplen las condiciones anteriormente seleccionadas. \<\<INCLUDE\>\> CU08 |

## **Casos de Excepción:** 

* No se encontraron equipos que coincidan con los criterios de filtrado seleccionados, o en general no hay equipos.   
* Error en la carga de datos. 

## **Reglas de Negocio:**

* Los equipos se muestran ordenados por \[Nombre del Equipo/Fecha de Creación/Torneo asociado/n° Jugadores\].  
* La información básica a mostrar por cada equipo en la lista es \[Nombre, Número de Jugadores, Entrenador, Torneo\].  
* Solo los equipos 'activos' o 'válidos' se muestran en la consulta (a menos que se especifique lo contrario).

## **Datos a Desplegar:**

* **Pantalla de Selección de Filtros:**  
  * Lista de Categorías (Benjamín, Mini, Infantil).  
  * Lista de Géneros/Opciones (Masculino, Femenino, Mixto).  
  * Botón "Filtrar por campeonato" (y la interfaz que este botón active).  
* **Pantalla de Resultados (Lista de Equipos):**  
  * Para cada equipo en la lista: Nombre del Equipo, Categoría, Género, Número de miembros actual, (quizás) Nombre del Entrenador, (quizás) Campeonatos en los que participa.  
  * Opciones de paginación si la lista es larga.  
  * Mensaje si no se encuentran equipos.

