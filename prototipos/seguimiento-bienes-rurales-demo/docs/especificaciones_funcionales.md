# Especificaciones Funcionales — Seguimiento de Bienes Inmuebles Rurales

## 1. Objetivo
Centralizar la parametrización de formularios de evaluación, la asignación de predios a seguimiento, el diligenciamiento técnico en tres fases (`M1`, `M2`, `M3`) y la visualización gerencial del riesgo.

## 2. Reglas de negocio principales
* **Secuencia obligatoria de cierre:** No es posible finalizar `M2` sin haber cerrado `M1`, ni cerrar `M3` sin haber finalizado previamente `M1` y `M2`. Al finalizar cada pestaña, esta queda en modo de solo lectura.
* **Semáforo global y gatillos:** Los umbrales configurados (`Verde–Amarillo` y `Amarillo–Rojo`) y las variables marcadas con `Gatillo = true` determinan alertas críticas.
* **Validación de duplicados:** El sistema bloquea la asignación a seguimiento si alguno de los predios seleccionados ya se encuentra en estado `SI`.
* **Consolidación de hallazgos (`M3`):** Para cerrar `M3` debe existir al menos un hallazgo registrado o marcar explícitamente la casilla *"No registrar hallazgos en esta visita"*. La acción recomendada se asigna automáticamente según el nivel (`Verde`, `Amarillo`, `Rojo`).
