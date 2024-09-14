### HU016 Configuración de Accesos (TIC)

| Campo | Información |
| -- | -- |
| **Autor:** | @TIC - 13/09/2024 |
| **Nombre:** | Configuración de Accesos | 
| **Descripción:** | Como miembro del área de TIC, quiero configurar los accesos a los diferentes sistemas y herramientas necesarias para el nuevo empleado, para que pueda empezar a trabajar y actualizar el estado de mi gestión como tic. |
| **Datos entrada:** | Información del nuevo empleado, sistemas y herramientas requeridas |
| **Datos salida:** | Accesos configurados |
| **Actor:** | Miembro del área de TIC |
| **Requerimiento base:** | RQ-20 |
| **Precondiciones:** | Nuevo empleado contratado y sistemas identificados |
| **Postcondiciones:** | Accesos configurados y confirmados |
| **Mockup:** | N/A |

**Flujo**  
| Actor | Sistema |
|-------|---------|
| El miembro del área de TIC recibe la información del nuevo empleado y los sistemas requeridos | |
| | Muestra la lista de sistemas y herramientas requeridas |
| El miembro del área de TIC configura los accesos necesarios | |
| | Guarda la configuración en la base de datos y envía una notificación de confirmación |

**Excepciones**  
| Paso | Solución |
|------|----------|
| Error al configurar los accesos | Mostrar un mensaje de error y permitir reintentar |
