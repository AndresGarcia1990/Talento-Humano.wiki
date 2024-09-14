### HU019 Actualización de Estado (Dotación)

| Campo | Información |
| -- | -- |
| **Autor:** | @Dotación - 13/09/2024 |
| **Nombre:** | Actualización de Estado | 
| **Descripción:** | Como miembro del área de dotación, quiero confirmar la entrega de recursos y actualizar el estado en la aplicación, para que las demás áreas sepan que el nuevo empleado tiene los recursos necesarios. |
| **Datos entrada:** | Información de entrega de recursos |
| **Datos salida:** | Estado de entrega de recursos actualizado |
| **Actor:** | Miembro del área de dotación |
| **Requerimiento base:** | RQ-24 |
| **Precondiciones:** | Recursos asignados |
| **Postcondiciones:** | Estado de entrega de recursos actualizado |
| **Mockup:** | N/A |

**Flujo**  
| Actor | Sistema |
|-------|---------|
| El miembro del área de dotación verifica la entrega de recursos | |
| | Actualiza el estado de la entrega de recursos en la aplicación |
| | Envía una notificación a las áreas correspondientes sobre la actualización del estado |

**Excepciones**  
| Paso | Solución |
|------|----------|
| Error al actualizar el estado de la entrega de recursos | Mostrar un mensaje de error y permitir reintentar |
