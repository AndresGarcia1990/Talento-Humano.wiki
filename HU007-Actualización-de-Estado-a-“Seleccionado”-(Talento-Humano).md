### HU007 Actualización de Estado a “Seleccionado” (Talento Humano)

| Campo | Información |
| -- | -- |
| **Autor:** | @TalentoHumano - 13/09/2024 |
| **Nombre:** | Actualización de Estado a “Seleccionado” | 
| **Descripción:** | Como miembro del departamento de Talento Humano, quiero actualizar el estado de una solicitud a “Seleccionado” una vez que el candidato ha sido elegido, para que el área de contratación pueda proceder con el proceso. |
| **Datos entrada:** | Solicitud de personal, información del candidato |
| **Datos salida:** | Estado de la solicitud actualizado a “Seleccionado” |
| **Actor:** | Miembro del departamento de Talento Humano |
| **Requerimiento base:** | RQ-07 |
| **Precondiciones:** | Candidato seleccionado |
| **Postcondiciones:** | Estado de la solicitud actualizado |
| **Mockup:** | N/A |

**Flujo**  
| Actor | Sistema |
|-------|---------|
| El miembro del departamento de Talento Humano accede a la solicitud de personal | |
| | Muestra la información de la solicitud y del candidato |
| El miembro del departamento de Talento Humano actualiza el estado de la solicitud a “Seleccionado” | |
| | Guarda el nuevo estado en la base de datos y envía una notificación al área de contratación |

**Excepciones**  
| Paso | Solución |
|------|----------|
| Error al actualizar el estado de la solicitud | Mostrar un mensaje de error y permitir reintentar |