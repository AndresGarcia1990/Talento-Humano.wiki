### HU009 Recepción de Candidatos Seleccionados (Contratación)

| Campo | Información |
| -- | -- |
| **Autor:** | @Contratación - 13/09/2024 |
| **Nombre:** | Recepción de Candidatos Seleccionados | 
| **Descripción:** | Como miembro del área de contratación, quiero recibir información de los candidatos seleccionados por Talento Humano, para iniciar el proceso de contratación. |
| **Datos entrada:** | Información del candidato seleccionado |
| **Datos salida:** | Información del candidato recibida |
| **Actor:** | Miembro del área de contratación |
| **Requerimiento base:** | RQ-10 |
| **Precondiciones:** | Candidato seleccionado por Talento Humano |
| **Postcondiciones:** | Información del candidato recibida y lista para el proceso de contratación |
| **Mockup:** | N/A |

**Flujo**  
| Actor | Sistema |
|-------|---------|
| El miembro del área de contratación recibe la información del candidato seleccionado | |
| | Muestra la información del candidato en el sistema |
| | Confirma la recepción de la información y notifica al miembro del área de contratación |

**Excepciones**  
| Paso | Solución |
|------|----------|
| Error al recibir la información del candidato | Mostrar un mensaje de error y permitir reintentar |