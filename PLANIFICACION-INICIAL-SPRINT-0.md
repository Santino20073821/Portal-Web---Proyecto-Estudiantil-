#  Planificación Inicial del Sprint 0 - Proyecto Estudiantil

Este documento establece los objetivos, tareas, entregables y criterios de éxito para el Sprint 0, funcionando como el plano de arranque antes del desarrollo formal del proyecto en el Módulo 4.

---

## 1. Objetivos y Parámetros del Sprint 0

* **Objetivo Principal:** Configurar el entorno técnico, organizativo y documental del equipo en GitHub y los ambientes de despliegue, asegurando que todos los miembros estén alineados con las reglas operativas y los sistemas de respaldo.
* **Duración Estimada:** [Ejemplo: 2 semanas / Especificar fechas, ej: del 25/06 al 09/07].

---

##  2. Relaciones Estratégicas del Entorno

Para que este Sprint sea exitoso, interactúa directamente con los siguientes pilares ya definidos:
* **Con la Guía Operativa v0.1:** Se tomarán las reglas de convivencia y Gitflow iniciales para testearlas y evolucionarlas hacia la versión **Guía Operativa v0.2**.
* **Con GitHub Classroom:** Será el entorno donde se aceptará la asignación de la cátedra para crear el **repositorio oficial** definitivo.
* **Con GitHub Projects:** Se implementará el **tablero Kanban real** con las columnas mínimas obligatorias para la gestión visual.
* **Con Ambientes:** Se dejarán listos los accesos a los entornos locales (`env:dev`) y se definirán las plataformas para pruebas (`env:test`).
* **Con la Política de Backup:** Se creará la Unidad Compartida en Google Drive para alojar los respaldos semanales obligatorios del código y documentos.

---

##  3. Entregables Comprometidos para el Sprint 0

Al finalizar este Sprint, el grupo deberá haber disponibilizado:
* [ ] Acta de Inicio del Proyecto y Línea Base de Arranque.
* [ ] Guía Operativa v0.2 (actualizada con los aprendizajes de la configuración).
* [ ] Repositorio oficial en GitHub Classroom con la rama principal protegida.
* [ ] GitHub Project (Tablero Kanban real) con las columnas configuradas.
* [ ] Primeros Issues reales cargados usando la plantilla oficial.
* [ ] Sistema de Labels oficiales inyectado en el repositorio.
* [ ] Política de backup aplicada con la primera carpeta compartida en funcionamiento.
* [ ] Acuerdos iniciales de trabajo firmados por todos los miembros.

---

## 🛠️ 4. Distribución de Tareas por Célula

###  Célula de Producto y Gestión (Scrum Master / Coordinación)
1. Aceptar la asignación en GitHub Classroom y validar la creación correcta del repositorio del grupo.
2. Crear y configurar el GitHub Project con el flujo Kanban completo.
3. Redactar el Acta de Inicio y coordinar la firma de los acuerdos de trabajo.

###  Célula de UX/UI y Contenidos
1. Definir los primeros issues de diseño para el armado del prototipo en Figma.
2. Subir las primeras exportaciones de flujos de pantallas a la documentación del repositorio.
3. Validar que las plantillas de issues sean legibles y útiles para tareas visuales.

###  Célula de Desarrollo y Datos (Backend, Frontend y DevOps)
1. Configurar las etiquetas (`labels`) personalizadas en GitHub en base a la matriz del grupo.
2. Establecer la estructura de carpetas base en la rama principal (Frontend/Backend).
3. Realizar la primera prueba de empuje técnico de código para validar los permisos de todos los integrantes.
4. Crear el espacio de Google Drive y ejecutar el backup de seguridad de la primera semana de configuración.

---

##  5. Criterios de Aceptación y Evidencias

| Entregable | Criterio de Aceptación Mínimo | Evidencia Esperada |
| :--- | :--- | :--- |
| **Entorno GitHub** | Repositorio creado en Classroom con el tablero Kanban vinculado y operativo. | Link al repositorio y captura del tablero con las 6 columnas. |
| **Configuración** | Issues de prueba creados con etiquetas de célula, tipo y ambiente aplicadas. | Visualización de los primeros 5 issues etiquetados en el Kanban. |
| **Respaldos** | Carpeta de Drive compartida con todos los accesos y primer archivo `.zip` subido. | Captura de pantalla del Drive con la estructura de nomenclatura correcta. |

---

##  6. Riesgos o Dudas Detectadas

### Riesgos Iniciales
- [ ] **Demoras en la asignación de Classroom:** Que la cátedra demore en habilitar los repositorios oficiales, retrasando la carga de tareas.
- [ ] **Falta de familiaridad con Markdown:** Que algún miembro rompa accidentalmente la estética de los entregables iniciales al editar de forma síncrona.

### Dudas para el equipo docente
* ¿El Acta de Inicio del Proyecto requiere una firma digital formal o alcanza con listar los nombres y DNIs en un archivo Markdown?
* ¿Hay alguna restricción con los servicios de la nube que elijamos para el ambiente `env:test` (ej. Render, Vercel)?

---

##  7. Próximos Pasos: ¿Qué queda fuera para el Módulo 4?

Para mantener la **regla de simplicidad**, se deja explícitamente establecido que durante el Sprint 0 **NO** se realizará:
* Programación de lógica de negocio o interfaces funcionales del portal laboral.
* Conexiones definitivas a sistemas de bases de datos productivas.
* Pruebas de software automatizadas (QA).
* *Todo esto formará parte del inicio del Módulo 4 (Ejecución y Desarrollo).*