### HU004 Recibir Notificaciones

| Campo | Información |
| -- | -- |
| **Autor:** | @Empleado - 13/09/2024 |
| **Nombre:** | Recibir Notificaciones | 
| **Descripción:** | Como solicitante, quiero recibir notificaciones sobre cambios en el estado de mi solicitud, para estar informado de cualquier actualización. |
| **Datos entrada:** | N/A |
| **Datos salida:** | Notificaciones enviadas |
| **Actor:** | Solicitante |
| **Requerimiento base:** | RQ-04 |
| **Precondiciones:** | Solicitud existente |
| **Postcondiciones:** | N/A |
| **Mockup:** | N/A |

**Flujo**  
| Actor | Sistema |
|-------|---------|
| | Detecta cambios en el estado de la solicitud |
| | Envía una notificación al solicitante sobre el cambio de estado |

**Excepciones**  
| Paso | Solución |
|------|----------|
| Error al enviar la notificación | Reintentar el envío de la notificación |