### Catálogo de componentes de Carpeta Ciudadana donde se reflejan de manera clara los Microservicios y sus responsabilidades

**Aplicaciones de tipo cliente (FE)**

| **Identificador** | **Nombre**                                 | **Descripción**                                                                                                                                   |
|-------------------|--------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| FE01 | Aplicación web | Aplicación web que consolida las funcionalidades de interfaz gráfica y experiencia de usuario |

**Servicios de seguridad (SEC)**

| **Identificador** | **Nombre**                                 | **Descripción**                                                                                                                                   |
|-------------------|--------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| SEC01 | AuthMicroservice | Microservicio encargado de gestionar el registro, inicio de sesión y logout del usuario ante el proveedor federado de identidad |
| SEC02 | ApiGateway | Encargado de recibir todas las peticiones que vienen desde una aplicación externa, validar la autenticidad de la petición por medio del servicio JWK expuesto por el sistema federado de identidad y transcender dicha petición al recurso que se dirija |

**Servicios de experiencia (EXP)**

| **Identificador** | **Nombre**                                 | **Descripción**                                                                                                                                   |
|-------------------|--------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| EXP01 | RegistrationsExperience | Servicio que se encarga de recibir la solicitud de registro de un ciudadano desde el frontend, el cual orquesta que se registre el ciudadano en el sistema de identidad federado por medio del servicio AuthMicroservice y que se registre el ciudadano en nuestro sistema por medio del servicio Citizens |

**Servicios de negocio (BIZ)**

| **Identificador** | **Nombre**                                 | **Descripción**                                                                                                                                   |
|-------------------|--------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| BIZ01 | Citizens | Servicio encargado de la gestión de ciudadanos. Deberá garantizar el registro del ciudadano en nuestra base de datos y así mismo notificar a GovCarpeta cuando es dado de alta. También se encargará de exponer servicios para dar de baja en GovCarpeta el ciudadano. Se encarga de sincronizar cualquier cambio de estado en los ciudadanos a los demás microservicios del sistema |
| BIZ02 | CitizensTransfers | Encargado de la transferencia (envio y recepción) de ciudadanos entre operadores. Se define extraer este componete del microservicio de citizens debido a la complejidad a nivel de resiliencia que debe soportar, pues tiene dependencia de múltiples componentes, tanto internos como externos |
| BIZ03 | Documents | Encargado de la gestión de negocio de los documentos cargados por el ciudadano, así como la solicitud de certificación de documentos del usuario ante GovCarpeta |
| BIZ04 | DocumentsRequests | Encargado de recibir las solicitudes de documentos certificados desde terceros para un ciudadano |
| BIZ05 | EmailDocuments | Encargado de recibir los documentos que son enviados por medio de correo electrónico a la carpeta del ciudadano. Recibe los documentos desde el MailServer y los envía al servicio de Documents |
| BIZ06 | Operators | Microservicio que entrega los recursos de cada operador requeridos para interoperar con ellos desde el front u otros microservicios en caso de que aplique  |
|BIZ07| TransferCitizenConfirmation | Encargado de recibir las peticiones desde operadores terceros cuando confirman que han realizado el registro correctamente de un ciudadano transferido desde nuestro operador|
| BIZ08 | ExternalCitizenRegister | Microservicio rest/json que recibe las solicitudes de transferencia de ciudadanos desde terceros hacia nuestro operador y encola el mensaje en el tópico ExternalCitizenToRegister |
| DB01 | Citizens | Base de datos de del microservicio Citizens |
| DB02 | Documents | Base de datos del microservicio Documents |
| DB03 | Requests | Base de datos del microservicio DocumentsRequests |
| DBC01 | Operators | Base de datos de tipo cache para almacenar el listado de operadores que son retornados por GovCarpeta |
| TOP01 | CitizenToReport | En caso de que se esté registrando un ciudadano y GovCarpeta esté fuera de operación, el registro del usuario se realiza en estado pendiente por notificar a GovCarpeta y se encalará en este tópico para su posterior notificación |
| TOP02 | CitizenToUpdate | Tópico que recibirá todos los mensajes de cambio de estado de un ciudadano para ser propagado en los demás microservicios del sistema |
| TOP03 | CitizenToRegister | Tópico que se encarga de recibir las solicitudes de registro de ciudadanos cuando el microservicio de Citizens esté fuera de operación |
| TOP04 | ExternalCitizenToRegister | Tópico que se encarga de recibir las solicitudes en estrategia pub/sub para la transferencia de ciudadanos desde operadores terceros al nuestro |
| TOP05 | CitizenToDeleteAndTransfer | Tópico de resiliencia para cuando ocurre un error en la trasferencia de ciudadanos desde nosotros a otro operador. Este está enfocado para registrar la solicitud de transferencia si el servicio de Citizens, que es el primero que se invoca, está fuera de operación.  |
| TOP06 | CitizenToTransferDocuments | Tópico de resiliencia para cuando ocurre un error en la trasferencia de ciudadanos desde nosotros a otro operador. Este está enfocado para registrar la solicitud de transferencia si el servicio de Documents está caido. Se requiere, puesto que si está caido Documents, en este punto ya se ha realizado la desvinculación desde carpeta ciudadana por medio de Citizens. En este topico se envia la solicitud de transferencia con todos los metadatos del ciudadano que deben ser enviados al operador tercero |
| TOP07 | DocumentoToCertificate | Encargado de recibir las solicitudes de certificar documentos en caso de que carpeta ciudadana o files estén caidos y se deba enviar a certificar un documento. Es un tópico de resiliencia | 
| TOP08 | TransferCitizenConfirmation| Encargado de encolar las confirmación de transferencias de ciudadanos cuando se consume el servicio TransferCitizenConfirmation |
| TOP09 | CitizenToCompleteTransfer | Tópico de resiliencia para almacenar los datos de los ciudadanos que desean ser transferidos a un operador tercero y el tercero no esté disponible para recibir la solicitud |
| WOR01 | CitizenToReportWorker | Se encarga de procesar el tópico de CitizenToReport, solicitando a Citizens que ejecute el reporte del ciudadano a GovCarpeta |
| WOR02 | CitizenToRegisterWorker | Se encarga de procesar las solicitudes de registro de ciudadanos pendiente, cuando el microservicio de Citizens entra en disponibilidad luego de una caida |
| WOR03 | TransferCitizenWorker | Encargado de procesar el topico de resiliencia CitizenToDeleteAndTransfer cuando el servicio de Citizens responda, para enviarlo a procesar en CitizensTransfers |
| WOR04 | TransferCitizenDocumentsWorker | Encargado de procesar el topico de resiliencia CitizenToTransferDocuments cuando el servicio de Documents responda, para enviarlo a procesar en CitizensTransfers |
| WOR05 | ExternalCitizenWorker | Encargado de escuchar el tópico ExternalCitizenToRegister y enviar el procesamiento de transferencias (recepción) de ciudadanos al microservicio CitizensTransfers |
| WOR06 | UpdateCitizenToDocumentsWorker | Encargado de leer el tópico que entregue los mensajes de datos que sincronizan los cambios en un ciudadano y almacenarlos en la base de datos Documents. Escucha al fan out que se exponga desde el tópico CitizenToUpdate |
| WOR07 | UpdateCitizenToRequestsWorker | Encargado de leer el tópico que entregue los mensajes de datos que sincronizan los cambios en un ciudadano y almacenarlos en la base de datos Requests. Escucha al fan out que se exponga desde el tópico CitizenToUpdate |
| WOR08 | ProcessDocumentsToCertificate | Encargado de procesar el tópico de reciliencia DocumentoToCertificate cuando el servicio dependiente se encuentre disponible |
| WOR09| TransferCitizenConfirmationWorker | Encargado de procesar la cola de confirmación de ciudadanos transferidos correctamente y consumir el servicio de Citizens para su respectiva desvinculación de la plataforma |
| WOR10 | CompleteTransferCitizenDocumentsWorker | Encargado de procesar la cola de resiliencia para transferir un ciudadano desde nuestro operador a uno tercero | 

