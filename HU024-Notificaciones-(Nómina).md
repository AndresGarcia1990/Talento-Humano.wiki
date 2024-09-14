### HU024 Notificaciones (Nómina)

| Campo | Información |
| -- | -- |
| **Autor:** | @Nómina - 13/09/2024 |
| **Nombre:** | Notificaciones | 
| **Descripción:** | Como miembro del área de nómina, quiero enviar notificaciones al nuevo empleado y a las áreas correspondientes sobre el registro en nómina, para mantener a todos informados sobre el estado del registro. |
| **Datos entrada:** | Información del nuevo empleado registrada |
| **Datos salida:** | Notificaciones enviadas |
| **Actor:** | Miembro del área de nómina |
| **Requerimiento base:** | RQ-31 |
| **Precondiciones:** | Información del nuevo empleado registrada en el sistema de nómina |
| **Postcondiciones:** | Notificaciones enviadas |
| **Mockup:** | N/A |

**Flujo**  
| Actor | Sistema |
|-------|---------|
| El miembro del área de nómina verifica la información registrada del nuevo empleado | |
| | Genera las notificaciones correspondientes |
| | Envía las notificaciones al nuevo empleado y a las áreas correspondientes |

**Excepciones**  
| Paso | Solución |
|------|----------|
| Error al enviar las notificaciones | Mostrar un mensaje de error y permitir reintentar |
