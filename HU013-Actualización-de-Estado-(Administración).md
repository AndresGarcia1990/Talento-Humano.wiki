### HU013 Actualización de Estado (Administración)

| Campo | Información |
| -- | -- |
| **Autor:** | @Administración - 13/09/2024 |
| **Nombre:** | Actualización de Estado | 
| **Descripción:** | Como miembro del área de administración, quiero confirmar la recepción de la documentación y actualizar el estado en la aplicación, para que las demás áreas sepan que la documentación está completa. |
| **Datos entrada:** | Documentación del nuevo empleado |
| **Datos salida:** | Estado de la documentación actualizado |
| **Actor:** | Miembro del área de administración |
| **Requerimiento base:** | RQ-15 |
| **Precondiciones:** | Documentación del nuevo empleado recibida |
| **Postcondiciones:** | Estado de la documentación actualizado |
| **Mockup:** | N/A |

**Flujo**  
| Actor | Sistema |
|-------|---------|
| El miembro del área de administración verifica la documentación recibida | |
| | Actualiza el estado de la documentación en la aplicación |
| | Envía una notificación a las áreas correspondientes sobre la actualización del estado |

**Excepciones**  
| Paso | Solución |
|------|----------|
| Error al actualizar el estado de la documentación | Mostrar un mensaje de error y permitir reintentar |
