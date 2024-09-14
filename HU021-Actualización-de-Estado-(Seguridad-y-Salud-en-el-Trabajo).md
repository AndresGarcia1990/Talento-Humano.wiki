### HU021 Actualización de Estado (Seguridad y Salud en el Trabajo)

| Campo | Información |
| -- | -- |
| **Autor:** | @SeguridadSalud - 13/09/2024 |
| **Nombre:** | Actualización de Estado | 
| **Descripción:** | Como miembro del área de seguridad y salud en el trabajo, quiero confirmar la realización de evaluaciones y actualizar el estado en la aplicación, para que las demás áreas sepan que el nuevo empleado ha pasado las evaluaciones de seguridad. |
| **Datos entrada:** | Información de evaluación de riesgos |
| **Datos salida:** | Estado de evaluación de riesgos actualizado |
| **Actor:** | Miembro del área de seguridad y salud en el trabajo |
| **Requerimiento base:** | RQ-27 |
| **Precondiciones:** | Evaluación de riesgos realizada |
| **Postcondiciones:** | Estado de evaluación de riesgos actualizado |
| **Mockup:** | N/A |

**Flujo**  
| Actor | Sistema |
|-------|---------|
| El miembro del área de seguridad y salud en el trabajo verifica la evaluación de riesgos realizada | |
| | Actualiza el estado de la evaluación de riesgos en la aplicación |
| | Envía una notificación a las áreas correspondientes sobre la actualización del estado |

**Excepciones**  
| Paso | Solución |
|------|----------|
| Error al actualizar el estado de la evaluación de riesgos | Mostrar un mensaje de error y permitir reintentar |
