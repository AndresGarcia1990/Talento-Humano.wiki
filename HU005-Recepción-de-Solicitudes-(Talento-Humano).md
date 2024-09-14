### HU005 Recepción de Solicitudes (Talento Humano)

| Campo | Información |
| -- | -- |
| **Autor:** | @TalentoHumano - 13/09/2024 |
| **Nombre:** | Recepción de Solicitudes | 
| **Descripción:** | Como miembro del departamento de Talento Humano, quiero recibir notificaciones de nuevas solicitudes, para poder gestionarlas rápidamente. |
| **Datos entrada:** | N/A |
| **Datos salida:** | Notificaciones de nuevas solicitudes recibidas |
| **Actor:** | Miembro del departamento de Talento Humano |
| **Requerimiento base:** | RQ-05 |
| **Precondiciones:** | N/A |
| **Postcondiciones:** | Solicitudes recibidas y notificadas |
| **Mockup:** | N/A |

**Flujo**  
| Actor | Sistema |
|-------|---------|
| El sistema detecta una nueva solicitud de personal | |
| | Envía una notificación al miembro del departamento de Talento Humano sobre la nueva solicitud |

**Excepciones**  
| Paso | Solución |
|------|----------|
| Error al enviar la notificación | Reintentar el envío de la notificación |