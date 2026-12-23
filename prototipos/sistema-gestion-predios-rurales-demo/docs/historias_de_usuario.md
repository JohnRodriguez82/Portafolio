# Historias de Usuario — Sistema de Gestión de Predios Rurales (Demo)

> **Nota:** Backlog funcional anonimizado con fines demostrativos para el portafolio. Los identificadores, roles y reglas reflejan el flujo típico de gestión catastral, jurídica, física y de seguimiento de predios rurales.

## Índice

* [Módulo 1: Consulta y Administración de Predios](#m%C3%B3dulo-1-consulta-y-administraci%C3%B3n-de-predios)
* [Módulo 2: Registro y Validación Documental](#m%C3%B3dulo-2-registro-y-validaci%C3%B3n-documental)
* [Módulo 3: Seguimiento, Riesgos y Planes de Mejora](#m%C3%B3dulo-3-seguimiento-riesgos-y-planes-de-mejora)
* [Módulo 4: Tablero Gerencial y Exportación](#m%C3%B3dulo-4-tablero-gerencial-y-exportaci%C3%B3n)

---

## Módulo 1: Consulta y Administración de Predios

### HU-01 — Búsqueda multicriterio de predios rurales

* **Como** analista de tierras, **quiero** filtrar predios por expediente, matrícula inmobiliaria, departamento, municipio o estado **para** ubicar bienes de forma rápida.
* **Prioridad:** Alta | **Estado en demo:** Cubierta
* **Criterios de aceptación:**
  * Permite combinar filtros y limpiar la búsqueda en un clic.
  * Mantiene la paginación y el conteo total de registros visibles.

### HU-02 — Asignación de predios a gestión con control de duplicados

* **Como** coordinador de operaciones, **quiero** seleccionar uno o varios predios y asignarlos a un profesional **para** iniciar su revisión o visita.
* **Prioridad:** Alta | **Estado en demo:** Cubierta
* **Criterios de aceptación:**
  * Deshabilita la acción si no hay filas seleccionadas.
  * Advierte o bloquea la asignación cuando el predio ya se encuentra en gestión activa.

---

## Módulo 2: Registro y Validación Documental

### HU-03 — Consolidación de información jurídica, catastral y física

* **Como** profesional técnico, **quiero** consultar y completar los datos de identificación, áreas, tenencia y mejoras del predio **para** mantener un expediente unificado.
* **Prioridad:** Alta | **Estado en demo:** Cubierta
* **Criterios de aceptación:**
  * Distingue campos obligatorios y conserva el historial o estado de validación.
  * Facilita la navegación por secciones sin perder cambios no guardados.

### HU-04 — Control de soportes y trazabilidad de cambios

* **Como** revisor de calidad, **quiero** verificar la disponibilidad de soportes documentales y el cierre de etapas **para** asegurar auditoría del proceso.
* **Prioridad:** Media | **Estado en demo:** Parcial
* **Criterios de aceptación:**
  * Evidencia faltantes documentales antes del cierre formal.
  * Restringe la edición directa una vez aprobada o finalizada la fase.

---

## Módulo 3: Seguimiento, Riesgos y Planes de Mejora

### HU-05 — Clasificación por semáforo y alertas críticas

* **Como** líder de seguimiento, **quiero** visualizar el nivel de riesgo (bajo, moderado, alto) y disparadores críticos por predio **para** priorizar intervenciones.
* **Prioridad:** Alta | **Estado en demo:** Cubierta
* **Criterios de aceptación:**
  * Refleja de forma visible el estado del semáforo en la bandeja y en la ficha del predio.
  * Permite filtrar la cola de trabajo por nivel de alerta.

### HU-06 — Registro de hallazgos y compromisos de mejora

* **Como** profesional en campo, **quiero** registrar hallazgos, evidencias, responsables y plazos **para** hacer seguimiento al cumplimiento de acuerdos.
* **Prioridad:** Media | **Estado en demo:** Cubierta
* **Criterios de aceptación:**
  * Valida campos mínimos antes de guardar el hallazgo o el plan asociado.
  * Permite declarar explícitamente visitas sin hallazgos cuando aplique.

---

## Módulo 4: Tablero Gerencial y Exportación

### HU-07 — Indicadores ejecutivos por territorio y estado

* **Como** directivo, **quiero** consultar métricas agregadas, distribución geográfica y avance por subdirección o estado **para** tomar decisiones basadas en datos.
* **Prioridad:** Media | **Estado en demo:** Cubierta
* **Criterios de aceptación:**
  * Actualiza tarjetas y gráficos al aplicar segmentadores territoriales o de riesgo.

### HU-08 — Exportación de resultados para análisis externo

* **Como** analista de datos, **quiero** exportar la grilla filtrada a formato tabular (Excel/CSV) **para** cruces analíticos o reportes periódicos.
* **Prioridad:** Baja | **Estado en demo:** Referencial
* **Criterios de aceptación:**
  * Informa al usuario el alcance de los registros incluidos en la exportación.
