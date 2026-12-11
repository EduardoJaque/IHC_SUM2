# 7. Priorización de hallazgos

> **Alcance:** La matriz utiliza frecuencias hipotéticas, por lo que el orden es provisional.

No todos los problemas deben resolverse al mismo tiempo. Una matriz de priorización permite ordenar los hallazgos considerando su gravedad y frecuencia, de modo que el equipo pueda concentrar sus esfuerzos en los cambios más relevantes (Méndez Alegría, 2026).

## 7.1. Criterios de priorización

Para este proyecto se definió un puntaje simple: severidad multiplicada por la cantidad de perfiles afectados. Si dos problemas obtienen el mismo puntaje, se considera primero la mayor severidad y luego su impacto sobre la autonomía y accesibilidad. Este método es una decisión del equipo para organizar el ejercicio, no una fórmula obligatoria de Nielsen.

Puntaje de prioridad = Severidad × cantidad de perfiles afectados.

## 7.2. Matriz de priorización

**Tabla 15**

Orden de atención de los hallazgos.

| ID | Hallazgo | Severidad | Frecuencia | Puntaje | Orden |
| --- | --- | --- | --- | --- | --- |
| HA02 | Requisitos de contraseña | 2 | 2 (40 %) | 4 | 1 |
| HA03 / AC01 | Asistencia auditiva | 3 | 1 (20 %) | 3 | 2 |
| HA04 | Repetición del registro | 3 | 1 (20 %) | 3 | 3 |
| HA01 | Formato del celular | 2 | 1 (20 %) | 2 | 4 |
| HA05 | Confirmación de contraseña | 1 | 1 (20 %) | 1 | 5 |

Nota. Elaboración propia. Las severidades provienen de la inspección y las frecuencias del ejercicio simulado. AC01 se integra a HA03 para evitar duplicar el problema.

## 7.3. Interpretación

La primera prioridad corresponde a los requisitos de contraseña por ser la dificultad más repetida en los escenarios. La asistencia auditiva ocupa el segundo lugar por su relación con la inclusión digital, y la edición de datos el tercero por la repetición de acciones. Aunque el formato del celular y la confirmación de contraseña obtienen puntajes menores, también se consideran en el rediseño. El orden deberá revisarse cuando existan datos de sesiones reales o nuevos resultados de accesibilidad.