**Servicios de identidad externos (ESI)**

| **Identificador** | **Nombre**                                 | **Descripción**                                                                                                                                   |
|-------------------|--------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| ESI01 | IdentityService | Sistema federado de identidad para gestionar la autenticación y generación de sesiones de usuario (tokens). También expone el servicio de JWK para la validación de los tokens de sesión por medio del API Gateway |

**Servicios técnicos (TSV)**

| **Identificador** | **Nombre**                                 | **Descripción**                                                                                                                                   |
|-------------------|--------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| TSV01 | Files | Servicio encargado de la integración concreta con el sistema de almacenamiento de documentos |
| TSV02 | EmailServer | Servidor de email propio para la recepción de correos a los que los ciudadanos envían los documentos para su carpeta |
| TSV03 | EmailService | Servicio que lee el tópico donde se encolan las solicitudes de envío de mensajes por medio de correo electrónico. Se encarga de enviar los correos por medio de un proveedor externo |
| TOP07 | SendEmailNotification | Tópico que recibe las solicitudes internas de envío de correos electrónicos |

**Servicios externos (ESV)**

| **Identificador** | **Nombre**                                 | **Descripción**                                                                                                                                   |
|-------------------|--------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| ESV01 | ThirdPartyOperator | Operadores de carpeta ciudadana terceros |
| ESV02 | GovCarpeta | Operador del estado GovCarpeta |
| ESV03 | FileStorageService | Servicio de almacenamiento de documentos |
| ESV04 | EmailServiceProvider | Proveedor de envío de correos electrónicos |

**Otras siglas**
| **Sigla** | **Nombre**                                 |
|-------------------|--------------------------------------------|
| TOP | Tópico |
| WOR | Worker |
| DB | Base de datos |
| DBC | Base de datos de tipo cache |