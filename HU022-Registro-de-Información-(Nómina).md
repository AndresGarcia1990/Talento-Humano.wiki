### HU022 Registro de Información (Nómina)

| Campo | Información |
| -- | -- |
| **Autor:** | @Nómina - 13/09/2024 |
| **Nombre:** | Registro de Información | 
| **Descripción:** | Como miembro del área de nómina, quiero registrar la información del nuevo empleado en el sistema de nómina, para asegurarme de que recibe su salario correctamente. |
| **Datos entrada:** | Información del nuevo empleado |
| **Datos salida:** | Información registrada en el sistema de nómina |
| **Actor:** | Miembro del área de nómina |
| **Requerimiento base:** | RQ-29 |
| **Precondiciones:** | Nuevo empleado contratado |
| **Postcondiciones:** | Información del nuevo empleado registrada en el sistema de nómina |
| **Mockup:** | N/A |

**Flujo**  
| Actor | Sistema |
|-------|---------|
| El miembro del área de nómina recibe la información del nuevo empleado | |
| | Muestra el formulario de registro en el sistema de nómina |
| El miembro del área de nómina ingresa y guarda la información del nuevo empleado | |
| | Guarda la información en la base de datos y envía una notificación de confirmación |

**Excepciones**  
| Paso | Solución |
|------|----------|
| Error al registrar la información del nuevo empleado | Mostrar un mensaje de error y permitir reintentar |
