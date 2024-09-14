### HU023 Actualización de Estado (Nómina)

| Campo | Información |
| -- | -- |
| **Autor:** | @Nómina - 13/09/2024 |
| **Nombre:** | Actualización de Estado | 
| **Descripción:** | Como miembro del área de nómina, quiero confirmar el registro en nómina y actualizar el estado en la aplicación, para que las demás áreas sepan que el nuevo empleado está registrado en nómina. |
| **Datos entrada:** | Información del nuevo empleado registrada |
| **Datos salida:** | Estado de registro en nómina actualizado |
| **Actor:** | Miembro del área de nómina |
| **Requerimiento base:** | RQ-30 |
| **Precondiciones:** | Información del nuevo empleado registrada en el sistema de nómina |
| **Postcondiciones:** | Estado de registro en nómina actualizado |
| **Mockup:** | N/A |

**Flujo**  
| Actor | Sistema |
|-------|---------|
| El miembro del área de nómina verifica la información registrada del nuevo empleado | |
| | Actualiza el estado de registro en nómina en la aplicación |
| | Envía una notificación a las áreas correspondientes sobre la actualización del estado |

**Excepciones**  
| Paso | Solución |
|------|----------|
| Error al actualizar el estado de registro en nómina | Mostrar un mensaje de error y permitir reintentar |
