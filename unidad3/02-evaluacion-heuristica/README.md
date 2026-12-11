# 2. Evaluación heurística

## 2.1. Metodología de evaluación

La evaluación heurística permite identificar problemas de usabilidad mediante la inspección de una interfaz, utilizando principios de diseño previamente establecidos (Nielsen, 1994).

Para esta evaluación se aplicaron las diez heurísticas de Nielsen al prototipo de registro guiado desarrollado en la Unidad 2. Se realizó un recorrido por las pantallas del formulario, considerando el ingreso de datos correctos e incorrectos, la navegación, los mensajes de error, las funcionalidades de asistencia auditiva y la edición de información. Durante la revisión se identificaron tanto fortalezas del diseño como oportunidades de mejora, respaldadas mediante capturas de pantalla y pruebas funcionales.

## 2.2. Escala de severidad

Para clasificar los hallazgos se utilizó la escala de severidad de Nielsen (1994), que permite determinar la importancia de cada problema considerando su impacto en la interacción y su frecuencia estimada.

**Tabla N.º 3**

Escala de severidad de los problemas de usabilidad.

| Nivel | Clasificación | Descripción |
| --- | --- | --- |
| 0 | Sin problema | No se identifica un problema de usabilidad. |
| 1 | Cosmético | Problema de baja importancia que afecta principalmente la presentación de la interfaz. |
| 2 | Menor | Genera dificultades o confusión, pero permite completar la tarea. |
| 3 | Mayor | Dificulta considerablemente la interacción. |
| 4 | Crítico | Impide completar correctamente la tarea y requiere una solución inmediata. |

## 2.3. Aplicación de las heurísticas de Nielsen

Se presentan los resultados de la evaluación heurística, identificando el cumplimiento de cada principio y los problemas encontrados durante la interacción con el prototipo.

**Tabla N.º 4**

Evaluación de las diez heurísticas de Nielsen aplicadas al prototipo.

| ID | Heurística | Resultado de la evaluación | Severidad |
| --- | --- | --- | --- |
| H01 | Visibilidad del estado | Indica el progreso. Los requisitos pendientes y la confirmación de clave pueden ser ambiguos (HA02, HA05). | 2; 1 |
| H02 | Correspondencia con el mundo real | Utiliza palabras familiares, instrucciones sencillas y conceptos relacionados con el contexto cotidiano del usuario. | 0 |
| H03 | Control y libertad del usuario | Permite retroceder y editar información. Sin embargo, la edición de datos personales desde la pantalla de revisión obliga a recorrer nuevamente el formulario (HA04). | 3 |
| H04 | Consistencia y estándares | Mantiene componentes y estilos similares. | 0 |
| H05 | Prevención de errores | Valida los datos ingresados e impide avanzar ante información incorrecta. No obstante, al pegar un número de celular completo, el sistema conserva dígitos incorrectos (HA01). | 2 |
| H06 | Reconocer antes que recordar | Incluye ejemplos, requisitos visibles, sugerencia de código y resumen de datos. | 0 |
| H07 | Flexibilidad y eficiencia de uso | La sugerencia de código facilita el registro; editar datos obliga a repetir pasos (HA04). | 3 |
| H08 | Diseño estético y minimalista | Distribuye la información en pantallas organizadas por etapas, evitando concentrar todos los campos en un único formulario. | 0 |
| H09 | Recuperación de errores | Los mensajes escritos orientan la corrección, pero el audio los omite (HA03). | 3 |
| H10 | Ayuda y documentación | Incluye ejemplos, ayudas desplegables y un botón de asistencia auditiva. Este último no reproduce toda la información necesaria en las pantallas de contraseña, condiciones y revisión de datos (HA03). | 3 |

Nota. Los hallazgos asociados a más de una heurística se identifican mediante el mismo código, evitando contabilizar un mismo problema en más de una ocasión. La severidad 0 indica que no se detectaron problemas durante la revisión realizada.

## 2.4. Hallazgos identificados

Como resultado de la evaluación heurística, se identificaron cinco problemas de usabilidad que podrían afectar la autonomía, comprensión y eficiencia de los usuarios durante el proceso de registro.

**Tabla N.º 5**

Consolidación de los hallazgos heurísticos.

| ID | Pantalla | Hallazgo | Severidad |
| --- | --- | --- | --- |
| HA01 | P3 – Contacto | Al pegar el número del celular completo, conserva dígitos incorrectos. | 2 – Menor |
| HA02 | P5 – Contraseña | Diferenciación visual insuficiente de los requisitos de contraseña que todavía no se cumplen. | 2 – Menor |
| HA03 | P5, P6 y P7 | Asistencia auditiva incompleta, que omite requisitos, mensajes de error, contenido de los consentimientos y datos de revisión. | 3 – Mayor |
| HA04 | P7 – Revisión | Repetición innecesaria de las etapas del registro al modificar un dato personal desde la pantalla de revisión. | 3 – Mayor |
| HA05 | P5 – Contraseña | Indicador visual ambiguo en el campo de confirmación de contraseña, que aparece en | 1 -Cosmético |

## 2.5. Evidencias de la evaluación heurística

Las capturas y comprobaciones funcionales permiten respaldar los hallazgos de la tabla 5. En el caso del celular, se observó el recorte incorrecto, pero no se comprobó que un registro pudiera finalizar con ese valor; por ello se mantiene la severidad menor.

**Figura 1.**

Formato incorrecto del número de celular.

![Figura 1](imagenes/figura-1.png)

Nota. Captura propia de la prueba funcional. Hallazgo HA01

**Figura 2**

Validación de los requisitos y confirmación de contraseña.

![Figura 2](imagenes/figura-2.png)

Nota. Captura propia. Hallazgos HA02 y HA05; la posible confusión es una valoración heurística.

> **Pendiente:** las figuras 3 (audio) y 4 (edición) se citan en el informe, pero no están incorporadas en el Word recibido.
