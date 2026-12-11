# 8. Propuesta de rediseño e iteración

> **Alcance:** Las imágenes son representaciones de propuestas, no evidencia de implementación ni capturas exactas del diseño original.

A partir de los hallazgos priorizados se proponen cambios concretos que mantienen la estructura del registro guiado. La intención es mejorar lo que ya existe, sin incorporar pasos innecesarios. La iteración consiste en evaluar, priorizar, rediseñar y volver a comprobar el resultado (Gothelf & Seiden, 2021, como se citó en Méndez Alegría, 2026).

## 8.1. Propuestas de mejora

**Tabla 16**

Relación entre hallazgos, cambios y evidencia.

| Orden / ID | Cambio propuesto | Evidencia y justificación |
| --- | --- | --- |
| 1 / HA02 | Mostrar una cruz y la palabra «falta» en requisitos incumplidos después de validar; conservar el visto bueno y «listo» en los cumplidos. | La captura P5 muestra círculos grises en requisitos pendientes. Diferenciar los estados con texto y símbolos puede facilitar su reconocimiento. |
| 2 / HA03 / AC01 | Ampliar Escuchar con opciones para leer requisitos, errores, condiciones y datos de revisión a solicitud del usuario, sin leer contraseñas. | Las comprobaciones de P5, P6 y P7 mostraron que se omite información. La mejora busca reducir la dependencia de terceros. |
| 3 / HA04 | Después de editar una sección, guardar los cambios y regresar al resumen; repetir únicamente validaciones afectadas. | Al editar el nombre, se comprobó que se deben recorrer nuevamente las etapas. El cambio evita trabajo innecesario. |
| 4 / HA01 | Reconocer formatos chilenos de celular, extraer los ocho dígitos cuando corresponda o informar el formato inválido sin truncar el dato. | Al pegar el número completo, el campo conservó dígitos incorrectos. Normalizar el ingreso reduce errores. |
| 5 / HA05 | Mostrar «Las claves coinciden» como mensaje independiente del cumplimiento de los requisitos. | P5 muestra un borde verde en la confirmación aunque la clave sea inválida. El texto aclara qué se está validando. |

Nota. Las propuestas se fundamentan en las capturas y comprobaciones funcionales de la evaluación heurística. Los beneficios esperados aún deben verificarse.

## 8.2. Representación de las mejoras prioritarias

Para facilitar la comprensión de las decisiones, se propone representar los tres cambios principales mediante comparaciones entre la versión actual y la nueva alternativa.

**Figura 10**

Claridad de los requisitos de contraseña.

![Figura 10](imagenes/figura-10.png)

Nota. Propuesta de elaboración propia. Hallazgo HA02.

**Figura 11**

Ampliación de la asistencia auditiva.

![Figura 11](imagenes/figura-11.png)

Nota. Propuesta de elaboración propia. Hallazgo HA03 / AC01.

**Figura 12**

Optimización del flujo de edición de datos.

Nota. Propuesta de elaboración propia. Hallazgo HA04.

![Figura 12](imagenes/figura-12.png)

## 8.3. Nueva iteración

Una vez implementadas las mejoras, sería necesario volver a evaluar el prototipo con la misma tarea y los criterios definidos en la planificación. Se propone comprobar el pegado del celular, la comprensión de las validaciones, la lectura de errores y el retorno directo desde la edición de datos. También se deberá verificar el recorrido completo por teclado y la compatibilidad con tecnologías de asistencia.

Una nueva prueba con usuarios reales permitiría calcular nuevamente la tasa de éxito autónomo, el tiempo y el SEQ, y determinar si los cambios realmente mejoran la experiencia. Por ahora, las modificaciones corresponden a propuestas y no a funcionalidades implementadas.
