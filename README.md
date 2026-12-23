# Portafolio — Analítica de Datos, Requerimientos y Automatización

Repositorio de proyectos, herramientas y prototipos funcionales desarrollados con fines demostrativos. Muestra un enfoque de **ciclo completo**: entender la necesidad del usuario, modelarla en especificaciones y prototipos, automatizar su ejecución en Python y transformar los datos resultantes en indicadores claros para la toma de decisiones.

> **Nota de privacidad y alcance:** Todo el contenido de este repositorio está anonimizado o usa datos ficticios con fines demostrativos. Los prototipos HTML/JS representan flujos y reglas de negocio de referencia, no sistemas productivos.

## Contenido del repositorio (ciclo completo)

| Etapa | Carpeta | Descripción breve | Stack / Formato |
| :--- | :--- | :--- | :--- |
| **1. Entender y modelar** | [`prototipos/seguimiento-bienes-rurales-demo/`](prototipos/seguimiento-bienes-rurales-demo/README.md) | Demo interactivo de parametrización, asignación, formularios M1–M3, dashboard y documentación funcional en `docs/`. | HTML/CSS/JS, Markdown |
| **1. Entender y modelar** | [`prototipos/sistema-gestion-predios-rurales-demo/`](prototipos/sistema-gestion-predios-rurales-demo/README.md) | Demo interactivo de gestión predial con especificaciones funcionales e historias de usuario en `docs/`. | HTML/CSS/JS, Markdown |
| **2. Construir y automatizar** | [`herramientas/CasosSeguimiento/`](herramientas/CasosSeguimiento/README.md) | Gestión y seguimiento de casos con parsers de Excel/CSV, correo, base de datos y programación de tareas. | Python, CSV/XLSX, Scheduler |
| **2. Construir y automatizar** | [`herramientas/ObligacionesContractuales/`](herramientas/ObligacionesContractuales/README.md) | Aplicación modular con blueprints, servicios, reportes PDF, carga masiva y utilidades de diagnóstico. | Python, Flask/Servicios, HTML/PDF |
| **3. Analizar y decidir** | [`dashboard-dias-laborales-streamlit/`](dashboard-dias-laborales-streamlit/README.md) | Tablero interactivo con deduplicación, KPIs, gráficos, arquitectura documentada y pruebas unitarias. | Python, Streamlit, `src/`, `tests/` |

## Cómo explorar cada etapa

### 1. Prototipos funcionales en `prototipos/`
Abre el `index.html` de cada demo directamente en un navegador moderno; no requieren servidor. Para el detalle de reglas y criterios de aceptación, revisa sus carpetas `docs/` (`especificaciones_funcionales.md` e `historias_de_usuario.md`).

### 2. Herramientas en `herramientas/`
Consulta [`herramientas/README.md`](herramientas/README.md) (o el `README.md` interno de `CasosSeguimiento` y `ObligacionesContractuales`) para ver variables de configuración, ejemplos de entrada y scripts de arranque.

### 3. Dashboard en Streamlit
Revisa [`dashboard-dias-laborales-streamlit/README.md`](dashboard-dias-laborales-streamlit/README.md) y `requirements.txt` para instalar dependencias, ejecutar `app.py` y correr las pruebas en `tests/`.

### Entorno de desarrollo
Incluye configuración base en `.devcontainer/devcontainer.json` para trabajar en un entorno reproducible.

## Perfil y contacto
* **Enfoque:** Analítica de datos de punta a punta, levantamiento de requerimientos, diseño funcional, QA/UAT, SIG y automatización en Python.
* **Enlaces:** Agrega aquí tu perfil de LinkedIn, Git y hoja de vida actualizada.
