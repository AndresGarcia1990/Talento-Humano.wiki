### HU002 Ver Estado de Solicitud

| Campo | Información |
| -- | -- |
| **Autor:** | @Empleado - 13/09/2024 |
| **Nombre:** | Ver Estado de Solicitud | 
| **Descripción:** | Como solicitante, quiero poder ver el estado de mi solicitud en tiempo real, para saber en qué etapa del proceso se encuentra. |
| **Datos entrada:** | N/A |
| **Datos salida:** | Estado de la solicitud |
| **Actor:** | Solicitante |
| **Requerimiento base:** | RQ-02 |
| **Precondiciones:** | Solicitud existente |
| **Postcondiciones:** | N/A |
| **Mockup:** | N/A |

**Flujo**  
| Actor | Sistema |
|-------|---------|
| El solicitante accede a la sección de estado de solicitudes | |
| | Consulta el estado actual de la solicitud en la base de datos |
| | Muestra el estado de la solicitud al solicitante |

**Excepciones**  
| Paso | Solución |
|------|----------|
| Error al consultar el estado | Mostrar un mensaje de error y permitir reintentar |