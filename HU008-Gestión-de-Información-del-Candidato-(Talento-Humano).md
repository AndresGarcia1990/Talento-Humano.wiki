### HU008 Gestión de Información del Candidato (Talento Humano)

| Campo | Información |
| -- | -- |
| **Autor:** | @TalentoHumano - 13/09/2024 |
| **Nombre:** | Gestión de Información del Candidato | 
| **Descripción:** | Como miembro del departamento de Talento Humano, quiero ingresar y gestionar la información del candidato seleccionado, para tener toda la información necesaria para el proceso de contratación. |
| **Datos entrada:** | Información del candidato |
| **Datos salida:** | Información del candidato gestionada |
| **Actor:** | Miembro del departamento de Talento Humano |
| **Requerimiento base:** | RQ-08 |
| **Precondiciones:** | Candidato seleccionado |
| **Postcondiciones:** | Información del candidato registrada y gestionada |
| **Mockup:** | N/A |

**Flujo**  
| Actor | Sistema |
|-------|---------|
| El miembro del departamento de Talento Humano accede al formulario de gestión de información del candidato | |
| | Muestra el formulario de gestión de información del candidato |
| El miembro del departamento de Talento Humano ingresa y guarda la información del candidato | |
| | Guarda la información en la base de datos y envía una notificación de confirmación |

**Excepciones**  
| Paso | Solución |
|------|----------|
| Error al guardar la información del candidato | Mostrar un mensaje de error y permitir reintentar |