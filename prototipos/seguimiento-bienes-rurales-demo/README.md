# Seguimiento y Administración de Bienes Inmuebles Rurales (Demo)

Prototipo funcional interactivo (HTML/CSS/JS puro, sin backend) que modela el ciclo de gestión, diagnóstico y seguimiento en campo de predios rurales.

> **Nota:** Todos los nombres, expedientes, correos y datos mostrados en este demo son ficticios y tienen fines exclusivamente demostrativos.

## Módulos incluidos
* **Inicio:** Resumen de la arquitectura funcional de formularios y seguimiento en campo.
* **Datos Paramétricos:** Configuración de preguntas por módulo (`M1`, `M2`, `M3`), pesos, escalas, disparadores (*gatillos*) y umbrales globales del semáforo.
* **Administración de Predios:** Filtros avanzados, grilla de consulta y asignación masiva a la bandeja de seguimiento con validación de duplicados.
* **Seguimiento y Gestión:** Bandeja con semáforo de riesgo, reasignación, y formulario de 3 pestañas con *accordion*, barra de navegación *scroll-spy*, bloqueo secuencial (`M1 -> M2 -> M3`) y gestión dinámica de hallazgos y planes de mejora.
* **Dashboard:** Indicadores de estado, mapa SVG de distribución geográfica y gráficos de progreso por semáforo, subdirección, hallazgos y usuarios.

## Documentación funcional
* [Especificaciones funcionales](docs/especificaciones_funcionales.md)
* [Historias de usuario](docs/historias_de_usuario.md)

## Cómo ejecutarlo
Abre `index.html` directamente en cualquier navegador moderno (no requiere servidor ni instalación).

## Licencia
Distribuido bajo la licencia [MIT](LICENSE).
