### HU015 Actualización de Estado (Formación y Desarrollo)

| Campo | Información |
| -- | -- |
| **Autor:** | @FormaciónDesarrollo - 13/09/2024 |
| **Nombre:** | Actualización de Estado | 
| **Descripción:** | Como miembro del área de formación y desarrollo, quiero actualizar el estado de la inducción en la aplicación, para que las demás áreas sepan que el proceso de inducción está en marcha. |
| **Datos entrada:** | Información del proceso de inducción |
| **Datos salida:** | Estado de la inducción actualizado |
| **Actor:** | Miembro del área de formación y desarrollo |
| **Requerimiento base:** | RQ-18 |
| **Precondiciones:** | Proceso de inducción planificado |
| **Postcondiciones:** | Estado de la inducción actualizado |
| **Mockup:** | N/A |

**Flujo**  
| Actor | Sistema |
|-------|---------|
| El miembro del área de formación y desarrollo accede a la información del proceso de inducción | |
| | Muestra la información del proceso de inducción |
| El miembro del área de formación y desarrollo actualiza el estado de la inducción en la aplicación | |
| | Guarda el nuevo estado en la base de datos y envía una notificación a las áreas correspondientes |

**Excepciones**  
| Paso | Solución |
|------|----------|
| Error al actualizar el estado de la inducción | Mostrar un mensaje de error y permitir reintentar |
