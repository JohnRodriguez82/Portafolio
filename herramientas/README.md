# Herramientas (`herramientas/`)

Colección de utilidades y aplicaciones desarrolladas en Python para automatización operativa, seguimiento de casos y gestión de obligaciones contractuales. Todo el contenido está anonimizado o utiliza datos de prueba con fines demostrativos.

## Contenido

| Carpeta | Propósito | Componentes clave |
| :--- | :--- | :--- |
| `CasosSeguimiento/` | Seguimiento y control de casos con lectura de planillas, correo, base de datos y programación de tareas. | `app.py`, `excel_parser.py`, `email_processor.py`, `scheduler_service.py`, `ejemplo_casos.csv`, `ejemplo_casos.xlsx` |
| `ObligacionesContractuales/` | Aplicación web modular para carga masiva, gestión de contratos, evidencias, reportes PDF y diagnósticos. | `run.py`, `app/blueprints/`, `app/services/`, `app/templates/`, `pdf_generator.py`, `vision_analyzer.py` |

## Cómo empezar

1. Entra a la carpeta de la herramienta que quieras revisar (`CasosSeguimiento/` o `ObligacionesContractuales/`).
2. Revisa su `README.md` interno para variables de entorno, credenciales o rutas locales.
3. Instala las dependencias de esa herramienta (`pip install -r requirements.txt`) en un entorno aislado antes de ejecutarla.

## Notas de higiene y privacidad
* Los archivos en `static/pdfs/generados/` y `static/uploads/evidencias/` corresponden a pruebas o muestras anonimizadas.
* Evita versionar secretos, tokens, bases locales con datos reales o salidas sensibles; apóyate en el `.gitignore` del repositorio.

