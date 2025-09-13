|ID|Requrimientos Funcionales (descripcion)|
|-|-|
|RF-1|Registro de Usuarios:La plataforma deberá permitir que cualquier ciudadano pueda crear una cuenta nueva proporcionando su información de identificación como el nombre, número de identificación, correo electrónico y contraseña. El sistema debe validar que los datos ingresados sean correctos y almacenar la cuenta creada para permitir el inicio de sesion posteriormente.
|RF-2|Radicación de Solicitudes: Los usuarios deben poder iniciar nuevos trámites, seleccionando el tipo de servicio requerido.|
|RF-3|Carga de Documentos:La plataforma deberá permitir que el usuario adjunte documentos escaneados en formato PDF o JPEG como soporte de la solicitud en trámite. El sistema debe validar el formato y tamaño de los archivos antes de guardarlos en el servidor|
|RF-4|Consulta de Estado: Los usuarios deben poder ver el estado actual de sus trámites por ejemplo: "En revisión", "Aprobado", "Rechazado"|
|RF-5|Notificaciones: El sistema debe enviar una notificación al usuario a través de correo electrónico o SMS cada vez que se registre un cambio en el estado de su trámite. La notificación debe incluir el nuevo estado de la solicitud|

|ID|Requerimientos no Funcionales (descripcion)|
|-|-|
|RNF-1|El sistema debe soportar picos de demanda como lo son los periodos de los primeros días de pago de impuestos, esto sin degradar el rendimiento.|
|RNF-2|La plataforma debe ser intuitiva y fácil de usar para ciudadanos con distintos niveles de alfabetización digital.|
|RNF-3|Toda la información personal y documentación debe estar cifrada y protegida contra accesos no autorizados.|
|RNF-4|El tiempo de respuesta para cargar una solicitud y consultar su estado debe ser menor o igual a 3 segundos.|
|RNF-5|La arquitectura del sistema debe estar diseñada para permitir la integración con los sistemas que ya existenten de la alcaldía mediante APIs o conectores estándar.|

