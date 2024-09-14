### HU006 Evaluación de Solicitudes (Talento Humano)

| Campo | Información |
| -- | -- |
| **Autor:** | @TalentoHumano - 13/09/2024 |
| **Nombre:** | Evaluación de Solicitudes | 
| **Descripción:** | Como miembro del departamento de Talento Humano, quiero evaluar y priorizar las solicitudes de personal, para asegurarme de que las vacantes más urgentes se cubren primero. |
| **Datos entrada:** | Solicitudes de personal |
| **Datos salida:** | Solicitudes evaluadas y priorizadas |
| **Actor:** | Miembro del departamento de Talento Humano |
| **Requerimiento base:** | RQ-06 |
| **Precondiciones:** | Solicitudes recibidas |
| **Postcondiciones:** | Solicitudes evaluadas y priorizadas |
| **Mockup:** | N/A |

**Flujo**  
| Actor | Sistema |
|-------|---------|
| El miembro del departamento de Talento Humano accede a la lista de solicitudes de personal | |
| | Muestra la lista de solicitudes de personal |
| El miembro del departamento de Talento Humano evalúa y prioriza las solicitudes | |
| | Actualiza el estado de las solicitudes en la base de datos |

**Excepciones**  
| Paso | Solución |
|------|----------|
| Error al actualizar el estado de las solicitudes | Mostrar un mensaje de error y permitir reintentar |