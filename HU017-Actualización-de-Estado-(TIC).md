### HU017 Actualización de Estado (TIC)

| Campo | Información |
| -- | -- |
| **Autor:** | @TIC - 13/09/2024 |
| **Nombre:** | Actualización de Estado | 
| **Descripción:** | Como miembro del área de TIC, quiero confirmar la configuración de accesos y actualizar el estado en la aplicación, para que las demás áreas sepan que el nuevo empleado tiene los accesos necesarios. |
| **Datos entrada:** | Información de configuración de accesos |
| **Datos salida:** | Estado de accesos actualizado |
| **Actor:** | Miembro del área de TIC |
| **Requerimiento base:** | RQ-21 |
| **Precondiciones:** | Accesos configurados |
| **Postcondiciones:** | Estado de accesos actualizado |
| **Mockup:** | N/A |

**Flujo**  
| Actor | Sistema |
|-------|---------|
| El miembro del área de TIC verifica la configuración de accesos | |
| | Actualiza el estado de los accesos en la aplicación |
| | Envía una notificación a las áreas correspondientes sobre la actualización del estado |

**Excepciones**  
| Paso | Solución |
|------|----------|
| Error al actualizar el estado de los accesos | Mostrar un mensaje de error y permitir reintentar |
