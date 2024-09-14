### HU014 Planificación de Inducción (Formación y Desarrollo)

| Campo | Información |
| -- | -- |
| **Autor:** | @FormaciónDesarrollo - 13/09/2024 |
| **Nombre:** | Planificación de Inducción | 
| **Descripción:** | Como miembro del área de formación y desarrollo, quiero planificar y gestionar el proceso de inducción del nuevo empleado, para asegurarme de que el nuevo empleado se integra correctamente. |
| **Datos entrada:** | Información del nuevo empleado |
| **Datos salida:** | Plan de inducción creado |
| **Actor:** | Miembro del área de formación y desarrollo |
| **Requerimiento base:** | RQ-17 |
| **Precondiciones:** | Nuevo empleado contratado |
| **Postcondiciones:** | Plan de inducción implementado |
| **Mockup:** | N/A |

**Flujo**  
| Actor | Sistema |
|-------|---------|
| El miembro del área de formación y desarrollo accede a la información del nuevo empleado | |
| | Muestra la información del nuevo empleado |
| El miembro del área de formación y desarrollo planifica y gestiona el proceso de inducción | |
| | Guarda el plan de inducción en la base de datos y envía una notificación de confirmación |

**Excepciones**  
| Paso | Solución |
|------|----------|
| Error al guardar el plan de inducción | Mostrar un mensaje de error y permitir reintentar |
