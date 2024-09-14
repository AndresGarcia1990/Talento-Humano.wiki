### HU018 Asignación de Recursos (Dotación)

| Campo | Información |
| -- | -- |
| **Autor:** | @Dotación - 13/09/2024 |
| **Nombre:** | Asignación de Recursos | 
| **Descripción:** | Como miembro del área de dotación, quiero gestionar la asignación de recursos físicos (como equipos y materiales) para el nuevo empleado, para asegurarme de que tiene todo lo necesario para su trabajo. |
| **Datos entrada:** | Información del nuevo empleado, lista de recursos necesarios |
| **Datos salida:** | Recursos asignados |
| **Actor:** | Miembro del área de dotación |
| **Requerimiento base:** | RQ-23 |
| **Precondiciones:** | Nuevo empleado contratado y lista de recursos identificada |
| **Postcondiciones:** | Recursos asignados y confirmados |
| **Mockup:** | N/A |

**Flujo**  
| Actor | Sistema |
|-------|---------|
| El miembro del área de dotación recibe la información del nuevo empleado y la lista de recursos necesarios | |
| | Muestra la lista de recursos necesarios |
| El miembro del área de dotación gestiona la asignación de los recursos | |
| | Guarda la información en la base de datos y envía una notificación de confirmación |

**Excepciones**  
| Paso | Solución |
|------|----------|
| Error al asignar los recursos | Mostrar un mensaje de error y permitir reintentar |
