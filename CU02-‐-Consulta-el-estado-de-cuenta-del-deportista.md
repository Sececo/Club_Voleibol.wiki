## **Actor Principal:**

* Administrador

## **Precondiciones:** 

* El deportista a consultar debe estar previamente registrado.   
* El Administrador está autenticado y tiene permisos para consultar información en la base de datos.

## **Poscondiciones:** 

* El sistema muestra la información del estado de cuenta del deportista (siguiente pago o historial de pagos) y permite su descarga.

## **Flujo de Eventos:** 

| Usuario  | Sistema |
| :---- | :---- |
| Desde el menú principal selecciona el módulo “Deportistas” | Despliega una lista de opciones (Consultar, Agregar, Eliminar) |
| Selecciona la opción “Consultar”.  | Despliega una lista de opciones (Aplicar Filtros, Buscar por ID) |
| Selecciona la opción “Buscar por ID” | \<\<INCLUDE\>\> CU07 Dirige al perfil del deportista y Despliega una nueva opción (Consultar Estado de Cuenta) \<\<INCLUDE\>\> CU08 |
| Selecciona la opción “Consultar Estado de cuenta” | Presenta al usuario una lista de opciones (Siguiente pago, Historial de Pagos) |
| Selecciona la opción “Siguiente pago”  | Dirige a una ventana con la información personal del Deportista seleccionado y tutor (si aplica), si el deportista está al día despliega un mensaje con lo siguiente “El deportista está al día con su mensualidad, próximo cobro DD/MM /AA”, si el deportista no está al día despliega uno de los siguientes mensajes según aplique “Mensualidad en mora”(después de la fecha de corte) o “Mensualidad por pagar” (antes de la fecha de corte). En cualquier caso el sistema despliega un botón con el mensaje “Descargar” \<\<INCLUDE\>\> CU08 Si el usuario desea ver el historial de pago, se desplegaran los datos del deportistas acompañado de una lista con la información básica a los pagos anteriores y el flujo a partir de ahi seria igual a “Siguiente Pago” \<\<INCLUDE\>\> CU08 |
| Clickea el botón “Descargar” | Inicia la descarga del estado de cuenta actual del deportista seleccionado, incluyendo su información personal e información correspondiente al mensaje desplegado en la ventana anterior \<\<INCLUDE\>\> CU15  |

## **Casos de Excepción:** 

* Error de validación o conexión.   
* Deportista no encontrado  
* El deportista no tiene información de pagos registrada.  
* Error al generar el archivo para descarga.

## **Reglas de Negocio:**

* El formato del estado de cuenta descargable es PDF  
* "La fecha de corte para determinar si una mensualidad está en mora es un dia despues a la fecha de cobro, por ejemplo (fecha de cobro 05/07/2026, el usuario estaría en mora si a la fecha 06/08/2026 no ha realizado el pago y se aplicarián cargos extra)  
* El historial de pagos muestra los últimos 6 meses  
* La información del tutor solo se muestra/incluye si el deportista es menor de edad y tiene un representante legal asociado.

## **Datos a Desplegar:**

**En Pantalla (Perfil Deportista):** Nombre, Documento, Categoría, etc. (lo que constituya el "perfil").

**En Pantalla (Ventana "Siguiente Pago"):** Datos del Deportista, Datos del Tutor (si aplica), Mensaje de estado de pago (al día, en mora, por pagar), Fecha próximo cobro.

**En Pantalla (Ventana "Historial de Pagos"):** Lista de pagos (Fecha de pago, Monto, Concepto, Estado).

**En Archivo Descargable:** Definir los campos (ej. Encabezado con datos del club/academia, Datos del Deportista, Datos del Representante, Detalle del estado de cuenta/próximo pago/historial, Fecha de emisión del documento).

