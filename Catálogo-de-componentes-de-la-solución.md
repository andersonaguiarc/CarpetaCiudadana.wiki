##Catálogo de componentes de Carpeta Ciudadana

**FrontEnd**

| **Identificador** | **Nombre**                                 | **Descripción**                                                                                                                                   |
|-------------------|--------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| FE01 | Aplicación web | Aplicación web que consolida las funcionalidades de interfaz gráfica y experiencia de usuario |

**Seguridad**

| **Identificador** | **Nombre**                                 | **Descripción**                                                                                                                                   |
|-------------------|--------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| SEC01 | AuthMicroservice | Microservicio encargado de gestionar el registro, inicio de sesión y logout del usuario ante el proveedor federado de identidad |
| SEC02 | ApiGateway | Encargado de recibir todas las peticiones que vienen desde una aplicación externa, validar la autenticidad de la petición por medio del servicio JWK expuesto por el sistema federado de identidad y transcender dicha petición al recurso que se dirija |

**Servicios de experiencia**

| **Identificador** | **Nombre**                                 | **Descripción**                                                                                                                                   |
|-------------------|--------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| EXP01 | RegistrationsExperience | Servicio que se encarga de recibir la solicitud de registro de un ciudadano desde el frontend, el cual orquesta que se registre el ciudadano en el sistema de identidad federado por medio del servicio AuthMicroservice y que se registre el ciudadano en nuestro sistema por medio del servicio Citizens |

** Servicios de negocio **

| **Identificador** | **Nombre**                                 | **Descripción**                                                                                                                                   |
|-------------------|--------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| BIZ01 | Citizens | Servicio encargado de la gestión de ciudadanos. Deberá garantizar el registro del ciudadano en nuestra base de datos y así mismo notificar a GovCarpeta cuando es dado de alta. También se encargará de exponer servicios para dar de baja en GovCarpeta el ciudadano. Se encarga de sincronizar cualquier cambio de estado en los ciudadanos a los demás microservicios del sistema |
| BIZ02 | CitizensTransfers | Encargado de la transferencia (envio y recepción) de ciudadanos entre operadores. Se define extraer este componete del microservicio de citizens debido a la complejidad a nivel de resiliencia que debe soportar, pues tiene dependencia de múltiples componentes, tanto internos como externos |
| BIZ03 | Documents | Encargado de la gestión de negocio de los documentos cargados por el ciudadano, así como la solicitud de certificación de documentos del usuario ante GovCarpeta |
| BIZ04 | DocumentsRequests | Encargado de recibir las solicitudes de documentos certificados desde terceros para un ciudadano |
| BIZ05 | EmailDocuments | Encargado de recibir los documentos que son enviados por medio de correo electrónico a la carpeta del ciudadano. Recibe los documentos desde el MailServer y los envía al servicio de Documents |

| DB01 | Citizens | Base de datos de del microservicio Citizens |
|  |  |  |
|  |  |  |
|  |  |  |

| WOR01 | CitizenToReportWorker | Se encarga de procesar el tópico de CitizenToReport, solicitando a Citizens que ejecute el reporte del ciudadano a GovCarpeta |
| WOR02 | CitizenToRegisterWorker | Se encarga de procesar las solicitudes de registro de ciudadanos pendiente, cuando el microservicio de Citizens entra en disponibilidad luego de una caida |

| TOP01 | CitizenToReport | En caso de que se esté registrando un ciudadano y GovCarpeta esté fuera de operación, el registro del usuario se realiza en estado pendiente por notificar a GovCarpeta y se encalará en este tópico para su posterior notificación |
| TOP02 | CitizenToUpdate | Tópico que recibirá todos los mensajes de cambio de estado de un ciudadano para ser propagado en los demás microservicios del sistema |
| TOP03 | CitizenToRegister | Tópico que se encarga de recibir las solicitudes de registro de ciudadanos cuando el microservicio de Citizens esté fuera de operación |

|  |  |  |
|  |  |  |
|  |  |  |
|  |  |  |

**  **

| **Identificador** | **Nombre**                                 | **Descripción**                                                                                                                                   |
|-------------------|--------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
|  |  |  |

**  **

| **Identificador** | **Nombre**                                 | **Descripción**                                                                                                                                   |
|-------------------|--------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
|  |  |  |