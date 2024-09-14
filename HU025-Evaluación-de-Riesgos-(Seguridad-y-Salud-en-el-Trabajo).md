### HU025 Evaluación de Riesgos (Seguridad y Salud en el Trabajo)

| Campo | Información |
| -- | -- |
| **Autor:** | @SeguridadSalud - 13/09/2024 |
| **Nombre:** | Evaluación de Riesgos | 
| **Descripción:** | Como miembro del área de seguridad y salud en el trabajo, quiero realizar evaluaciones de riesgos y gestionar la seguridad del nuevo empleado, para asegurarme de que trabaja en un entorno seguro. |
| **Datos entrada:** | Información del nuevo empleado, condiciones del entorno de trabajo |
| **Datos salida:** | Evaluación de riesgos realizada |
| **Actor:** | Miembro del área de seguridad y salud en el trabajo |
| **Requerimiento base:** | RQ-26 |
| **Precondiciones:** | Nuevo empleado contratado y condiciones del entorno de trabajo identificadas |
| **Postcondiciones:** | Evaluación de riesgos completada y registrada |
| **Mockup:** | N/A |

**Flujo**  
| Actor | Sistema |
|-------|---------|
| El miembro del área de seguridad y salud en el trabajo recibe la información del nuevo empleado y las condiciones del entorno de trabajo | |
| | Muestra la información del entorno de trabajo |
| El miembro del área de seguridad y salud en el trabajo realiza la evaluación de riesgos | |
| | Guarda la evaluación en la base de datos y envía una notificación de confirmación |

**Excepciones**  
| Paso | Solución |
|------|----------|
| Error al realizar la evaluación de riesgos | Mostrar un mensaje de error y permitir reintentar |
