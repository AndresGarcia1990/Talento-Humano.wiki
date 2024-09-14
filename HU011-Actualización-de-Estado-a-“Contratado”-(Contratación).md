### HU011 Actualización de Estado a “Contratado” (Contratación)

| Campo | Información |
| -- | -- |
| **Autor:** | @Contratación - 13/09/2024 |
| **Nombre:** | Actualización de Estado a “Contratado” | 
| **Descripción:** | Como miembro del área de contratación, quiero actualizar el estado de una solicitud a “Contratado” una vez que el candidato ha firmado el contrato, para que las áreas involucradas puedan gestionar el ingreso del nuevo empleado. |
| **Datos entrada:** | Solicitud de personal, contrato firmado |
| **Datos salida:** | Estado de la solicitud actualizado a “Contratado” |
| **Actor:** | Miembro del área de contratación |
| **Requerimiento base:** | RQ-12 |
| **Precondiciones:** | Contrato firmado por el candidato |
| **Postcondiciones:** | Estado de la solicitud actualizado a “Contratado” |
| **Mockup:** | N/A |

**Flujo**  
| Actor | Sistema |
|-------|---------|
| El miembro del área de contratación accede a la solicitud de personal y al contrato firmado | |
| | Muestra la información de la solicitud y el contrato firmado |
| El miembro del área de contratación actualiza el estado de la solicitud a “Contratado” | |
| | Guarda el nuevo estado en la base de datos y envía una notificación a las áreas involucradas |

**Excepciones**  
| Paso | Solución |
|------|----------|
| Error al actualizar el estado de la solicitud | Mostrar un mensaje de error y permitir reintentar |
