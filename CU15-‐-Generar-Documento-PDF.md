## **Actor Principal:**

* Sistema (invocado por un Caso de Uso Padre, ej. CU02 \- Consulta el estado de cuenta del deportista).

## **Propósito/Resumen:**

Este caso de uso se encarga de tomar un conjunto de datos estructurados y una plantilla o definición de formato, y generar un documento en formato PDF. El PDF resultante puede ser ofrecido para descarga al usuario o almacenado en el sistema.

## **Precondiciones:**

* Un Caso de Uso Padre ha solicitado la generación de un documento PDF.  
* Los datos que se incluirán en el PDF han sido recopilados y proporcionados por el Caso de Uso Padre.  
* Se ha especificado una plantilla, tipo de documento o conjunto de reglas de formato para la generación del PDF (ej. "EstadoDeCuentaDeportista", "ListaDeEquiposCampeonato\_X").  
* El sistema tiene las herramientas o librerías necesarias para la generación de PDFs.

## **Poscondiciones:**

* **Éxito:** Se genera un archivo PDF con los datos proporcionados y según el formato especificado. El archivo PDF (o una referencia a él/flujo de bytes) se devuelve al Caso de Uso Padre.  
* **Fallo:** No se puede generar el PDF debido a datos faltantes, errores en la plantilla, o problemas con la librería de generación de PDF. Se devuelve un indicador de fallo y detalles del error al Caso de Uso Padre.

## **Flujo de Eventos Principal (Generación de PDF Exitosa):**

| Sistema |
| :---- |
| Recibe del CU Padre: los datos a incluir, la especificación de la plantilla/tipo de documento, y opcionalmente, metadatos para el PDF (ej. nombre de archivo sugerido). |
| Carga la plantilla o las reglas de formato correspondientes al tipo de documento solicitado. |
| Procesa los datos proporcionados y los "fusiona" con la plantilla, aplicando el formato definido (ej. encabezados, pies de página, tablas, estilos de texto, imágenes si aplica). |
| Utiliza la librería de generación de PDF de JavaScript (html2pdf) para construir el documento. |
| Si la generación es exitosa: Devuelve el archivo PDF y un indicador de éxito al Caso de Uso Padre. |

## **Flujo de Eventos Alternativo (Fallo en la Generación de PDF):**

| Sistema |
| :---- |
| 2.x. Si la plantilla o las reglas de formato especificadas no se encuentran o son inválidas: Registra el error ("Plantilla no encontrada/inválida para \[tipo de documento\]"). Devuelve un indicador de fallo y el mensaje de error al CU Padre.   |
| 3.x. Si los datos proporcionados son insuficientes o no se ajustan a lo esperado por la plantilla (ej. falta un dato obligatorio para el PDF): Registra el error ("Datos incompletos/inválidos para generar PDF de \[tipo de documento\]"). Devuelve un indicador de fallo y el mensaje de error al CU Padre.   |
| 4.x. Si ocurre un error durante el uso de la librería de generación de PDF (ej. error de la librería, falta de memoria): Registra el error específico de la librería. Devuelve un indicador de fallo y un mensaje de error genérico ("Error al generar el PDF") o específico si es seguro al CU Padre. |

## **Casos de Excepción:**

* Datos de entrada para el PDF no proporcionados o vacíos.  
* Tipo de documento o plantilla no especificada o no soportada.  
* Error en la configuración de la librería de generación de PDF.

## **Reglas de Negocio:**

* El sistema utiliza una librería específica (html2pdf) para la creación de PDFs.  
* Los PDFs generados pueden incluir elementos estándar como encabezados, pies de página con numeración, y el logo de la organización.  
* Se pueden definir convenciones de nombres para los archivos PDF generados (ej. EstadoCuenta\_NombreDeportista\_Fecha.pdf).

## **Uso Reutilizado en (\<\<INCLUDE\>\>):**

Este caso de uso está diseñado para ser **INCLUIDO** por cualquier caso de uso que necesite generar un documento PDF. Ejemplos:

* CU02 \- Consulta el estado de cuenta del deportista (para descargar el estado de cuenta).

