### HU010 Proceso de Contratación (Contratación)

| Campo | Información |
| -- | -- |
| **Autor:** | @Contratación - 13/09/2024 |
| **Nombre:** | Proceso de Contratación | 
| **Descripción:** | Como miembro del área de contratación, quiero gestionar el proceso de contratación, incluyendo la firma de contratos, para formalizar la incorporación del nuevo empleado. |
| **Datos entrada:** | Información del candidato seleccionado, contrato |
| **Datos salida:** | Contrato firmado, proceso de contratación completado |
| **Actor:** | Miembro del área de contratación |
| **Requerimiento base:** | RQ-11 |
| **Precondiciones:** | Candidato seleccionado y contrato preparado |
| **Postcondiciones:** | Candidato contratado y contrato firmado |
| **Mockup:** | N/A |

**Flujo**  
| Actor | Sistema |
|-------|---------|
| El miembro del área de contratación accede a la información del candidato y al contrato | |
| | Muestra la información del candidato y el contrato |
| El miembro del área de contratación gestiona la firma del contrato con el candidato | |
| | Guarda el contrato firmado en la base de datos y actualiza el estado de la solicitud a “Contratado” |

**Excepciones**  
| Paso | Solución |
|------|----------|
| Error al guardar el contrato firmado | Mostrar un mensaje de error y permitir reintentar |
