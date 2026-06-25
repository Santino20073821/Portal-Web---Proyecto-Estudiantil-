

**APORTES DE LA CÉLULA: PRODUCTO, ALCANCE Y REQUERIMIENTOS (MÓDULO 3\)**

**1\. Aporte a la Visión Inicial del Proyecto**

 **A. Problema que resuelve el portal laboral educativo**

El mercado laboral actual exige a los estudiantes y graduados contar con competencias técnicas validadas y proyectos reales. Los portales de empleo genéricos no logran conectar de forma efectiva las necesidades de reclutamiento de las empresas con los trayectos académicos específicos, los proyectos prácticos y el historial de aprendizaje de los alumnos dentro de la institución, generando una brecha de información y oportunidades desaprovechadas.

**B. Usuarios principales**

Estudiantes / Postulantes: Buscan registrar su perfil, cargar sus proyectos prácticos, ver ofertas laborales personalizadas y aplicar a oportunidades acordes a su trayecto formativo.

Empresas / Reclutadores: Buscan publicar ofertas laborales, visualizar perfiles académicos de estudiantes y buscar talentos filtrando por competencias específicas verificadas.

Administradores / Docentes: Encargados de gestionar la plataforma, validar la información académica inicial y supervisar las interacciones básicas dentro del portal.

**C. Alcance inicial y exclusiones**

Qué entra: Creación de perfiles de usuarios (alumnos y empresas), un buscador/tablero básico de ofertas de empleo y un flujo simplificado de postulaciones.

Qué queda fuera (Por ahora):No se desarrollarán pasarelas de pago, no habrá sistemas complejos de mensajería interna en tiempo real (chats estructurados), ni algoritmos avanzados de recomendación por Inteligencia Artificial en esta primera etapa.

**D. Hoja de ruta del Producto (Roadmap)**

Para mitigar riesgos y asegurar entregas incrementales, estructuramos el desarrollo del producto en las siguientes cuatro fases obligatorias:

1\. Prueba de Concepto (PoC): Validación técnica de la comunicación básica entre el backend (FastAPI) y la base de datos (PostgreSQL), simulando la persistencia de un perfil de usuario ficticio.

2\. Prototipo: Diseño e interacción de las pantallas principales del portal (Login, Dashboard del Alumno y Publicación de Ofertas) mediante flujos navegables sin lógica real de servidor.

3\. Producto Mínimo Viable (MVP): Versión funcional mínima que permite a un estudiante registrar su perfil, a una empresa publicar una oferta laboral y al estudiante postularse a ella con persistencia de datos reales.

4\. Versión Funcional Completa:Integración de notificaciones por correo, filtros avanzados de búsqueda de talento para empresas, comunidad inicial y el panel de administración general del portal.

**2\. Herramientas del Flujo de Trabajo**

Insumo oficial para la selección y justificación de herramientas de gestión de producto\*.

Herramienta: GitHub Projects.

Para qué sirve: Centralizar el backlog de requerimientos, historias de usuario y tareas de preparación del proyecto en un tablero visual.

En qué etapa se usaría: Desde el Sprint 0 (planificación) hasta el cierre del despliegue final.

Qué riesgo tiene: Desactualización del tablero si los miembros del equipo no mueven sus tareas a tiempo, generando falsos cuellos de botella.

Qué evidencia puede dejar: Historial de movimientos de issues, gráficos de avance (burn down charts) y asignación clara de responsables por tarjeta.

Herramienta: Markdown (\`.md\`).

Para qué sirve: Redactar de forma clara, jerárquica y estandarizada las especificaciones del producto, historias de usuario y alcances.

En qué etapa se usaría: Permanentemente durante todo el ciclo de vida del proyecto (documentación continua).

Qué riesgo tiene: Inconsistencias de formato entre integrantes si no se sigue estrictamente la Guía Operativa grupal.

Qué evidencia puede dejar: Archivos de especificación técnica subidos de forma transparente al repositorio del grupo.

**3\. Issues de Ejemplo para el Sprint 0**

Tareas de preparación obligatorias en formato GitHub Issue (sin código de programación).

**Issue \#1**

Título: Definir la Línea Base de Arranque del Producto para el Sprint 0\.

Célula responsable: Producto, Alcance y Requerimientos.

Descripción: Investigar, debatir y redactar el documento fundacional que delimite formalmente las necesidades de negocio del portal y los requerimientos funcionales prioritarios para el MVP.

Resultado esperado: Un documento de especificación aprobado por consenso del grupo.

Criterio de aceptación: El documento debe contemplar las necesidades de los tres tipos de usuarios identificados y contar con el visto bueno de las células de Desarrollo y UX.

Evidencia esperada: Archivo Markdown subido al repositorio con la matriz de requerimientos iniciales.

Ambiente relacionado: Gestión / Documentación (\`env:dev\` para revisión interna en Markdown).

Dudas o bloqueos: Pendiente validar con el docente si el alcance propuesto para el MVP es viable para los tiempos del curso.

**Issue \#2**

Título: Confeccionar el Acta de Inicio del Proyecto.

Célula responsable: Producto, Alcance y Requerimientos.

Descripción: Elaborar la primera versión del Acta de Inicio del Proyecto, consolidando los objetivos estratégicos, la hoja de ruta del producto y los criterios de éxito acordados grupalmente.

Resultado esperado: Acta de Inicio redactada y lista para la firma/aprobación simbólica del grupo y el docente.

Criterio de aceptación: Debe incluir el nombre del grupo, listado de integrantes por célula, objetivos principales del negocio y los hitos del Gantt resumidos.

Ambiente relacionado: Planificación / Gestión.

Dudas o bloqueos: Ninguno identificado.

 **4\. Riesgos y Dudas**

Mapeo preventivo de situaciones que podrían afectar el alcance del producto antes del Sprint 0\.

Riesgo 1 (Riesgo de tiempo / Alcance: Que el alcance definido para el MVP resulte demasiado extenso para las semanas asignadas al desarrollo real, provocando retrasos en las entregas funcionales.

Posible consecuencia: No llegar a presentar la versión funcional completa al cierre del año académico o entregar código con fallas críticas de integración.

Forma de prevención: Aplicar una priorización estricta bajo metodología MoSCoW, asegurando que solo lo vital entre en el MVP y delegando lo secundario para fases posteriores.

Responsable de seguimiento:Líder / Integrantes de la célula de Producto y Requerimientos.

Riesgo 2 (Riesgo de uso de IA): Delegar cognitivamente en herramientas de IA la redacción y lógica de las historias de usuario, resultando en requerimientos genéricos que no se adapten a la realidad técnica de FastAPI o PostgreSQL.

Posible consecuencia: Que la célula de desarrollo intente programar requerimientos imposibles o sobrediseñados, rompiendo la planificación.

Forma de prevención: Utilizar la IA únicamente para refinar la estructura formal del texto, asegurando que cada requerimiento sea debatido, corregido y validado manualmente por el equipo.

Responsable de seguimiento: Todo el equipo de la célula junto al área de Calidad.

