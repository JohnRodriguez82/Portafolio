# Especificaciones Funcionales — SGP (Demo)

## 1. Objetivo
Proveer una maqueta interactiva que represente el ciclo de vida de la agrupación de predios rurales y su seguimiento en bandeja de trabajo a través de múltiples etapas y componentes técnicos.

## 2. Módulos del prototipo

| Módulo | Propósito | Acciones principales |
| :--- | :--- | :--- |
| **Login** | Simular el ingreso al sistema | Autenticación con `usuario.demo` |
| **Módulos del Sistema** | Menú principal | Acceso a Administración de Predios y Bandeja |
| **Registro de Predios** | Consulta tabular de predios base | Visualización de datos generales y acceso a Agrupación |
| **Agrupación de Predios** | Agrupar uno o más predios bajo un número de finca | Crear, Editar, Eliminar, Filtrar |
| **Bandeja de Trabajo** | Gestionar los expedientes asociados a cada finca | Filtrar, Seleccionar y Gestionar |
| **Gestión de Proceso** | Captura de información por componente | Navegación por pestañas y avance de etapa |

## 3. Reglas de negocio implementadas

1. **Unicidad de finca:** No es posible crear dos agrupaciones con el mismo número de finca.
2. **Predio con expediente obligatorio:** El sistema impide agrupar predios que no cuenten con un número de expediente asignado.
3. **Cálculos automáticos:** Al seleccionar o deseleccionar predios, el sistema recalcula dinámicamente el total de predios y la suma total del área en hectáreas.
4. **Control de estado automático:**
   * **Iniciado:** Registros en etapa *Prealistamiento*.
   * **En análisis:** Al menos un registro en etapas intermedias (*Términos de referencia*, *Convocatoria y listado elegibles*, *Salidas graficas e ITJ definitivo*, *Comité y adjudicación*).
   * **Finalizado:** Todos los registros en etapa *Archivo*.
5. **Restricciones de edición y eliminación:**
   * No se pueden editar agrupaciones en estado **Finalizado**.
   * No se pueden retirar predios que ya hayan superado la etapa *Prealistamiento*.
   * Solo se pueden eliminar agrupaciones en estado **Iniciado**.

## 4. Nota sobre anonimización
Los identificadores (`EXP-2026-XXXX`, `FMI-XXXX`, `SOL-XXXX`), nombres de predios, departamentos/municipios y usuarios son datos ficticios creados para exhibición pública en portafolio.
