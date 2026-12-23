# Portafolio — Ingeniería de Sistemas, SIG, Analítica y Requerimientos

Repositorio de proyectos, herramientas y prototipos funcionales desarrollados con fines demostrativos. Combina análisis y visualización de datos, automatización de procesos, arquitectura web en Python y documentación/modelado funcional de sistemas.

> **Nota de privacidad y alcance:** Todo el contenido de este repositorio está anonimizado o usa datos ficticios con fines demostrativos. Los prototipos HTML/JS representan flujos y reglas de negocio de referencia, no sistemas productivos.

## Contenido del repositorio

| Carpeta | Enfoque | Descripción breve | Stack / Formato |
| :--- | :--- | :--- | :--- |
| `dashboard-dias-laborales-streamlit/` | Analítica y QA de datos | Tablero interactivo con deduplicación, KPIs, gráficos, arquitectura documentada y pruebas unitarias. | Python, Streamlit, `src/`, `tests/` |
| `herramientas/CasosSeguimiento/` | Automatización operativa | Gestión y seguimiento de casos con parsers de Excel/CSV, correo, BD y programación de tareas. | Python, CSV/XLSX, Scheduler |
| `herramientas/ObligacionesContractuales/` | Backend y servicios | Aplicación modular con blueprints, servicios, reportes PDF, carga masiva y utilidades de diagnóstico. | Python, Flask/Servicios, HTML/PDF |
| `prototipos/seguimiento-bienes-rurales-demo/` | Ingeniería de requerimientos | Demo interactivo de parametrización, asignación, formularios M1–M3, dashboard y documentación en `docs/`. | HTML/CSS/JS, Markdown |
| `prototipos/sistema-gestion-predios-rurales-demo/` | Ingeniería de requerimientos | Demo interactivo de gestión predial con especificaciones funcionales e historias de usuario en `docs/`. | HTML/CSS/JS, Markdown |

## Cómo explorar cada bloque

### 1. Dashboard en Streamlit
Revisa `dashboard-dias-laborales-streamlit/README.md` y `requirements.txt` para instalar dependencias, ejecutar `app.py` y correr las pruebas en `tests/`. *(Revisa que el archivo de ignorados de esa carpeta se llame `.gitignore` si vas a añadir entornos locales.)*

### 2. Herramientas en `herramientas/`
Consulta `herramientas/readme.md` (o el `README.md` interno de `CasosSeguimiento` y `ObligacionesContractuales`) para ver variables de configuración, ejemplos de entrada y scripts de arranque.

### 3. Prototipos funcionales en `prototipos/`
Abre el `index.html` de cada demo directamente en un navegador moderno; no requieren servidor. Para el detalle de reglas y criterios de aceptación, revisa sus carpetas `docs/`.

### Entorno de desarrollo
Incluye configuración base en `.devcontainer/devcontainer.json` para trabajar en un entorno reproducible.

## Perfil y contacto
* **Áreas:** Análisis de requerimientos, diseño funcional, QA/UAT, modelado y analítica de datos, SIG y automatización en Python.
* **Enlaces:** Agrega aquí tu perfil de LinkedIn, Git y hoja de vida actualizada.

