### HU003 Editar Solicitud

| Campo | Información |
| -- | -- |
| **Autor:** | @Empleado - 13/09/2024 |
| **Nombre:** | Editar Solicitud | 
| **Descripción:** | Como solicitante, quiero poder editar mi solicitud antes de que sea procesada, para asegurarme de que toda la información es correcta. |
| **Datos entrada:** | N/A |
| **Datos salida:** | Solicitud actualizada |
| **Actor:** | Solicitante |
| **Requerimiento base:** | RQ-03 |
| **Precondiciones:** | Solicitud existente y no procesada |
| **Postcondiciones:** | Solicitud actualizada |
| **Mockup:** | N/A |

**Flujo**  
| Actor | Sistema |
|-------|---------|
| El solicitante accede a la solicitud que desea editar | |
| | Muestra el formulario de edición de la solicitud |
| El solicitante realiza los cambios y guarda la solicitud | |
| | Actualiza la solicitud en la base de datos y envía una notificación de confirmación |

**Excepciones**  
| Paso | Solución |
|------|----------|
| Error al actualizar la solicitud | Mostrar un mensaje de error y permitir reintentar |