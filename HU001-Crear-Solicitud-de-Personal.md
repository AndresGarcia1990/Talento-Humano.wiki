### HU001 Crear Solicitud de Personal

| Campo | Información |
| -- | -- |
| **Autor:** | @Empleado - 13/09/2024 |
| **Nombre:** | Crear Solicitud de Personal | 
| **Descripción:** | Como solicitante, quiero poder crear una solicitud de personal, para cubrir una vacante en mi área. |
| **Datos entrada:** | N/A |
| **Datos salida:** | Solicitud de personal creada |
| **Actor:** | Solicitante |
| **Requerimiento base:** | RQ-01 |
| **Precondiciones: ** | N/A |
| **Postcondiciones:** | Solicitud creada y enviada |
| **Mockup:** | N/A |

**Flujo**  
| Actor | Sistema |
|-------|---------|
| El solicitante accede al formulario de solicitud de personal | |
| | Muestra el formulario de solicitud de personal |
| El solicitante completa y envía el formulario | |
| | Guarda la solicitud en la base de datos y envía una notificación de confirmación |

**Excepciones**  
| Paso | Solución |
|------|----------|
| Error al guardar la solicitud | Mostrar un mensaje de error y permitir reintentar |


