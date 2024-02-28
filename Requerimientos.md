| Código | Descripción                                                | Rol     | Usuario Funcional |
|--------|------------------------------------------------------------|---------|-------------------|
| RF-01  | Registro de Cliente y Formulario de Solicitud de Crédito |         | Cliente           |
|        | El sistema permitirá que el cliente complete un formulario de solicitud de crédito en línea. El formulario incluirá campos como nombre, apellido, número de identificación, dirección, ingresos mensuales, tipo de crédito solicitado y otros detalles relevantes. |         |                   |
| RF-02  | Evaluación y Aprobación de Crédito                        |         |           Sistema        |
|        | El sistema evaluará la solicitud de crédito utilizando los datos proporcionados por el cliente, como ingresos mensuales y tipo de crédito solicitado. La aprobación se basará en reglas predefinidas que establecen los criterios de elegibilidad, tales como: - La cuota no debe sobre pasar el 70% del ingreso reportado por el cliente. - Si el cliente ya cuenta con un crédito con el banco, la cuota mensual restada de sus ingresos no debe sobre pasar el 70% para la cuota del nuevo crédito.|         |                   |
| RF-03  | Generación de Documento de Aprobación                      |         |       Sistema            |
|        | Después de aprobar el crédito, el sistema generará un documento de aprobación que incluirá el nombre del cliente, el monto del crédito aprobado, la tasa de interés, el plazo, la fecha de pago programada y los detalles del funcionario que aprobó el crédito. Este documento se almacenará en la base de datos del sistema, y se enviara por correo al cliente. |         |                   |
| RF-04  | Cálculo de Cuotas Mensuales                                |     |          Sistema         |
|        | El sistema calculará la cuota mensual del crédito utilizando la fórmula de amortización correspondiente, basada en el monto del préstamo, la tasa de interés y el plazo. La cuota mensual no superará el 70% de los ingresos mensuales reportados por el cliente. Además, se verificará que la suma de las cuotas mensuales de todos los créditos activos no exceda el 70% de los ingresos mensuales del cliente. Los tipos de créditos que se disponen son: vivienda, vehículo, estudio, compra de cartera y libre inversión. Los intereses correspondientes son: 1.1 %, 1,7 %, 0,9%, 0,8% y 1,5, correspondientemente. |         |                   |
| RF-05  | Procesamiento de Pagos a través de PSE                     |         | Cliente           |
|        | El sistema permitirá al cliente realizar pagos de sus créditos utilizando el sistema de PSE (Pago Seguro en Línea). Después del pago, el sistema actualizará la información de pago del cliente en la base de datos, registrando la fecha y el monto del pago. |         |                   |
| RF-06  | Aplicación de Intereses por Mora                           |     |      Sistema          |
|        | En caso de retraso en el pago, el sistema aplicará un interés del 2% sobre la cuota pendiente por pagar como penalización por mora. Este interés adicional se calculará y registrará en la base de datos del sistema junto con la información del pago correspondiente. |         |                   |
| RF-07  | Visualización del Estado de Créditos                       |         | Cliente           |
|        | El sistema permitirá al cliente visualizar los pagos realizados, la mora generada y el saldo pendiente de sus créditos. Esta información estará disponible en la cuenta en línea del cliente y se mostrará en una interfaz fácil de entender. Los datos se recuperarán de la base de datos del sistema y se presentarán de manera clara y ordenada. Los créditos cerrados no podrán se visualizados |         |                   |
| RF-08  | Cancelación y Cierre de Crédito                           |         | Cliente           |
|        | El sistema permitirá al cliente cancelar un crédito en cualquier momento. Después de la cancelación, se registrará la fecha de cierre del crédito en la base de datos del sistema y se deshabilitará la visualización del crédito para el cliente. Todos los datos relacionados con el crédito cancelado se conservarán en la base de datos para fines de auditoría y seguimiento. |         |                   |
| RF-09  | Creación y envío de Paz y Salvo                           |         | Sistema           |
|        | El sistema enviara un paz y salvo al cliente por correo, registrando la fecha. |         |                   |



