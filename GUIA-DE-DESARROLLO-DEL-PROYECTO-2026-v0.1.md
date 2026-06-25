#  Guía Operativa de Desarrollo del Proyecto 2026 — v0.1

Este documento establece la normativa inicial de convivencia, estándares técnicos y metodologías de gestión que regirán el comportamiento del grupo durante el ciclo de vida del proyecto del portal laboral.

---

##  1. Propósito y Alcance

* **Objetivo:** Unificar los criterios de trabajo, definir las herramientas y estandarizar la documentación del equipo para maximizar la eficiencia y mitigar los riesgos de coordinación.
* **Alcance:** Aplica de forma obligatoria a todos los integrantes del grupo, regulando tanto las fases documentales preliminares como los ciclos de desarrollo técnico futuros.

---

##  2. Estructura Humana: Integrantes y Células

Para optimizar las tareas en paralelo, el grupo adopta una división por células de trabajo especializadas:
1. **Célula de Gestión y Producto:** Encargada del backlog, validación de historias de usuario, coordinación de ceremonias y control normativo.
2. **Célula de UX/UI y Diseño:** Responsable de la investigación de usuarios, flujos de navegación e interfaces en Figma.
3. **Célula de Desarrollo y Datos:** Encargada de la arquitectura del código fuente (Frontend/Backend) y la persistencia de datos.

* **Listado inicial de miembros:**
  * Alumno 1: [Nombre Apellido] — Célula [X]
  * Alumno 2: [Nombre Apellido] — Célula [X]
  * Alumno 3: [Nombre Apellido] — Célula [X]
  * Alumno 4: [Nombre Apellido] — Célula [X]

---

##  3. Ecosistema de Herramientas Oficiales

| Herramienta / Entorno | Propósito y Aplicación en el Grupo |
| :--- | :--- |
| **GitHub Classroom** | Repositorio remoto centralizado. Fuente oficial única de verdad para las evaluaciones. |
| **GitHub Projects** | Espacio para el alojamiento del tablero Kanban real del equipo. |
| **GitHub Issues** | Herramienta obligatoria para registrar, detallar y asignar las tareas del Sprint. |
| **Markdown (.md)** | Lenguaje mandatorio para todos los archivos de documentación y portadas de carpetas. |

---

##  4. Flujo de Trabajo (Kanban y Gestión de Tareas)

* **Tablero Kanban:** Se estructurará en base a 6 columnas fundamentales: *Backlog*, *Por hacer*, *En proceso*, *Bloqueado*, *En revisión* y *Hecho*.
* **Gestión de Issues:** No se avanzará ninguna tarea en el tablero que no posea un responsable único asignado, etiquetas correspondientes y que no use la estructura unificada de la plantilla de issues del grupo.

---

##  5. Inteligencia Artificial, Agentes y Delegación Cognitiva

### Normas de Uso de IA y Agentes
* Se permite el uso de IA como herramienta de asistencia técnica, generación de pruebas automatizadas y depuración de errores de código.
* Toda pieza de código generada de manera sintética por una IA debe ser auditada, comentada y totalmente comprendida por el integrante a cargo de la tarea antes de abrir un Pull Request.

### Política contra la Delegación Cognitiva
El equipo prohíbe de forma absoluta delegar el pensamiento crítico o la toma de decisiones arquitectónicas en modelos de lenguaje. La IA es un copiloto técnico; la lógica de negocio, las estrategias de diseño y la validación de éxito del portal laboral son propiedad cognitiva exclusiva del grupo humano.

### Experiencia con Manus.im
Durante el diseño estratégico de este módulo, el equipo integra y evalúa la plataforma de agentes autónomos **Manus.im** con la finalidad de simular flujos complejos de automatización operativa e investigar arquitecturas basadas en agentes para futuras fases del producto.

---

##  6. Seguridad Mínima, Ambientes y Respaldo

* **Estructura de Ambientes:** El software pasará controladamente por tres fases: desarrollo local (`env:dev`), pruebas del grupo (`env:test`) y la versión productiva final (`env:prod`).
* **Seguridad:** Queda terminantemente prohibido pushear contraseñas, claves privadas de bases de datos o tokens de APIs al repositorio público. Se utilizarán archivos de configuración locales (`.env`).
* **Política de Backup:** La fuente oficial inalterable será GitHub Classroom. Como contingencia secundaria, se realizarán respaldos semanales fechados organizados en una Unidad Compartida de Google Drive institucional.

---

##  7. Planificación Inicial del Sprint 0

El Sprint 0 se establece como una etapa de preparación de infraestructura documental y técnica de dos semanas de duración.

### Evidencias y Entregables Esperados del Sprint 0:
- [ ] Acta de Inicio del Proyecto y Línea Base firmada por el grupo.
- [ ] Repositorio de GitHub Classroom activo con la rama principal protegida.
- [ ] Tablero Kanban real configurado con sus primeras tareas y labels inyectadas.
- [ ] Estructura de carpetas base del repositorio creada.
- [ ] Primera copia de respaldo semanal cargada con éxito en Google Drive.

###  Qué se debe actualizar en la versión v0.2:
Durante el transcurso del Sprint 0, esta guía mutará a su versión v0.2 incorporando:
* Los nombres de usuario de GitHub definitivos asignados por Classroom.
* Los links oficiales directos al tablero de proyectos y a la carpeta de backup.
* Ajustes menores en las políticas de aprobación de Pull Requests tras las primeras pruebas del equipo.