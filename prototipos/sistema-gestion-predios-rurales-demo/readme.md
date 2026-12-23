# Sistema de Gestión de Predios Rurales (SGP) — Demo Interactiva

Prototipo funcional en HTML, CSS (Tailwind CSS) y JavaScript puro diseñado para demostrar el flujo de análisis de requerimientos, reglas de negocio y experiencia de usuario en la **agrupación de predios rurales y gestión de etapas de asignación de derechos**.

> **Aviso de anonimización:** Todos los datos, nombres de personas, ubicaciones, expedientes, códigos catastrales, folios de matrícula e identificadores institucionales contenidos en este prototipo son completamente ficticios y fueron generados únicamente con fines de demostración en portafolio.

## Funcionalidades principales

1. **Inicio de sesión y panel de módulos**
   * Acceso con usuario de demostración (`usuario.demo`).
   * Navegación centralizada entre **Administración de Predios** y **Bandeja de Trabajo**.
2. **Registro de Predios**
   * Vista tabular de predios rurales con información básica, estado, expediente y código catastral ficticio.
3. **Agrupación de Predios para Asignación de Derechos (Demo)**
   * Creación, edición y eliminación (CRUD) de agrupaciones por número de finca.
   * Cálculo automático de **total de predios** y **total de área (ha)**.
   * Filtros combinados por número de finca, IUP, expediente y usuario asignado.
   * Reglas de negocio integradas:
     * Número de finca único.
     * Solo se permiten agrupar predios que tengan expediente asignado.
     * No se permite editar agrupaciones en estado **Finalizado**.
     * Solo se permite remover predios que se encuentren en la etapa inicial (**Prealistamiento**).
     * Solo se permite eliminar agrupaciones en estado **Iniciado**.
4. **Bandeja de Trabajo y Gestión del Proceso**
   * Sincronización automática entre la agrupación creada y los registros en bandeja.
   * Flujo de avance por etapas consecutivas:
     `Prealistamiento` → `Términos de referencia` → `Convocatoria y listado elegibles` → `Salidas graficas e ITJ definitivo` → `Comité y adjudicación` → `Archivo`.
   * Vista de gestión con pestañas modulares por componente (**Insumos Base**, **Social**, **Técnico**, **Agronómico**, **Jurídico** y **Diseño de Parcelación**).

## Documentación funcional
* [Especificaciones funcionales](docs/especificaciones_funcionales.md)
* [Historias de usuario](docs/historias-de-usuario-sistema-de-gestión-de-predios-rurales.md)

## Tecnologías utilizadas

* **HTML5**
* **Tailwind CSS** (vía CDN)
* **JavaScript (ES6)** sin frameworks externos
* **Font Awesome 6** para iconografía

## Estructura del proyecto

```text
sistema-gestion-predios-rurales-demo/
├── index.html                        # Prototipo interactivo completo (SPA)
├── docs/
│   └── especificaciones_funcionales.md  # Reglas de negocio y flujo de etapas
├── .gitignore
├── LICENSE
└── README.md
```

## Cómo ejecutarlo localmente

1. Clona o descarga este repositorio.
2. Abre el archivo `index.html` directamente en cualquier navegador web moderno (no requiere servidor ni instalación de dependencias).
3. En la pantalla de acceso, haz clic en **Ingresar al Sistema**.

## Licencia

Distribuido bajo la licencia [MIT](LICENSE).
