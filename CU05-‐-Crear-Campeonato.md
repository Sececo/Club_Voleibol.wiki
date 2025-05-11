## **Actor Principal:**

* Administrador

## **Precondiciones:** 

* El Administrador está autenticado y tiene permisos para registrar campeonatos.

## **Poscondiciones:** 

* El campeonato queda registrado en el sistema.   
* Se genera un identificador único para el nuevo campeonato.  
* El campeonato está disponible para la asociación de equipos.

## **Flujo de Eventos:** 

| Usuario  | Sistema |
| :---- | :---- |
| Desde el menú principal selecciona el módulo “Campeonatos” | Despliega una lista de opciones (Consultar, Crear, Eliminar) |
| Selecciona la opción “Crear”.  | Dirige a un formulario para llenar con los datos correspondientes al campeonato (Nombre Completo, Fecha, Hora, Lugar, Categoría deportistas, Alcance). Al final del formulario se despliegan dos opciones (Guardar, Cancelar). |
| Llena el formulario con los datos del Campeonato para posteriormente guardarlos. | Verifica que todos los datos ingresados correspondan al campo en el que se ingresaron \<\<INCLUDE\>\> CU12 y si la verificacion es exitosa registra el Campeonato en la agenda \<\<INCLUDE\>\> CU10 y despliega un mensaje basado en el resultado de CU12 o CU10 indicando lo siguiente “Campeonato Guardado” (si aplica) o de lo contrario “Campeonato no guardado, datos incompletos o no válidos”. |

## **Casos de Excepción:** 

* Datos inválidos.   
* Fallo en la base de datos.   
* Nombre de campeonato duplicado.  
* Fechas inválidas (ej. fecha de inicio posterior a fecha de fin, si se piden ambas).  
* Lugar no disponible o inválido

## **Reglas de Negocio:**

* Un campeonato debe tener un nombre único.  
* La fecha del campeonato no puede ser en el pasado (respecto a la fecha de registro).  
* Se deben definir las categorías de deportistas que pueden participar en el campeonato.  
* Un campeonato puede tener un número máximo de 3 equipos participantes.  
* El estado inicial de un campeonato al crearse es Planificado.  
* 

## **Datos a Desplegar:**

* **Formulario de Creación de Campeonato:**  
* Nombre del Campeonato (Obligatorio, Único)  
* Fecha de Inicio (Obligatorio, formato fecha)  
* Fecha de Fin (Obligatorio, formato fecha)  
* Hora (Opcional, formato hora)  
* Lugar/Sede (Obligatorio, texto o selección)  
* Categoría(s) Permitidas (Selección múltiple o simple de las categorías de deportistas: Benjamín, Mini y/o Infantil)  
* Género/Opción del Campeonato (Masculino, Femenino, Mixto \- si aplica a nivel de campeonato)  
* Descripción (Opcional, texto largo)  
* **Mensajes de validación, éxito o error.**

