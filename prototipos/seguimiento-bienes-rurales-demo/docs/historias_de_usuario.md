# Historias de Usuario — Seguimiento y Administración de Bienes Inmuebles Rurales

> **Alcance:** Backlog funcional anonimizado mapeado a las vistas del prototipo (`index.html`).

## Índice por módulo
* [Módulo 1: Datos Paramétricos](#módulo-1-datos-paramétricos)
* [Módulo 2: Administración de Predios](#módulo-2-administración-de-predios)
* [Módulo 3: Seguimiento y Gestión (M1–M3)](#módulo-3-seguimiento-y-gestión-m1m3)
* [Módulo 4: Dashboard](#módulo-4-dashboard)

---

## Módulo 1: Datos Paramétricos

### HU-01 — Configuración de umbrales del semáforo global
* **Como** administrador funcional, **quiero** definir los umbrales Verde–Amarillo y Amarillo–Rojo **para** estandarizar la calificación de riesgo.
* **Criterios de aceptación:**
  * Acepta decimales con dos posiciones (`0.00`–`999.99`).
  * Actualiza el resumen visual al guardar.
* **Reglas / Trazabilidad:** Vista *Datos Paramétricos* (`guardarUmbralesGlobales`).

### HU-02 — Edición de variables y disparadores (gatillos)
* **Como** administrador funcional, **quiero** editar pesos, escalas y gatillos de cada pregunta **para** reflejar cambios normativos.
* **Criterios de aceptación:**
  * Si `Gatillo = false`, bloquea `Tipo Gatillo` en `—`.
  * Mantiene `Módulo` y `Sección` en solo lectura durante la edición.

---

# HU-ADM-PRED-002: Administración de Predios

- **Título de producto:** Seguimiento y Administración de Bienes Inmuebles Rurales
- **Título historia de usuario:** Administración de Predios
- **Prioridad:** Alta
- **Mockup:** `index.html`

## Historia de Usuario

**Como** Administrador de Predios / Profesional de la Entidad,  
**Quiero** consultar, filtrar y seleccionar predios rurales provenientes del sistema catastral/registral externo (Sistema Fuente) para asignarlos a la bandeja de seguimiento,  
**Para** gestionar el ciclo de vida de los bienes inmuebles rurales, permitiendo la transición de predios desde el inventario del Sistema Fuente hacia el módulo de seguimiento del sistema de gestión (SGR - Demo) con asignación de responsables.

---

## Descripción Funcional

### Precondiciones
1. El usuario debe tener sesión activa en el SGR - Demo con rol de Administrador de Predios o equivalente.
2. El usuario debe contar con permisos de lectura sobre el módulo *Administración de Predios*.
3. El Sistema Fuente debe estar operativo y disponible para la sincronización/consulta de predios.
4. Los predios deben existir previamente en la base de datos del Sistema Fuente y estar sincronizados con el SGR - Demo.

### Datos de Entrada

| Campo | Tipo | Obligatorio | Descripción |
| :--- | :--- | :--- | :--- |
| `ID Predio` | Numérico / Texto | No | Identificador único del predio en el Sistema Fuente |
| `Nombre del Predio` | Texto | No | Denominación del predio |
| `Departamento – Municipio` | Lista desplegable | No | Ubicación geográfica del predio |
| `Folio de Matrícula Inmobiliario` | Texto | No | Número de matrícula inmobiliaria del predio |
| `Identificación Predial o Cédula Catastral Anterior` | Texto | No | Código catastral histórico |
| `Expediente` | Texto | No | Número de expediente asociado al predio |
| `Identificación Predial o Cédula Catastral Actual` | Texto | No | Código catastral vigente |
| `Usuario` | Lista desplegable | No | Profesional asignado en el Sistema Fuente |
| `Etapa` | Lista desplegable | No | Etapa procesal del predio |
| `Tipo Predio Formalidad` | Lista desplegable | No | Clasificación de formalidad del predio |
| `Estado` | Lista desplegable | No | Estado actual del predio en el Sistema Fuente |
| `Fecha Registro` | Rango de fechas | No | Fecha de registro del predio en el Sistema Fuente |
| `Checkbox de selección` | Booleano | No | Permite seleccionar uno o varios predios de la grilla |
| `Usuario asignado (SGR)` | Lista desplegable | Sí (solo al hacer seguimiento) | Profesional al que se asignará el predio para seguimiento en el SGR - Demo |

### Datos de Salida

| Campo | Tipo | Descripción |
| :--- | :--- | :--- |
| `Grilla de predios` | Tabla paginada | Listado con columnas provenientes del Sistema Fuente: `ID PREDIO`, `NOMBRE DEL PREDIO`, `DEPARTAMENTO – MUNICIPIO`, `FOLIO DE MATRÍCULA INMOBILIARIO`, `IDENTIFICACIÓN PREDIAL O CÉDULA CATASTRAL ANTERIOR`, `EXPEDIENTE`, `IDENTIFICACIÓN PREDIAL O CÉDULA CATASTRAL ACTUAL`, `USUARIO`, `ETAPA`, `TIPO PREDIO FORMALIDAD`, `ESTADO`, `FECHA REGISTRO` y `PREDIO EN SEGUIMIENTO` con las opciones `"SI"` o `"NO"` |
| `Contador de registros` | Numérico | Total de predios encontrados y rango visualizado (ej.: `Mostrando 1 a 5 de 1,248 registros`) |
| `Botón "Hacer seguimiento"` | Control UI | Habilitado únicamente cuando existe al menos un predio seleccionado |
| `Modal de confirmación` | Ventana emergente | Permite asignar usuario del SGR - Demo y confirmar la acción de seguimiento |
| `Modal de advertencia` | Ventana emergente | Notifica cuando un predio seleccionado ya se encuentra en seguimiento |

### Flujo Principal
1. **Ingreso al módulo:** El usuario ingresa al módulo *Administración de Predios* desde el menú lateral. Se carga la vista con los filtros de búsqueda disponibles. La grilla de datos se presenta vacía inicialmente, indicando el mensaje: `"Por favor aplique al menos un filtro para consultar la información"`.
2. **Búsqueda con filtros:** El usuario ingresa criterios en al menos uno de los filtros disponibles y presiona **Filtrar** / **Buscar**. La grilla se actualiza mostrando las columnas definidas con los registros que coinciden con los criterios ingresados; si el predio no está asignado, se muestra `"NO"` en la columna de seguimiento.
3. **Selección de predios:** El usuario selecciona uno o varios predios mediante los checkboxes de la grilla. Las filas seleccionadas se resaltan visualmente y el botón **Hacer seguimiento** se habilita.
4. **Apertura de asignación:** El usuario presiona el botón **Hacer seguimiento**. Se abre el modal de confirmación con lista de usuarios disponibles del SGR - Demo para asignación.
5. **Confirmación de asignación:** El usuario selecciona un usuario del listado desplegable y presiona **Aceptar e ir a seguimiento**. Los predios seleccionados se trasladan a la bandeja de *Seguimiento de Predios* asignados al usuario elegido.
6. **Redirección:** El sistema redirige automáticamente a la vista *Seguimiento*. El usuario visualiza los predios recién asignados en la bandeja de seguimiento.

### Flujos Alternos / Excepciones
- **FA-01 (Filtrar sin criterios):** El usuario presiona el botón de búsqueda sin ingresar ningún parámetro. El sistema muestra un mensaje de validación: `"Debe ingresar o seleccionar al menos un criterio de búsqueda para realizar la consulta"`. La grilla se mantiene vacía.
- **FA-02 (Sin resultados):** No se encuentran registros con los filtros aplicados. La grilla se muestra vacía y se indica `"No se encontraron resultados"`.
- **FA-03 (Botón sin selección):** El usuario intenta realizar seguimiento sin seleccionar predios. El botón permanece deshabilitado; no se ejecuta ninguna acción.
- **FA-04 (Predio ya en seguimiento):** Alguno de los predios seleccionados ya se encuentra en seguimiento en el SGR - Demo. Se muestra el modal de advertencia: `"El predio o uno de los predios seleccionados ya se encuentra en seguimiento"`.
- **FA-05 (Aceptar y seleccionar otro):** El usuario selecciona `"Aceptar y seleccionar otro"` en el modal. Se cierra el modal, se desmarcan los checkboxes y el usuario puede seleccionar otros predios.
- **FA-06 (Usuario no seleccionado en asignación):** El usuario no selecciona un usuario en el modal de asignación. El sistema impide continuar y solicita la selección obligatoria del usuario.

---

## Actores Involucrados
- **Administrador de Predios / Profesional de la Entidad:** Usuario principal que consulta, filtra y asigna predios a seguimiento.
- **Sistema Fuente:** Sistema externo fuente de datos maestros de predios (`ID Predio`, `Nombre`, `Ubicación`, `Matrícula`, `Cédulas Catastrales`, `Expediente`, `Usuario`, `Etapa`, `Tipo Predio Formalidad`, `Estado`, `Fecha Registro`).
- **SGR - Demo:** Plataforma que gestiona el seguimiento y administración de predios.
- **Usuario asignado (profesional de campo):** Receptor de la asignación para gestión de visitas y diagnóstico.

---

## Reglas de Negocio
- **R01 - Consulta obligatoria por filtros:** Para optimizar el rendimiento y evitar cargas masivas innecesarias, la grilla no consultará ni desplegará datos al momento de cargar la pantalla. Se requiere la aplicación obligatoria de al menos un (1) filtro de búsqueda para ejecutar la consulta sobre la base de datos / Sistema Fuente.
- **R02 - Fuente única de verdad:** Los datos maestros de predios se consultan directamente desde el Sistema Fuente y deben reflejarse fielmente sin alteración.
- **R03 - Solo lectura en Administración de Predios:** En esta vista no se permite editar, crear ni eliminar predios; únicamente consultar y seleccionar para asignación a seguimiento.
- **R04 - Selección múltiple:** El sistema debe soportar la selección de uno o varios predios simultáneamente mediante checkboxes individuales y un checkbox maestro en el encabezado de la tabla.
- **R05 - Indicador de asignación:** La columna de estado de seguimiento en la grilla evaluará si el predio ya ha sido trasladado previamente a la bandeja de seguimiento del SGR - Demo, retornando `"SI"` o `"NO"` según corresponda.
- **R06 - Validación de duplicidad:** Antes de asignar a seguimiento, el sistema debe validar que el predio no exista previamente en la bandeja de seguimiento del SGR - Demo para evitar duplicados.
- **R07 - Auditoría:** Cada asignación a seguimiento debe registrar: usuario que realiza la acción, fecha/hora, predios seleccionados (con `ID PREDIO` y `EXPEDIENTE`) y usuario asignado en el SGR - Demo.
- **R08 - Paginación:** La grilla debe mostrar un máximo de registros por página con navegación de páginas.
- **R09 - Filtros combinables:** Los filtros deben poder combinarse entre sí (operador lógico `AND`) para permitir búsquedas refinadas por cualquiera de los campos disponibles.
- **R10 - Mapeo de campos:** El sistema debe garantizar que los nombres de columnas en la grilla correspondan exactamente a los campos del Sistema Fuente para evitar confusiones operativas.

---

## Criterios de Aceptación Funcionales

- **CAF-01 (Estado inicial vacío):**  
  **Dado** que el usuario tiene sesión activa y permisos de administrador de predios,  
  **Cuando** ingresa al módulo *Administración de Predios*,  
  **Entonces** el sistema despliega el formulario de filtros y la grilla se muestra completamente vacía sin registros cargados.

- **CAF-02 (Consulta con al menos un filtro):**  
  **Dado** que el usuario está en el módulo *Administración de Predios*,  
  **Cuando** diligencia al menos un criterio de búsqueda y presiona filtrar,  
  **Entonces** la grilla consulta la información y muestra los registros resultantes incluyendo las columnas de identificación, ubicación, matrícula, cédulas, expediente, usuario, etapa, formalidad, estado, fecha de registro y estado en seguimiento (`"SI"` o `"NO"`).

- **CAF-03 (Intento de filtrado sin parámetros):**  
  **Dado** que el usuario está en el módulo *Administración de Predios*,  
  **Cuando** presiona el botón de búsqueda sin haber ingresado o seleccionado ningún parámetro,  
  **Entonces** el sistema muestra una alerta solicitando aplicar al menos un filtro y la grilla no efectúa la consulta.

- **CAF-04 (Filtro por expediente):**  
  **Dado** que el usuario se encuentra en la vista de *Administración de Predios*,  
  **Cuando** ingresa un número de expediente en el filtro y presiona filtrar,  
  **Entonces** la grilla actualiza mostrando únicamente el predio cuyo campo `EXPEDIENTE` coincida con el criterio ingresado.

- **CAF-05 (Selección y habilitación de acción):**  
  **Dado** que el usuario visualiza la grilla de predios,  
  **Cuando** selecciona uno o más registros mediante los checkboxes,  
  **Entonces** el botón `"Hacer seguimiento"` se habilita y las filas seleccionadas se resaltan visualmente.

- **CAF-06 (Asignación y redirección):**  
  **Dado** que el usuario ha seleccionado al menos un predio y presiona `"Hacer seguimiento"`,  
  **Cuando** selecciona un usuario del listado y presiona `"Aceptar e ir a seguimiento"`,  
  **Entonces** el sistema asigna los predios al usuario seleccionado, los registra en la bandeja de seguimiento y redirige a la vista *Seguimiento*.

- **CAF-07 (Prevención de duplicidad):**  
  **Dado** que el usuario ha seleccionado un predio que ya existe en seguimiento,  
  **Cuando** presiona `"Hacer seguimiento"`,  
  **Entonces** el sistema muestra el modal de advertencia indicando que el predio ya se encuentra en seguimiento y no permite la asignación duplicada.

- **CAF-08 (Usuario obligatorio en asignación):**  
  **Dado** que el usuario está en el modal de asignación de seguimiento,  
  **Cuando** no selecciona ningún usuario y presiona aceptar,  
  **Entonces** el sistema muestra un mensaje de validación solicitando la selección obligatoria del usuario.

- **CAF-09 (Filtros combinados):**  
  **Dado** que el usuario aplica filtros combinados (ej.: `Departamento – Municipio` + `Tipo Predio Formalidad` + `Estado`),  
  **Cuando** presiona filtrar,  
  **Entonces** la grilla muestra únicamente los predios que cumplan todas las condiciones simultáneamente.

- **CAF-10 (Consistencia de identificadores):**  
  **Dado** que el usuario consulta la grilla,  
  **Cuando** visualiza cualquier registro,  
  **Entonces** los valores de `FOLIO DE MATRÍCULA INMOBILIARIO`, `IDENTIFICACIÓN PREDIAL O CÉDULA CATASTRAL ANTERIOR` e `IDENTIFICACIÓN PREDIAL O CÉDULA CATASTRAL ACTUAL` coinciden exactamente con los registrados en el Sistema Fuente.

---

## Criterios de Aceptación No Funcionales

- **CANF-01 (Rendimiento de carga):**  
  **Dado** que el sistema está en operación normal,  
  **Cuando** el usuario ingresa al módulo *Administración de Predios*,  
  **Entonces** la grilla debe cargarse en menos de 3 segundos para un máximo de 1,000 registros.

- **CANF-02 (Concurrencia):**  
  **Dado** que múltiples usuarios acceden simultáneamente al módulo,  
  **Cuando** realizan consultas y filtros concurrentes,  
  **Entonces** el sistema debe soportar al menos 50 usuarios concurrentes sin degradación perceptible del rendimiento.

- **CANF-03 (Control de acceso por rol):**  
  **Dado** que el usuario no tiene permisos de administrador de predios,  
  **Cuando** intenta acceder al módulo,  
  **Entonces** el sistema debe denegar el acceso y redirigir a una pantalla de error 403 o al inicio según el rol.

- **CANF-04 (Resiliencia ante caída del sistema origen):**  
  **Dado** que la conexión con el Sistema Fuente está caída,  
  **Cuando** el usuario intenta cargar la grilla,  
  **Entonces** el sistema debe mostrar un mensaje claro: `"No es posible obtener los predios. Servicio externo no disponible"` y ofrecer reintentar.

- **CANF-05 (Diseño adaptable / responsive):**  
  **Dado** que el usuario accede desde un dispositivo móvil o tablet,  
  **Cuando** navega por la vista de *Administración de Predios*,  
  **Entonces** la interfaz debe adaptarse al tamaño de pantalla manteniendo la funcionalidad de filtros, grilla y selección.

- **CANF-06 (Integridad transaccional):**  
  **Dado** que el usuario realiza una asignación a seguimiento,  
  **Cuando** confirma la acción,  
  **Entonces** el sistema debe garantizar la integridad transaccional (todos los predios seleccionados se asignan o ninguno en caso de fallo).

- **CANF-07 (Disponibilidad):**  
  **Dado** que el sistema opera en horario laboral (6:00 a.m. – 6:00 p.m.),  
  **Cuando** los usuarios realizan operaciones de consulta y asignación,  
  **Entonces** la disponibilidad del servicio debe ser del 99.5% durante el horario de operación.


### HU-03 — Búsqueda y filtrado de predios
* **Como** coordinador, **quiero** filtrar predios por expediente, ubicación, estado o condición de seguimiento **para** ubicar lotes rápidamente.

# HU-SEG-PRED-003: Seguimiento (Bandeja de Trabajo y Gestión de Predio)

- **Título de producto:** Seguimiento y Administración de Bienes Inmuebles Rurales
- **Título historia de usuario:** Seguimiento
- **Prioridad:** Alta
- **Mockup:** `index.html`

## Historia de Usuario

**Como** Profesional de Seguimiento (Editor) o Coordinador de Seguimiento (Supervisor),  
**Quiero** gestionar, visualizar, reasignar y exportar el seguimiento de predios rurales asignados, según el rol y permisos,  
**Para** realizar el seguimiento técnico, jurídico y ambiental de los predios en campo, garantizando que cada profesional acceda únicamente a la información y acciones autorizadas para su perfil.

---

## Descripción Funcional

### Precondiciones
1. El usuario debe tener sesión activa en el SGR - Demo con rol de Profesional de Seguimiento o Coordinador de Seguimiento.
2. Los predios deben haber sido previamente asignados a la bandeja de *Seguimiento* desde el módulo *Administración de Predios*.
3. El sistema debe haber registrado la asignación inicial con el usuario responsable, fecha y predio asociado.
4. El usuario debe contar con permisos de lectura sobre el módulo *Seguimiento*.

### Datos de Entrada

| Campo | Tipo | Obligatorio | Descripción |
| :--- | :--- | :--- | :--- |
| `No. Expediente` | Texto | No | Número de expediente del predio |
| `Nombre Predio` | Texto | No | Denominación del predio |
| `Usuario Asignado` | Lista desplegable | No | Filtra por profesional asignado (solo visible y habilitado para Coordinador) |
| `Estado Semáforo` | Lista desplegable | No | Filtro por estado: `Verde`, `Amarillo` o `Rojo` |
| `Checkbox de selección` | Booleano | No | Permite seleccionar uno o varios predios de la grilla |
| `Usuario destino (reasignación)` | Lista desplegable | Sí (solo reasignación) | Nuevo profesional a quien se transferirá la asignación |

### Datos de Salida

| Campo | Tipo | Descripción |
| :--- | :--- | :--- |
| `Grilla de seguimiento` | Tabla paginada | Columnas: `Expediente del predio`, `Ubicación del Predio`, `Nombre del predio`, `Área / Dependencia`, `Estado Semáforo`, `Usuario asignado`, `Fecha de creación` |
| `Contador de registros` | Numérico | Total de predios en seguimiento visibles para el usuario según su rol |
| `Botón "Gestionar predio"` | Control UI | Habilitado solo con predios seleccionados; comportamiento diferenciado por rol |
| `Botón "Re-Asignar"` | Control UI | Visible y habilitado únicamente para el rol Coordinador de Seguimiento |
| `Botón "Exportar a Excel"` | Control UI | Visible para ambos roles; alcance de datos condicionado al rol |
| `Modal de reasignación` | Ventana emergente | Permite seleccionar nuevo usuario y confirmar el traslado de asignación |
| `Modal de exportación` | Ventana emergente | Confirma la generación del archivo Excel con el alcance correspondiente al rol |
| `Formulario de gestión` | Vista detalle | Pestañas de gestión: *Información Básica / Verificación*, *Diagnóstico de Tenencia* y *Consolidación de Hallazgos* |

### Flujo Principal

#### Flujo A — Profesional de Seguimiento (Editor)
1. **Ingreso al módulo:** El usuario ingresa al módulo *Seguimiento* desde el menú lateral. El sistema carga la grilla mostrando únicamente los predios asignados a su usuario.
2. **Filtrado:** El usuario aplica filtros (`No. Expediente`, `Nombre Predio`, `Estado Semáforo`) y presiona **Filtrar** / **Buscar**. La grilla se actualiza mostrando solo los registros asignados a él que cumplan los criterios.
3. **Selección:** El usuario selecciona un predio mediante el checkbox. La fila se resalta y el botón **Gestionar predio** se habilita.
4. **Apertura de gestión:** El usuario presiona **Gestionar predio**. El sistema abre la vista de formulario en modo edición, mostrando las pestañas del expediente predial.
5. **Diligenciamiento:** El usuario diligencia, modifica o completa la información del formulario y presiona **Guardar**. El sistema persiste los cambios en la base de datos del SGR - Demo.
6. **Exportación:** El usuario presiona **Exportar a Excel**. El sistema genera un archivo Excel con únicamente los predios asignados a su usuario.

#### Flujo B — Coordinador de Seguimiento (Supervisor)
1. **Ingreso al módulo:** El usuario ingresa al módulo *Seguimiento* desde el menú lateral. El sistema carga la grilla mostrando todos los predios asignados en seguimiento, sin importar el usuario asignado.
2. **Filtrado:** El usuario aplica filtros (`No. Expediente`, `Nombre Predio`, `Usuario Asignado`, `Estado Semáforo`) y presiona **Filtrar** / **Buscar**. La grilla se actualiza mostrando todos los registros que cumplan los criterios aplicados.
3. **Selección:** El usuario selecciona uno o varios predios mediante los checkboxes. Las filas se resaltan y los botones **Gestionar predio** y **Re-Asignar** se habilitan.
4. **Consulta en solo lectura:** El usuario presiona **Gestionar predio**. El sistema abre la vista de formulario en modo solo lectura; no permite editar, guardar ni modificar campos.
5. **Apertura de reasignación:** El usuario presiona **Re-Asignar**. Se abre el modal de reasignación con el listado de profesionales disponibles.
6. **Transferencia:** El usuario selecciona el nuevo profesional y presiona **Asignar**. El sistema transfiere la asignación del predio al nuevo usuario, registra la auditoría y actualiza la grilla.
7. **Exportación consolidada:** El usuario presiona **Exportar a Excel**. El sistema genera un archivo Excel con todos los predios en seguimiento, independientemente del usuario asignado.

### Flujos Alternos / Excepciones
- **FA-01 (Bandeja vacía):** No existen predios asignados al usuario (Editor) o no hay predios en seguimiento (Coordinador). La grilla se muestra vacía con el mensaje `"No se encontraron registros"`.
- **FA-02 (Acción sin selección):** El usuario (Editor) presiona `"Gestionar predio"` sin seleccionar un registro. El botón permanece deshabilitado; no se ejecuta ninguna acción.
- **FA-03 (Acceso no autorizado por URL):** El usuario (Editor) intenta acceder a un predio no asignado a él mediante manipulación de URL o parámetros. El sistema valida la asignación y muestra pantalla de acceso denegado (`403`).
- **FA-04 (Reasignación sin usuario destino):** El Coordinador selecciona `"Re-Asignar"` sin elegir un usuario destino. El sistema muestra mensaje de validación: `"Por favor seleccione un usuario para la re-asignación"`.
- **FA-05 (Reasignación redundante):** El Coordinador intenta reasignar un predio a un usuario que ya tiene el mismo predio asignado. El sistema muestra advertencia y no permite la reasignación redundante.
- **FA-06 (Consulta sin cambios):** El usuario (Editor) visualiza el formulario y no realiza cambios. El sistema no genera registros de auditoría de modificación.

---

## Actores Involucrados
- **Profesional de Seguimiento (Editor):** Usuario operativo que realiza visitas de campo, diligencia formularios y gestiona únicamente sus predios asignados.
- **Coordinador de Seguimiento (Supervisor):** Usuario de supervisión que visualiza todos los predios, reasigna cargas de trabajo y exporta información consolidada.
- **SGR - Demo:** Plataforma que controla el acceso, la persistencia de datos y la segregación de funciones por rol.
- **Módulo Administración de Predios:** Origen de los datos: predios previamente seleccionados y asignados a seguimiento.

---

## Reglas de Negocio
- **R01 - Segregación de datos por rol:** El sistema debe filtrar la grilla de seguimiento en capa de backend. El rol Editor solo puede consultar predios donde el campo `Usuario asignado` coincida con su identidad. El rol Coordinador consulta sin restricción de usuario.
- **R02 - Segregación de funciones por rol:** El botón **Re-Asignar** debe estar condicionado exclusivamente al rol Coordinador de Seguimiento. El rol Editor no debe visualizarlo ni poder invocar su funcionalidad por ningún medio (UI, API, URL).
- **R03 - Modo solo lectura para Coordinador:** Cuando el Coordinador accede al formulario de gestión, todos los campos de entrada (`inputs`, `selects`, `textareas`) deben estar deshabilitados (`readonly`/`disabled`) y el botón **Guardar** debe estar oculto o deshabilitado.
- **R04 - Auditoría de reasignación:** Cada reasignación debe registrar: usuario que reasigna (Coordinador), predio afectado (ID/Expediente), usuario anterior, usuario nuevo, fecha y hora del evento.
- **R05 - Alcance de exportación Excel:** La consulta subyacente al exportar debe respetar el mismo filtro de seguridad por rol aplicado en la grilla. El Editor exporta su subconjunto; el Coordinador exporta el universo completo.
- **R06 - Integridad de asignación:** Un predio en seguimiento debe tener siempre un y solo un usuario asignado activo. La reasignación es una transferencia, no una copia.
- **R07 - Validación de acceso al formulario:** Antes de cargar la vista de gestión, el sistema debe validar que el predio solicitado pertenezca al conjunto visible para el usuario según su rol.
- **R08 - Filtro de Usuario Asignado:** El filtro `Usuario Asignado` en la barra de filtros debe estar visible y operativo únicamente para el rol Coordinador. Para el rol Editor puede estar oculto o precargado con su nombre y deshabilitado.

---

## Criterios de Aceptación Funcionales

- **CAF-01 (Vista inicial Editor):**  
  **Dado** que el usuario tiene sesión activa con rol Profesional de Seguimiento (Editor),  
  **Cuando** ingresa al módulo *Seguimiento*,  
  **Entonces** el sistema muestra la grilla únicamente con los predios cuyo campo `"Usuario asignado"` coincida con su identidad.

- **CAF-02 (Vista inicial Coordinador):**  
  **Dado** que el usuario tiene sesión activa con rol Coordinador de Seguimiento (Supervisor),  
  **Cuando** ingresa al módulo *Seguimiento*,  
  **Entonces** el sistema muestra la grilla con todos los predios que se encuentren en estado de seguimiento, sin importar el usuario asignado.

- **CAF-03 (Edición para Editor):**  
  **Dado** que el usuario es Editor y tiene predios asignados,  
  **Cuando** selecciona un predio y presiona `"Gestionar predio"`,  
  **Entonces** el sistema abre el formulario en modo edición, permitiendo modificar y guardar la información de las tres pestañas de gestión.

- **CAF-04 (Solo lectura para Coordinador):**  
  **Dado** que el usuario es Coordinador y tiene predios visibles,  
  **Cuando** selecciona un predio y presiona `"Gestionar predio"`,  
  **Entonces** el sistema abre el formulario en modo solo lectura, mostrando todos los campos deshabilitados y sin opción de guardar.

- **CAF-05 (Ocultamiento de reasignación para Editor):**  
  **Dado** que el usuario es Editor,  
  **Cuando** visualiza la barra de acciones de la grilla,  
  **Entonces** el botón `"Re-Asignar"` no está visible o se encuentra deshabilitado.

- **CAF-06 (Visibilidad de reasignación para Coordinador):**  
  **Dado** que el usuario es Coordinador,  
  **Cuando** visualiza la barra de acciones de la grilla,  
  **Entonces** el botón `"Re-Asignar"` está visible y se habilita al seleccionar al menos un predio.

- **CAF-07 (Ejecución de reasignación):**  
  **Dado** que el usuario es Coordinador, ha seleccionado un predio y presiona `"Re-Asignar"`,  
  **Cuando** selecciona un nuevo usuario del listado y confirma,  
  **Entonces** el sistema actualiza el campo `"Usuario asignado"` del predio, registra la auditoría y refresca la grilla mostrando el cambio.

- **CAF-08 (Exportación acotada para Editor):**  
  **Dado** que el usuario es Editor y presiona `"Exportar a Excel"`,  
  **Cuando** confirma la acción,  
  **Entonces** el sistema genera un archivo Excel que contiene únicamente los predios asignados a ese Editor.

- **CAF-09 (Exportación total para Coordinador):**  
  **Dado** que el usuario es Coordinador y presiona `"Exportar a Excel"`,  
  **Cuando** confirma la acción,  
  **Entonces** el sistema genera un archivo Excel que contiene todos los predios en seguimiento sin restricción de usuario asignado.

- **CAF-10 (Bloqueo de acceso directo no autorizado):**  
  **Dado** que el usuario es Editor,  
  **Cuando** intenta acceder mediante URL directa a un predio no asignado a él,  
  **Entonces** el sistema valida la asignación y niega el acceso, mostrando un mensaje de error o redirigiendo a la grilla.

- **CAF-11 (Filtro por usuario para Coordinador):**  
  **Dado** que el usuario es Coordinador y aplica el filtro `"Usuario Asignado"`,  
  **Cuando** selecciona un profesional específico y filtra,  
  **Entonces** la grilla muestra únicamente los predios asignados a ese profesional, manteniendo la posibilidad de reasignar.

---

## Criterios de Aceptación No Funcionales

- **CANF-01 (Tiempo de respuesta de grilla):**  
  **Dado** que el sistema está en operación normal,  
  **Cuando** el usuario ingresa al módulo *Seguimiento*,  
  **Entonces** la grilla debe cargarse en menos de 3 segundos para un máximo de 500 registros visibles por rol.

- **CANF-02 (Concurrencia y prevención de condiciones de carrera):**  
  **Dado** que múltiples usuarios (Editor y Coordinador) acceden simultáneamente,  
  **Cuando** realizan consultas, ediciones y reasignaciones concurrentes,  
  **Entonces** el sistema debe soportar al menos 50 usuarios concurrentes sin degradación perceptible ni condiciones de carrera en las reasignaciones.

- **CANF-03 (Control de concurrencia optimista):**  
  **Dado** que el usuario es Editor,  
  **Cuando** accede al formulario de gestión en modo edición,  
  **Entonces** el sistema debe garantizar que únicamente el usuario asignado al predio pueda modificarlo, implementando control de concurrencia optimista (ej.: timestamp o versión de registro).

- **CANF-04 (Atomicidad de reasignación):**  
  **Dado** que el usuario es Coordinador y realiza una reasignación,  
  **Cuando** confirma la transferencia de un predio,  
  **Entonces** la operación debe ejecutarse como una transacción atómica: se actualiza la asignación o se revierte completamente en caso de error.

- **CANF-05 (Diseño adaptable / responsive):**  
  **Dado** que el usuario accede desde un dispositivo móvil o tablet,  
  **Cuando** navega por la grilla de seguimiento o el formulario de gestión,  
  **Entonces** la interfaz debe adaptarse al tamaño de pantalla manteniendo la visibilidad de los botones condicionados por rol.

- **CANF-06 (Disponibilidad):**  
  **Dado** que el sistema opera en horario laboral (6:00 a.m. – 6:00 p.m.),  
  **Cuando** los usuarios realizan operaciones de seguimiento, edición y reasignación,  
  **Entonces** la disponibilidad del servicio debe ser del 99.5% durante el horario de operación.

- **CANF-07 (Rendimiento de exportación masiva):**  
  **Dado** que el usuario exporta a Excel un volumen grande de datos,  
  **Cuando** el Coordinador exporta todos los predios en seguimiento (ej.: 1,000+ registros),  
  **Entonces** la generación del archivo no debe exceder 15 segundos y debe notificarse al usuario el progreso o la descarga automática.


### HU-04 — Asignación a seguimiento con control de duplicados
* **Como** coordinador, **quiero** asignar predios seleccionados a un analista **para** iniciar visitas de diagnóstico.
* **Criterios de aceptación:**
  * Bloquea y advierte si alguno de los predios seleccionados ya tiene estado `SI` en seguimiento.

---

## Módulo 3: Seguimiento y Gestión (M1–M3)

### HU-05 — Cierre secuencial de módulos
* **Como** profesional en campo, **quiero** finalizar `M1`, `M2` y `M3` en orden **para** garantizar la trazabilidad del expediente.
* **Criterios de aceptación:**
  * Impide cerrar `M2` sin `M1` cerrado, y `M3` sin `M1` y `M2` cerrados.
  * Deja el módulo finalizado en modo solo lectura.
  
# HU-005: Formulario Ficha de Verificación del Bien Inmueble en Administración

- **Título de producto:** Seguimiento y Administración de Bienes Inmuebles Rurales
- **Título historia de usuario:** Formulario ficha de verificación del bien inmueble en administración
- **Prioridad:** Alta
- **Riesgo:** Alto
- **Mockup:** `index.html`

## Historia de Usuario

**Como** funcionario encargado del diagnóstico y verificación predial (profesional asignado según la dependencia o misión operativa),  
**Quiero** registrar y consolidar la información inicial del estado jurídico-administrativo, estado formal de tenencia, estado físico, servicios, mejoras, tenedores/receptores y síntesis preliminar de un predio en administración, mediante un formulario estructurado con campos condicionales, evaluación de riesgo por ítem y clasificación preliminar para programación de visita de campo,  
**Para** realizar un diagnóstico integral del predio que permita identificar vacíos documentales, riesgos administrativos, alertas iniciales y condiciones de tenencia, con el fin de determinar si el expediente está listo para programar una visita de campo o requiere subsanaciones/revisiones previas, optimizando la gestión de bienes inmuebles en administración y garantizando la trazabilidad del proceso.

---

## Descripción Funcional

### Precondiciones
1. El usuario debe tener sesión iniciada en el sistema con permisos asignados para el módulo de *Administración de Predios* y *Seguimiento Predial*.
2. El predio debe haber sido seleccionado previamente desde el módulo *Administración de Predios*, validando que cuente con un número de expediente asignado y vigente, y que no se encuentre marcado previamente para seguimiento.
3. Debe existir un expediente predial activo en seguimiento al cual asociar la ficha de verificación.
4. El sistema debe contar con el catálogo maestro de misiones o dependencias responsables (`Misión A`, `Misión B`, `Misión C`, `Misión D`, `Otra`), estados de administración (`Anticipada`, `Definitiva`, `Por definir`), modalidades formales de tenencia y tipos de tenedores/receptores.

### Datos de Entrada
Captura estructurada de variables organizada en las siguientes secciones del formulario:
- Datos Generales
- Identificación y Estado Jurídico-Administrativo del predio
- Estado Formal de la Tenencia o Entrega
- Información Catastral y de Extensión
- Estado Físico, Servicios y Mejoras
- Tenedores, Receptores o Posibles Beneficiarios
- Campos condicionales según tipo de tenedor
- Síntesis Preliminar para Verificación en Campo

### Datos de Salida
- Ficha de verificación consolidada con fecha y hora de registro.
- Síntesis para programación de visita de campo y resumen del estado del predio.
- Finalización de tarea del formulario con alertas automáticas generadas por validaciones de negocio y habilitación de continuidad hacia la siguiente pestaña (*Diagnóstico Estado de la Tenencia*).
- Actualización del estado del semáforo de riesgo.
- Registro de trazabilidad en el historial del predio.

### Flujo Principal
1. **Transición desde Administración de Predios:** El funcionario accede al módulo *Administración de Predios*, selecciona un predio con expediente vigente y sin seguimiento activo, y el sistema habilita su traslado al módulo *Seguimiento Predial* cargando los datos básicos (`No. Proceso`, `Nombre`, `Matrícula`, `Ubicación`) en el encabezado.
2. **Apertura de ficha:** El funcionario ingresa al expediente en seguimiento y el sistema carga la ficha de verificación junto con la estructura secuencial de pestañas (*Ficha de Verificación*, *Diagnóstico Estado de la Tenencia* y *Consolidación de Hallazgos*).
3. **Datos generales:** Selecciona la misión/dependencia responsable y el estado de administración del predio.
4. **Identificación y estado jurídico-administrativo:** Responde cada ítem evaluable asignando su nivel de riesgo correspondiente (escala entera de `0` a `3`).
5. **Estado formal de la tenencia:** Indica la modalidad formal aplicable y completa los ítems con sus respectivos niveles de riesgo.
6. **Información catastral y de extensión:** Registra áreas (registral y determinada técnicamente), porcentajes restrictivos/condicionados y descripción de determinantes.
7. **Estado físico, servicios y mejoras:** Documenta las condiciones físicas e infraestructura existente del predio.
8. **Tenedores / receptores condicionales:** Selecciona el tipo de tenedor, receptor o posible beneficiario; el sistema habilita dinámicamente los campos específicos para esa categoría y el usuario los diligencia.
9. **Síntesis preliminar:** Documenta el estado del expediente, vacíos documentales, conclusiones, alertas, recomendaciones y selecciona la clasificación preliminar para programación de visita.
10. **Validación y guardado:** El sistema verifica que todos los campos obligatorios estén completos, guarda la ficha, actualiza el estado del expediente y recalcula el estado del semáforo, mostrando confirmación y vista resumen.

### Flujos Alternos / Excepciones
- **FA-01 (Campos obligatorios incompletos):** Si al intentar guardar existen campos obligatorios sin diligenciar, el sistema resalta los campos faltantes, muestra un mensaje indicando los ítems pendientes y bloquea el guardado hasta que se completen.
- **FA-02 (Cambio de tipo de tenedor con datos previos):** Si el funcionario cambia el tipo de tenedor después de haber diligenciado campos condicionales, el sistema despliega una advertencia indicando que se perderá la información ingresada en los campos condicionales del tipo anterior.
- **FA-03 (Riesgo alto en múltiples ítems):** Si se registran niveles de riesgo `3` en más de 5 ítems, o si la síntesis indica alertas críticas, el sistema muestra una advertencia y sugiere automáticamente la clasificación `"No programar sin decisión superior"` o `"Requiere revisión previa"`.
- **FA-04 (Cancelación del registro):** Si el funcionario cancela la operación, el sistema solicita confirmación; al confirmar, descarta los cambios no guardados y retorna a la lista de expedientes.
- **FA-05 (Error de conexión al guardar):** Si ocurre un error de red o servidor, el sistema muestra mensaje de error, conserva los datos diligenciados en pantalla y permite reintentar el guardado sin pérdida de información.

---

## Actores Involucrados
- **Funcionario Verificador Predial (Actor primario):** Diligencia y guarda la ficha de verificación.
- **SGR - Demo (Sistema interno):** Valida datos, habilita campos condicionales, genera alertas y almacena la información.
- **Sistema de Gestión Catastral (Sistema externo):** Consulta de referencia de información catastral y linderos (cuando aplica integración).
- **Supervisor / Jefe de Área:** Revisa la clasificación preliminar y autoriza o rechaza la programación de visita.
- **Funcionario de Campo:** Recibe la ficha consolidada y las recomendaciones para ejecutar la visita técnica.

---

## Reglas de Negocio
- **RN-01 - Campos obligatorios:** Son obligatorios la misión responsable, el estado de administración, todos los ítems evaluables con su nivel de riesgo, el tipo de tenedor/receptor y la clasificación preliminar para programación de visita.
- **RN-02 - Escala de riesgo:** Escala numérica entera de `0` a `3`. No se permiten valores decimales ni negativos.
- **RN-03 - Precisión de áreas:** Los campos de área registral y área determinada técnicamente deben permitir valores numéricos con hasta 4 decimales (hectáreas).
- **RN-04 - Rango de porcentajes:** Los campos de porcentaje restrictivo y condicionado deben estar entre `0` y `100`, permitiendo hasta 2 decimales.
- **RN-05 - Dependencia dinámica de campos:** La selección del tipo de tenedor/receptor determina qué campos adicionales se habilitan y cuáles son obligatorios para ese tipo específico.
- **RN-06 - Clasificación preliminar sugerida:** El sistema sugiere una clasificación basada en la cantidad de ítems con riesgo `3`, vacíos documentales críticos y coherencia entre estado de administración y modalidad de tenencia. La sugerencia es informativa y puede ser aceptada o ajustada por el usuario.
- **RN-07 - Consistencia de áreas:** Si el área determinada técnicamente difiere en más del `20%` respecto al área registral, el sistema genera una alerta de inconsistencia catastral.
- **RN-08 - Cumplimiento normativo y protección de datos:** La gestión de datos personales de tenedores y beneficiarios debe cumplir con la normativa vigente de protección de datos personales (cifrado y control de acceso).
- **RN-09 - Bloqueo por decisión superior:** La clasificación `"No programar sin decisión superior"` bloquea la programación de visita hasta que un usuario con rol de Supervisor o Jefe de Área autorice el trámite.
- **RN-10 - Condiciones especiales de diligenciamiento:**
  - Si el estado de administración es `"Por definir"`, el sistema orienta o exige clasificar como `"Requiere revisión previa"` o `"No programar sin decisión superior"`.
  - Si se selecciona `"Otra modalidad"` en el estado formal de tenencia, se habilita un campo de texto obligatorio para especificarla.
  - Cuando se detectan riesgos altos, los campos de justificación y síntesis permiten textos extensos (hasta 4,000 caracteres) para sustentar la evaluación.

---

## Criterios de Aceptación Funcionales

- **CAF-01 (Acceso condicionado desde Administración de Predios):**  
  **Dado** que el funcionario está en el módulo *Administración de Predios*,  
  **Cuando** selecciona un predio para iniciar verificación,  
  **Entonces** el sistema valida que tenga número de expediente; si no lo tiene, muestra `"El predio no cuenta con expediente asignado. Dirija al módulo de creación de expedientes"` y bloquea el acceso.

- **CAF-02 (Bloqueo por predio ya en seguimiento):**  
  **Dado** que el funcionario seleccionó un predio que ya está en seguimiento,  
  **Cuando** intenta iniciar una nueva ficha de verificación,  
  **Entonces** el sistema muestra `"Este predio ya se encuentra en proceso de seguimiento. Consulte el expediente activo"` y redirige a la consulta de expedientes.

- **CAF-03 (Registro completo de la ficha):**  
  **Dado** que el funcionario tiene un expediente predial asignado y accede al formulario de verificación,  
  **Cuando** completa todas las secciones obligatorias y hace clic en `"Guardar"`,  
  **Entonces** el sistema registra la ficha, asocia la información al expediente, muestra mensaje de éxito, actualiza el estado a `"Ficha de verificación registrada"` y recalcula el estado del semáforo.

- **CAF-04 (Evaluación de riesgo por ítem):**  
  **Dado** que el funcionario está diligenciando la ficha de verificación,  
  **Cuando** selecciona una respuesta en cualquier ítem evaluable,  
  **Entonces** el sistema habilita obligatoriamente el campo de nivel de riesgo (`0` a `3`) asociado a ese ítem y no permite guardar si queda sin asignar.

- **CAF-05 (Campos condicionales por tipo de tenedor):**  
  **Dado** que el funcionario seleccionó un tipo de tenedor/receptor en la sección correspondiente,  
  **Cuando** elige una opción del catálogo,  
  **Entonces** el sistema habilita únicamente los campos aplicables a la opción seleccionada y oculta los campos de los demás tipos.

- **CAF-06 (Validación de campos numéricos):**  
  **Dado** que el funcionario ingresa valores en los campos de porcentaje restrictivo y condicionado,  
  **Cuando** digita un valor mayor a `100`, menor a `0` o con más de 2 decimales,  
  **Entonces** el sistema muestra un mensaje de error en tiempo real, resalta el campo en rojo y no permite continuar hasta corregirlo.

- **CAF-07 (Alerta por inconsistencia de áreas):**  
  **Dado** que el funcionario ingresó el área registral y el área determinada técnicamente,  
  **Cuando** la diferencia porcentual entre ambas supera el `20%`,  
  **Entonces** el sistema muestra una alerta amarilla indicando: `"Inconsistencia catastral detectada: la diferencia entre área registral y área determinada supera el 20%. Verifique la información o documente la causa en la síntesis preliminar"`.

- **CAF-08 (Clasificación preliminar y bloqueo de programación):**  
  **Dado** que el funcionario completó la ficha y seleccionó `"No programar sin decisión superior"`,  
  **Cuando** intenta enviar el expediente a programación de visitas de campo,  
  **Entonces** el sistema bloquea la acción, muestra `"Este expediente requiere autorización de un supervisor para programar visita de campo"` y notifica al rol Supervisor / Jefe de Área.

- **CAF-09 (Cancelación con confirmación):**  
  **Dado** que el funcionario ha diligenciado parcialmente la ficha sin guardar,  
  **Cuando** hace clic en `"Cancelar"` o intenta salir del formulario,  
  **Entonces** el sistema muestra un modal de confirmación con el mensaje `"Tiene cambios sin guardar. ¿Desea descartarlos?"` y las opciones `"Descartar cambios"` y `"Continuar editando"`.

- **CAF-10 (Visualización del resumen en solo lectura):**  
  **Dado** que la ficha ha sido guardada exitosamente y finaliza la tarea,  
  **Cuando** el funcionario vuelve a consultar la pestaña,  
  **Entonces** el sistema muestra la ficha consolidada en modo solo lectura.

---

## Criterios de Aceptación No Funcionales

- **CANF-01 (Tiempo de respuesta de interfaz):**  
  **Dado** que el funcionario interactúa con el formulario de verificación,  
  **Cuando** selecciona un tipo de tenedor que habilita campos condicionales o guarda la ficha completa,  
  **Entonces** la habilitación dinámica no debe superar los `500 ms` y el guardado total no debe superar los `3 segundos` en condiciones normales de red.

- **CANF-02 (Concurrencia):**  
  **Dado** que múltiples funcionarios de distintas dependencias trabajan simultáneamente,  
  **Cuando** 50 usuarios concurrentes diligencian y guardan fichas de verificación al mismo tiempo,  
  **Entonces** el sistema debe responder en menos de `5 segundos` sin pérdida de datos ni bloqueos entre expedientes diferentes.

- **CANF-03 (Control de acceso y permisos):**  
  **Dado** que el sistema cuenta con diferentes roles de usuario,  
  **Cuando** un usuario sin el rol de `"Verificador Predial"` o `"Administrador"` intenta acceder al formulario,  
  **Entonces** el sistema deniega el acceso, redirige al inicio y registra el intento en el log de auditoría de seguridad.

- **CANF-04 (Cifrado de datos sensibles):**  
  **Dado** que la ficha contiene datos personales de tenedores y beneficiarios,  
  **Cuando** la información es almacenada en base de datos o transmitida por red,  
  **Entonces** los datos personales deben cifrarse en reposo (`AES-256`) y en tránsito (`TLS 1.3`), cumpliendo la normativa de protección de datos personales.

- **CANF-05 (Trazabilidad y auditoría):**  
  **Dado** que la ficha de verificación requiere trazabilidad documental,  
  **Cuando** el funcionario guarda o modifica información de la ficha,  
  **Entonces** el sistema registra en un log de auditoría inmutable: usuario, fecha/hora, acción realizada, IP de origen y cambios específicos.

- **CANF-06 (Accesibilidad):**  
  **Dado** que el funcionario utiliza el sistema desde una estación de trabajo estándar,  
  **Cuando** navega por el formulario utilizando únicamente el teclado,  
  **Entonces** todos los campos, listas desplegables, botones y secciones deben ser accesibles mediante tabulación cumpliendo los estándares `WCAG 2.1 nivel AA`.

- **CANF-07 (Diseño adaptable / responsive):**  
  **Dado** que el funcionario accede desde distintos dispositivos,  
  **Cuando** visualiza el formulario en resolución `1366x768` o tablet `1024x768`,  
  **Entonces** el formulario se adapta sin pérdida de funcionalidad ni desbordamiento horizontal.

- **CANF-08 (Disponibilidad y respaldo):**  
  **Dado** que el sistema soporta la operación de verificación predial,  
  **Cuando** los usuarios acceden en horario laboral (`7:00 a.m. a 5:00 p.m.`),  
  **Entonces** se garantiza una disponibilidad del `99.5%` mensual, con respaldos automáticos cada 4 horas y recuperación ante fallos en menos de 15 minutos.

- **CANF-09 (Recuperación de sesión / autoguardado):**  
  **Dado** que el funcionario diligencia una ficha extensa y ocurre una desconexión o cierre accidental del navegador,  
  **Cuando** vuelve a iniciar sesión dentro de las siguientes 2 horas,  
  **Entonces** el sistema recupera automáticamente los datos hasta el último autoguardado (ejecutado cada 60 segundos) sin pérdida de información.


### HU-06 — Registro de hallazgos y planes de mejora
* **Como** profesional en campo, **quiero** registrar hallazgos, evidencias y planes de mejora **para** documentar acciones correctivas.
* **Criterios de aceptación:**
  * Asigna automáticamente la acción recomendada según el nivel (`Verde`, `Amarillo`, `Rojo`).
  * Exige al menos un hallazgo o marcar *"No registrar hallazgos en esta visita"* para cerrar `M3`.

---

## Módulo 4: Dashboard

### HU-07 — Consulta ejecutiva por territorio y riesgo
* **Como** líder de proyecto, **quiero** filtrar indicadores, mapa y barras por departamento, municipio y semáforo **para** priorizar intervenciones.

# HU-007: Consolidación de Hallazgos, Plan de Mejora y Cierre de Verificación (M3)

- **Título de producto:** Seguimiento y Administración de Bienes Inmuebles Rurales
- **Título historia de usuario:** Consolidación de Hallazgos, Plan de Mejora y Cierre de Verificación (M3)
- **Prioridad:** Alta
- **Riesgo:** Alto
- **Mockup:** `index.html`

## Historia de Usuario

**Como** funcionario encargado del seguimiento, consolidación y cierre de la verificación predial (Analista / Gestor del SGR - Demo),  
**Quiero** registrar uno o múltiples hallazgos con cálculo automático de acciones recomendadas por nivel de riesgo (o marcar la exención de hallazgos de la visita), formular el plan de mejora o manejo predial por cada hallazgo y ejecutar el cierre de la tarea M3 bajo validaciones de secuencia y completitud,  
**Para** contar con una caracterización estructurada de novedades, compromisos trazables y un cierre formal de solo lectura que garantice la calidad y seguridad del expediente.

---

## Descripción Funcional

### Precondiciones
1. El usuario debe tener sesión activa y permisos en el módulo de *Seguimiento* / *Consolidación de Hallazgos*.
2. Las tareas correspondientes a las etapas previas (`M1` y `M2`) deben encontrarse finalizadas previamente.
3. El usuario debe encontrarse en la pestaña *Formulario* > subpestaña *Consolidación de Hallazgos* (`M3`).
4. Para el cierre definitivo de `M3`, debe cumplirse al menos una de las siguientes condiciones: existir al menos un hallazgo guardado con su plan de mejora completo, o tener marcada la casilla `"No registrar hallazgos en esta visita"`, además de contar con los soportes obligatorios cargados en la sección correspondiente.

### Datos de Entrada y Captura de Información

#### Barra de Control Superior (`M3`)
- **Botón `Nuevo Hallazgo`:** Despliega la ventana modal de registro de hallazgos.
- **Casilla de verificación `No registrar hallazgos en esta visita`:** Permite eximir el registro de hallazgos para la visita actual.

#### Modal `"Registrar / Editar Hallazgo"`
| Campo | Tipo | Obligatorio | Descripción |
| :--- | :--- | :--- | :--- |
| `Hallazgo identificado` | Texto | Sí | Título o resumen breve de la novedad detectada (ej.: `"Diferencia de área registral vs levantamiento técnico"`). |
| `Descripción clara del hallazgo` | Texto largo | Sí | Detalle descriptivo de la situación encontrada en campo o revisión documental. |
| `Tipo de hallazgo` | Lista desplegable | Sí | Clasificación del hallazgo (`Condición previa`, `Limitante productiva`, `Deterioro reciente`, `Uso inadecuado`, `Afectación ambiental`, `Conflicto de uso`, `Incumplimiento`). |
| `Nivel de riesgo (Tipo)` | Entero (`0` a `3`) | Sí | Evaluación numérica entera de `0` a `3` con etiqueta dinámica de nivel de riesgo (`RIESGO BAJO`, `RIESGO MODERADO`, `RIESGO ALTO`). |
| `Causa probable` | Lista desplegable | Sí | Origen estimado de la novedad (`Condición natural`, `Falta de asistencia técnica`, `Desconocimiento`, `Presión productiva`, `Acción de terceros`, `Conflicto interno`, `Incumplimiento`). |
| `Nivel de riesgo (Causa)` | Entero (`0` a `3`) | Sí | Evaluación numérica entera de `0` a `3` con etiqueta dinámica de nivel de riesgo. |
| `Evidencia del hallazgo` | Selección múltiple | Sí | Soportes asociados (`Foto`, `GPS`, `Entrevista`, `Acta`, `Imagen satelital`, `Informe técnico`, `Concepto previo`). |
| `Nivel del hallazgo` | Lista desplegable | Sí | Severidad consolidada del hallazgo (`Verde`, `Amarillo`, `Rojo`). |
| `Acción recomendada (Automática por nivel)` | Solo lectura | Automático | Casillas marcadas automáticamente según `Nivel del hallazgo`: `Verde` = `"Seguimiento ordinario"`; `Amarillo` = `"Recomendaciones técnicas y seguimiento"` y `"Plan de mejora con plazo y responsable"`; `Rojo` = `"Activar ruta institucional, emitir concepto técnico, jurídico/ambiental y posible suspensión"`. |

#### Sección `"Plan de Mejora o Manejo Predial"` (por tarjeta de hallazgo)
| Campo | Tipo | Obligatorio | Descripción |
| :--- | :--- | :--- | :--- |
| `Hallazgo identificado (referencia)` | Texto (solo lectura) | Automático | Hereda el texto del hallazgo registrado como referencia de la tarjeta. |
| `Acción de mejora` | Texto / Área de texto | Sí | Acción definida para atender el hallazgo (técnica, correctiva o preventiva). |
| `Responsable` | Texto / Área de texto | Sí | Actor o área responsable de ejecutar la acción. |
| `Plazo` | Texto / Área de texto | Sí | Horizonte de tiempo definido para la ejecución. |
| `Apoyo requerido` | Texto / Área de texto | Sí | Recursos o apoyos técnicos/operativos necesarios. |
| `Evidencia esperada` | Texto / Área de texto | Sí | Entregable o soporte que verificará el cumplimiento. |
| `Seguimiento` | Texto / Área de texto | Sí | Estado de avance del compromiso (`Pendiente`, `En curso`, `Cumplido`). |

#### Acciones de Guardado y Cierre
- **Botón `Guardar Plan para este Hallazgo`:** Valida y guarda los campos del plan de mejora asociados a la tarjeta específica.
- **Botón `Finalizar Tarea M3`:** Ejecuta las validaciones previas al cierre definitivo del análisis `M3` mediante modal de confirmación (`"Confirmar y cerrar análisis"`).

### Datos de Salida
- Tarjetas individuales renderizadas dinámicamente en el listado de `M3` con los atributos del hallazgo y su bloque inferior de *Plan de Mejora o Manejo Predial*.
- Actualización del indicador de nivel de riesgo del predio (semáforo).
- Modales o notificaciones informando guardados exitosos, campos obligatorios faltantes o validaciones pendientes antes del cierre.
- Al confirmar el cierre exitoso de `M3`: expediente en estado de solo lectura inalterable, banner superior `"Análisis finalizado — Información de solo lectura"` e inhabilitación de botones de edición/cierre.

### Flujo Principal
1. **Registro de hallazgos (`0` a `N`):** El usuario ingresa a *Consolidación de Hallazgos* (`M3`), hace clic en **Nuevo Hallazgo**, completa los campos requeridos en el modal, observa la selección automática de **Acción recomendada** según el nivel y guarda. El sistema renderiza la tarjeta del hallazgo en el listado.
2. **Formulación del plan de mejora:** Dentro de la tarjeta creada, el usuario verifica la referencia en solo lectura, diligencia los 6 campos obligatorios de *Plan de Mejora o Manejo Predial* y hace clic en **Guardar Plan para este Hallazgo**. El sistema valida y confirma el guardado individual.
3. **Cierre de la tarea `M3`:** Una vez completadas las etapas previas (`M1` y `M2`), los planes de mejora de los hallazgos registrados (o marcada la exención de hallazgos) y los soportes requeridos, el usuario hace clic en **Finalizar Tarea M3** y confirma en el modal emergente. El sistema bloquea la edición y registra el cierre en la trazabilidad del expediente.

### Flujos Alternos / Excepciones
- **FA-01 (Exención `"No registrar hallazgos en esta visita"`):** Si se marca sin hallazgos previos, se inhabilita **Nuevo Hallazgo** y se atenúa el contenedor de tarjetas. Si ya existen hallazgos creados, se solicita confirmación antes de eliminarlos.
- **FA-02 (Edición o eliminación de tarjeta):** El usuario puede editar un hallazgo existente abriendo el modal precargado o eliminar una tarjeta previa confirmación.
- **FA-03 (Campos obligatorios incompletos en modal o plan):** Si faltan campos obligatorios al guardar un hallazgo o un plan de mejora, el sistema bloquea el guardado y muestra una notificación detallando los campos pendientes.
- **FA-04 (Etapas previas pendientes al cerrar `M3`):** Si `M1` o `M2` no están finalizadas al presionar **Finalizar Tarea M3**, el sistema detiene el cierre e informa que deben cerrarse previamente.
- **FA-05 (Falta de hallazgos, exención o plan completo al cerrar `M3`):** Si no hay hallazgos ni exención marcada, o si algún hallazgo tiene su plan de mejora incompleto, el sistema impide el cierre y señala las condiciones pendientes.
- **FA-06 (Cancelación en modal de cierre):** Si el usuario cancela en el modal de confirmación de cierre, permanece en `M3` en modo edición.

---

## Actores Involucrados
- **Funcionario Verificador / Consolidador (Actor primario):** Registra hallazgos, formula planes de mejora y ejecuta el cierre de `M3`.
- **SGR - Demo (Sistema):** Valida reglas de negocio, calcula acciones automáticas, actualiza el semáforo, controla la secuencia de cierre y bloquea la edición post-cierre.

---

## Reglas de Negocio
- **RN-01 - Creación independiente de hallazgos:** Cada hallazgo registrado en el modal genera una entidad/tarjeta independiente asociada al expediente y sirve de base para su plan de mejora.
- **RN-02 - Automatización de acción recomendada por nivel:** El campo de acción recomendada en el modal es de solo lectura y se marca automáticamente según el nivel (`Verde`, `Amarillo`, `Rojo`).
- **RN-03 - Escala numérica de riesgos:** Las evaluaciones numéricas de riesgo del tipo y de la causa se restringen a valores enteros entre `0` y `3`.
- **RN-04 - Cálculo del semáforo por mayor gravedad:** El semáforo del predio refleja el nivel de mayor gravedad entre los hallazgos registrados (`Rojo` > `Amarillo` > `Verde`), respetando las reglas generales del cálculo del semáforo.
- **RN-05 - Independencia de guardado del plan:** El guardado del plan de mejora es individual por tarjeta (`1:1` con el hallazgo) y no exige que otros hallazgos estén guardados en ese mismo instante.
- **RN-06 - Secuencia estricta y no edición post-cierre:** Para cerrar `M3` deben estar cerradas `M1` y `M2`, cumplirse la condición de hallazgos/exención y completarse los planes de mejora y soportes. Tras confirmar el cierre, los campos y botones de edición quedan bloqueados permanentemente con el banner de solo lectura.

---

## Criterios de Aceptación Funcionales

- **CAF-01 (Creación de hallazgo con acción automática):**  
  **Dado** que el usuario está en la subpestaña *Consolidación de Hallazgos* (`M3`),  
  **Cuando** hace clic en `"Nuevo Hallazgo"`, completa los campos obligatorios y selecciona el `"Nivel del hallazgo"`,  
  **Entonces** el sistema marca automáticamente las casillas correspondientes en `"Acción recomendada"` en modo solo lectura y, al guardar, renderiza la tarjeta del hallazgo en el listado.

- **CAF-02 (Exención explícita de hallazgos):**  
  **Dado** que no se identificaron novedades en la visita al predio,  
  **Cuando** el usuario marca la casilla `"No registrar hallazgos en esta visita"`,  
  **Entonces** el sistema inhabilita la creación de nuevos hallazgos y atenúa el contenedor de tarjetas (solicitando confirmación si había hallazgos previos).

- **CAF-03 (Edición y eliminación de tarjetas de hallazgo):**  
  **Dado** que existen hallazgos registrados en la lista `M3`,  
  **Cuando** el usuario hace clic en editar o eliminar una tarjeta,  
  **Entonces** el sistema abre el modal precargado para edición o solicita confirmación para remover la tarjeta.

- **CAF-04 (Guardado individual del plan de mejora):**  
  **Dado** que existe una tarjeta de hallazgo en `M3`,  
  **Cuando** el usuario completa los 6 campos obligatorios del *Plan de Mejora o Manejo Predial* y presiona `"Guardar Plan para este Hallazgo"`,  
  **Entonces** el sistema valida los datos, los asocia al hallazgo correspondiente y muestra confirmación de guardado exitoso.

- **CAF-05 (Validación de campos obligatorios del plan y referencia en solo lectura):**  
  **Dado** que se visualiza el bloque *Plan de Mejora o Manejo Predial* dentro de una tarjeta,  
  **Cuando** el campo de referencia muestra el hallazgo en modo solo lectura y el usuario intenta guardar con campos obligatorios vacíos,  
  **Entonces** el sistema impide la alteración manual de la referencia y detiene el guardado listando los campos pendientes.

- **CAF-06 (Control de secuencia `M1` y `M2` y condición de hallazgos al cerrar `M3`):**  
  **Dado** que el usuario presiona `"Finalizar Tarea M3"`,  
  **Cuando** `M1` o `M2` están pendientes, o no existen hallazgos guardados con plan completo ni está marcada la exención de hallazgos,  
  **Entonces** el sistema bloquea el cierre y muestra el aviso correspondiente indicando qué condición debe cumplirse.

- **CAF-07 (Cierre definitivo y modo solo lectura inalterable):**  
  **Dado** que `M1` y `M2` están cerrados, `M3` cumple las validaciones de hallazgos/planes y los soportes obligatorios están cargados,  
  **Cuando** el usuario presiona `"Confirmar y cerrar análisis"` en el modal,  
  **Entonces** el sistema cierra `M3`, muestra el banner `"Análisis finalizado — Información de solo lectura"` y bloquea permanentemente los controles de edición.

---

## Criterios de Aceptación No Funcionales

- **CANF-01 (Tiempo de respuesta en interfaz):**  
  **Dado** que el usuario guarda o modifica un hallazgo o plan de mejora, o confirma el cierre de `M3`,  
  **Cuando** la aplicación actualiza las tarjetas, modales o estado de bloqueo,  
  **Entonces** el tiempo de respuesta visual no debe superar `1 segundo`.

- **CANF-02 (Usabilidad, claridad visual y mensajes de error):**  
  **Dado** que el usuario interactúa con el modal de hallazgos, las tarjetas de plan de mejora o la vista cerrada de `M3`,  
  **Cuando** omite campos requeridos o consulta un expediente finalizado,  
  **Entonces** el sistema muestra mensajes claros con los nombres de los campos faltantes, mantiene separación visual clara entre bloques y conserva el banner de solo lectura de forma persistente.


# HU-ADM-DAT-PAR-009: Configuración Paramétrica del Semáforo

- **Título de producto:** Seguimiento y Administración de Bienes Inmuebles Rurales
- **Título historia de usuario:** Configuración Paramétrica del Semáforo
- **Prioridad:** Alta
- **Mockup:** `index.html`

## Historia de Usuario

**Como** Administrador del sistema o Coordinador de gestión territorial y catastral (usuario con rol de configuración de formularios de seguimiento),  
**Quiero** gestionar de forma autónoma los parámetros que alimentan el cálculo del semáforo de riesgo —incluyendo la edición de preguntas/variables, asignación de pesos, definición de escalas de riesgo, configuración de gatillos automáticos (`ROJO` y `AMARILLO`) y ajuste de umbrales de rangos de color— mediante un módulo de administración paramétrica,  
**Para** permitir que la evaluación de riesgo de los predios se adapte a los criterios operativos vigentes sin requerir modificaciones de código fuente, garantizando trazabilidad de cambios, consistencia de configuraciones y auditoría de las reglas de negocio aplicadas en cada evaluación.

---

## Descripción Funcional

### Precondiciones
1. El usuario debe tener sesión iniciada en el sistema con el rol `"Administrador de Configuración"` o `"Coordinador de Seguimiento"`.
2. Debe existir al menos un formulario de evaluación base creado en el sistema al cual asociar la configuración paramétrica del semáforo.
3. El usuario debe contar con permisos de escritura sobre el módulo *Administración de Parámetros del Semáforo*.

### Datos de Entrada

#### Configuración General de Umbrales (Semáforo Global)
| Campo | Tipo | Obligatorio | Descripción |
| :--- | :--- | :--- | :--- |
| `Umbral Verde – Amarillo` | Decimal (3,2) | Sí | Define el punto exacto donde el desempeño pasa de ser óptimo (`Verde`) a requerir atención (`Amarillo`). Valor por defecto: `33.33`. |
| `Umbral Amarillo – Rojo` | Decimal (3,2) | Sí | Límite crítico. Define el punto donde el desempeño pasa de alerta preventiva (`Amarillo`) a estado crítico (`Rojo`). Valor por defecto: `66.66`. |

#### Variables de la Grilla Paramétrica
| Campo | Tipo | Obligatorio | Descripción |
| :--- | :--- | :--- | :--- |
| `modulo` | String (50) | Sí | Identificador del formulario o módulo de evaluación al que se asocia la configuración. |
| `seccion` | String (50) | Sí | Agrupación lógica de campos relacionados dentro del formulario para facilitar su diligenciamiento. |
| `descripcion` | String (100) | Sí | Descriptivo de la versión o ítem paramétrico (ej.: `"Configuración Base Predios Rurales"`). |
| `variable` | String (500) | Sí | Texto de la pregunta o criterio visible para el evaluador en el formulario. |
| `peso_pregunta` | Int / Decimal (> 0) | Sí | Ponderación numérica que tendrá la pregunta en el cálculo del semáforo. |
| `escala_minima` | Int | Sí | Valor mínimo de la escala de riesgo (por defecto `0`). |
| `escala_maxima` | Int | Sí | Valor máximo de la escala de riesgo (por defecto `3`). |
| `gatillo` | Boolean | No | Indica si la pregunta tiene configurado un disparador automático de alerta (`true` / `false`). |
| `tipo_gatillo` | String | Condicional | Tipo de disparador: `"ROJO"`, `"AMARILLO"` o `"VERDE"` (obligatorio si `gatillo = true`). |

### Datos de Salida
- **Objeto de Configuración de Umbrales Actualizado:** `umbral_verde_amarillo` (ej. `33.33`) y `umbral_amarillo_rojo` (ej. `66.66`).
- **Registro de Dato Paramétrico Actualizado:** `descripcion`, `variable`, `peso_pregunta`, `escala_minima`, `escala_maxima`, `gatillo` (`true` / `false`), `tipo_gatillo`.

### Flujo Principal
1. **Entrada y Control de Acceso:** El usuario con rol Administrador ingresa al módulo de *Datos Paramétricos*. Si no cuenta con el rol, el sistema deniega el acceso.
2. **Visualización de la Vista:** Se renderiza el panel general con los umbrales predeterminados (`33.33` y `66.66`) y la grilla paramétrica con sus 10 columnas.
3. **Actualización de Umbrales Globales:**
   - El Administrador ajusta los límites numéricos y hace clic en **Guardar Umbrales**.
   - El sistema valida la máscara decimal y el orden ascendente, desplegando una ventana emergente (Modal) con el resumen de los valores actualizados.
   - Al confirmar, se actualiza la configuración activa.
4. **Edición de Parámetro en Grilla:**
   - El Administrador ubica el registro en la grilla mediante filtros (`Módulo`, `Sección`, `Variable`).
   - Presiona **Editar** en la fila requerida.
   - El modal carga la información precargada manteniendo los campos `Módulo` y `Sección` bloqueados.
   - Si cambia `Gatillo` a `false`, el campo `Tipo Gatillo` se inhabilita automáticamente y limpia su valor.
   - Presiona **Guardar**: la grilla refresca la fila en pantalla y el modal se cierra.

### Flujos Alternos / Excepciones
- **FA-01 (Validación de umbrales inconsistentes):** Si `umbral_verde_amarillo >= umbral_amarillo_rojo` o algún valor está fuera del rango `0.00` a `100.00`, el sistema resalta los campos en rojo y muestra: `"Los umbrales de rangos deben estar en orden ascendente y dentro del rango 0 a 100."`, impidiendo guardar.
- **FA-02 (Pregunta sin peso asignado):** Si `peso_pregunta` queda vacío, nulo o `<= 0`, el sistema bloquea el guardado y muestra: `"El peso de la pregunta debe ser un número mayor a cero."`.
- **FA-03 (Gatillo incompleto):** Si `gatillo` es `true` y `tipo_gatillo` no tiene una selección válida, el sistema bloquea el botón **Guardar** y muestra: `"El gatillo para la pregunta [Descripción] está incompleto. Debe seleccionar un tipo de gatillo válido (AMARILLO, ROJO o VERDE)."`.
- **FA-04 (Conflicto al modificar parámetro con fichas activas):** Si la variable modificada está en uso en fichas en proceso de diligenciamiento, el sistema despliega una advertencia solicitando confirmación antes de aplicar el cambio.
- **FA-05 (Cancelación de edición en modal):** Al hacer clic en **Cancelar** o cerrar el modal, se descartan los cambios y la grilla mantiene los datos originales intactos.
- **FA-06 (Datos obligatorios incompletos):** Si `Descripción`, `Variable`, `Peso` o `Escalas` están vacíos, se resaltan los campos y se muestra: `"Por favor complete todos los campos requeridos para actualizar el dato paramétrico."`.

---

## Actores Involucrados
- **Administrador / Coordinador (Actor primario):** Gestiona la configuración paramétrica del semáforo, define reglas de negocio y activa parámetros de evaluación.
- **Evaluador / Profesional de Seguimiento (Actor secundario):** Usuario operativo que consume la configuración activa al diligenciar los formularios de verificación y diagnóstico.
- **Base de Datos / SGR - Demo (Sistema):** Almacena las versiones de configuración y parametrizaciones de gatillos.

---

## Reglas de Negocio
- **RN-P01 - Edición Directa de Parámetros:** La configuración paramétrica se edita directamente sobre el módulo y los cambios guardados aplican inmediatamente para nuevas evaluaciones.
- **RN-P02 - Validación de Consistencia al Guardar:**
  - Los umbrales deben cumplir: `0 <= Umbral Verde–Amarillo < Umbral Amarillo–Rojo <= 100`.
  - El `peso_pregunta` debe ser estrictamente mayor a cero (`> 0`).
  - Si `gatillo = true`, debe seleccionarse un `tipo_gatillo` válido (`AMARILLO`, `ROJO` o `VERDE`).
- **RN-P03 - Peso de Preguntas:** Campo editable numérico positivo (`> 0`) que determina la ponderación de cada variable en el cálculo del índice global.
- **RN-P04 - Escalas y Gatillos:** Las escalas mínima y máxima definen el rango de puntuación aplicable. Solo puede existir un `tipo_gatillo` activo por registro; si `gatillo = false`, el tipo se asigna automáticamente a sin valor.
- **RN-P05 - Umbrales del Semáforo Global:** Valores por defecto `33.33` (Verde–Amarillo) y `66.66` (Amarillo–Rojo), modificables manteniendo siempre orden ascendente.

---

## Criterios de Aceptación Funcionales

- **CA-ACC-01 (Acceso permitido a rol Administrador):**  
  **Dado** que el usuario ha iniciado sesión con el rol Administrador,  
  **Cuando** navega hacia el módulo de *Datos Paramétricos*,  
  **Entonces** el sistema le permite ingresar y visualizar la vista completa con todas sus funcionalidades activas.

- **CA-ACC-02 (Restricción de acceso a roles no autorizados):**  
  **Dado** que el usuario ha iniciado sesión con un rol diferente a Administrador (ej. Consultor u Operativo),  
  **Cuando** intenta acceder a la vista de *Datos Paramétricos*,  
  **Entonces** el sistema deniega el acceso, muestra un mensaje de error de autorización y redirige al módulo principal.

- **CA-FIL-01 (Búsqueda con filtros de la grilla):**  
  **Dado** que el usuario Administrador se encuentra en la vista *Datos Paramétricos*,  
  **Cuando** selecciona o ingresa criterios en los filtros (`Módulo`, `Sección` y/o `Variable`) y presiona filtrar,  
  **Entonces** la grilla actualiza los resultados mostrando únicamente los registros coincidentes.

- **CA-UMB-01 (Valores por defecto del Semáforo Global):**  
  **Dado** que el Administrador carga por primera vez la vista *Datos Paramétricos*,  
  **Cuando** visualiza el bloque *Configuración General de Umbrales*,  
  **Entonces** los campos presentan por defecto los valores `33.33` (`Verde–Amarillo`) y `66.66` (`Amarillo–Rojo`).

- **CA-UMB-02 (Validación de formato numérico de umbrales):**  
  **Dado** que el Administrador modifica los valores de los umbrales,  
  **Cuando** ingresa un valor numérico y pierde el foco del campo,  
  **Entonces** el campo valida el formato decimal (`000.00`) y formatea el texto automáticamente.

- **CA-UMB-03 (Confirmación al guardar umbrales):**  
  **Dado** que el Administrador ha ingresado valores válidos de umbrales,  
  **Cuando** hace clic en el botón guardar,  
  **Entonces** el sistema despliega una ventana emergente modal confirmando los valores guardados para la configuración del semáforo.

- **CA-GRI-01 (Estructura de columnas visibles):**  
  **Dado** que la grilla de *Datos Paramétricos* se renderiza en pantalla,  
  **Cuando** el Administrador revisa la tabla,  
  **Entonces** visualiza las 10 columnas configuradas: `Módulo`, `Sección`, `Descripción`, `Variable`, `Peso Pregunta`, `Escala Mínima`, `Escala Máxima`, `Gatillo`, `Tipo Gatillo` y `Acciones`.

- **CA-MED-01 (Apertura y precarga de modal de edición):**  
  **Dado** que el Administrador ubica un registro en la grilla,  
  **Cuando** hace clic en el botón **Editar**,  
  **Entonces** se abre el modal cargando los datos de la fila seleccionada con `Módulo` y `Sección` deshabilitados.

- **CA-MED-02 (Regla de dependencia Gatillo y Tipo Gatillo):**  
  **Dado** que el Administrador tiene abierto el modal de edición,  
  **Cuando** cambia `Gatillo` a `false`,  
  **Entonces** `Tipo Gatillo` limpia su valor y se deshabilita; si cambia a `true`, el campo se habilita.

- **CA-MED-03 (Guardar cambios desde el modal):**  
  **Dado** que el Administrador ha modificado la información en el formulario modal,  
  **Cuando** hace clic en **Guardar**,  
  **Entonces** el sistema actualiza la fila correspondiente en la grilla con los nuevos valores y cierra el modal.

---

## Criterios de Aceptación No Funcionales

- **CNF-01 (Tiempo de Respuesta de la Interfaz):**  
  **Dado** que el Administrador realiza una acción en la vista (abrir modal, aplicar filtros o guardar),  
  **Cuando** interactúa con los controles,  
  **Entonces** el sistema responde en menos de `1 segundo` sin recargar la página completa.

- **CNF-02 (Consistencia Visual y Estilos):**  
  **Dado** que se muestran modales o componentes en la vista de *Datos Paramétricos*,  
  **Cuando** el usuario visualiza los elementos en pantalla,  
  **Entonces** la paleta de colores, tipografía y diseño se alinean con la guía de estilos del prototipo.

- **CNF-03 (Seguridad de Datos):**  
  **Dado** que un usuario intenta enviar una petición para actualizar umbrales o parámetros,  
  **Cuando** la petición llega al servidor,  
  **Entonces** el sistema valida permisos de rol antes de procesar el cambio, impidiendo modificaciones no autorizadas.
