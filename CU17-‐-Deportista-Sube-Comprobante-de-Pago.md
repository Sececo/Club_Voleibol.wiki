## **Actor Principal:**

* Deportista (Usuario del sistema con rol "Deportista")

## **Propósito/Resumen:**
Este caso de uso permite a un deportista autenticado subir un archivo (ej. imagen, PDF) como comprobante de un pago realizado. El comprobante queda registrado en el sistema con un estado "Pendiente de Revisión" para que un administrador lo verifique posteriormente. El deportista puede descargar un acuse de recibo de la subida.

## **Precondiciones:**

* El sistema debe estar activo.  
* El Deportista está autenticado en el sistema.  
* Existe una deuda o concepto de pago pendiente para el cual el deportista desea subir el comprobante (esto podría ser opcional si se permite subir comprobantes de forma más general).

## **Poscondiciones:**

### **Éxito:**

* El archivo del comprobante de pago es subido y almacenado por el sistema.  
* Se registra la información del comprobante (Deportista, fecha de subida, archivo, estado "Pendiente de Revisión", concepto de pago si aplica) en la base de datos.  
* El Deportista puede descargar un comprobante de la subida del archivo (acuse de recibo).  
* Se muestra un mensaje de éxito al Deportista.

### **Fallo:**

* El archivo no se sube o no se guarda.  
* No se registra la información del comprobante.  
* Se despliega un mensaje de error al Deportista.

## **Flujo de Eventos Principal:**

| Usuario | Sistema |
| :---- | :---- |
| Desde el menú principal, accede al módulo "Mis Pagos". |  El Sistema muestra el estado de cuenta del deportista y/o una lista de conceptos de pago pendientes o la opción general "Subir Comprobante de Pago". |
| Selecciona la opción "Subir Comprobante de Pago". | El Sistema presenta una interfaz para: Seleccionar el archivo del comprobante desde su dispositivo. (Opcional) Ingresar una breve descripción o referencia del pago. (Opcional) Seleccionar el concepto de pago al que corresponde (si no se seleccionó antes). Con opciones "Subir" y "Cancelar".     |
| Selecciona el archivo del comprobante, completa la información opcional y selecciona "Subir".    | Sistema valida el archivo: tipo de archivo permitido (PDF), tamaño máximo. (Opcional) Sistema valida la descripción o referencia (\<\<INCLUDE\>\> CU12 si las reglas son complejas).  Si alguna validación falla, muestra error al Deportista y permite corregir/reintentar.               |
|  | Las validaciones son exitosas: Sistema sube el archivo del comprobante a una ubicación de almacenamiento segura. El Sistema registra la información del comprobante en la base de datos: ID\_Deportista, fecha/hora de subida, nombre/ruta del archivo, estado="Pendiente de Revisión", descripción, ID\_ConceptoPago (si aplica). (\<\<INCLUDE\>\> CU10 \- Agregar Información a la Base de Datos). Si la subida del archivo o el registro en BD falla, se intenta revertir la acción previa (\<\<INCLUDE\>\>CU09) y se muestra un error. | |
|  | SI el registro es exitoso El sistema muestra un mensaje: "Comprobante subido exitosamente. Queda pendiente de revisión." El Sistema ofrece la opción "Descargar Acuse de Recibo". |
| (Opcional) Deportista selecciona "Descargar Acuse de Recibo".        | El Sistema genera un documento PDF simple como acuse de recibo (con datos del deportista, fecha/hora de subida, nombre del archivo subido, estado "Pendiente de Revisión") y lo ofrece para descarga. (\<\<INCLUDE\>\> CU15 \- Generar Documento PDF).      |

## **Flujos Alternativos:**

* **FA1: Falla de Validación de Archivo:** Si el archivo no cumple con tipo/tamaño, se informa al deportista y se le permite seleccionar otro archivo.  
* **FA2: Falla de Subida/Registro:** Si la subida del archivo físico o el registro en la base de datos falla, se informa al deportista del error y no se genera acuse.

## **Casos de Excepción:**

* Tipo de archivo no permitido.  
* Archivo excede el tamaño máximo permitido.  
* Error durante la subida del archivo al servidor.  
* Error al guardar la información del comprobante en la base de datos (error en CU10).  
* Error al generar el acuse de recibo PDF (error en CU15).  
* Deportista no autenticado o sesión expirada.

## **Reglas de Negocio:**

1. El tipo de archivo permitido para comprobantes es PDF.  
2. El tamaño máximo de archivo permitido es 5 MB.  
3. Todo comprobante subido inicia en estado "Pendiente de Revisión".  
4. El acuse de recibo es un documento simple generado por el sistema que confirma la recepción.  
5. Los archivos de comprobantes se almacenan de forma segura.

## **Datos a Desplegar (Formulario de Subida)**

* Campo para selección de archivo (Input tipo "file").  
* (Opcional) Campo de texto: "Descripción/Referencia del Pago".  
* (Opcional) Lista desplegable: "Concepto de Pago" (si aplica y hay una lista de deudas/conceptos).  
* Botones: "Subir", "Cancelar".  
* Mensajes de validación, progreso, éxito, error.  
* Enlace/Botón "Descargar Acuse de Recibo".

## **Uso Reutilizado en:**

* Este es un Caso de Uso Principal. Internamente \<\<INCLUDE\>\> a:  
  * CU12 \- Validar Datos a Insertar (opcionalmente, para la descripción).  
  * CU10 \- Agregar Información a la Base de Datos (para registrar la metadata del comprobante).  
  * CU15 \- Generar Documento PDF (para el acuse de recibo).  
  * (Podría haber un CU componente nuevo para "Gestionar Subida de Archivos" si la lógica de subir, almacenar y validar archivos es muy compleja y reutilizable en otras partes del sistema).

