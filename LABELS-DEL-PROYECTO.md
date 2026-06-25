#  Diseño de Labels del Proyecto - Proyecto Estudiantil 

Este documento detalla el sistema de etiquetas (labels) seleccionado por el equipo para categorizar, filtrar y priorizar los issues dentro de nuestro repositorio de GitHub.

---

##  Matriz de Etiquetas Seleccionadas

Decidimos adoptar una estructura estandarizada basada en prefijos (`cell:`, `env:`, `tipo:`) y estados especiales para mantener el orden visual del tablero.

### 1. Por Célula de Trabajo (Responsables)
| Etiqueta | Color Sugerido | Justificación Breve |
| :--- | :--- | :--- |
| `cell:producto` |  Amarillo claro | Define la visión global, alcance e historias de usuario de alto nivel. |
| `cell:ux` |  Violeta | Tareas de diseño de interfaz, flujos de pantallas en Figma y experiencia de usuario. |
| `cell:desarrollo` |  Azul | Issues de programación pura (tanto del Frontend como del Backend). |
| `cell:documentacion`|  Marrón | Redacción de minutas de reunión, guías y especificaciones técnicas. |
| `cell:calidad` |  Verde claro | Tareas de testing, armado de casos de prueba y reportes de errores. |

### 2. Por Ambiente de Despliegue
| Etiqueta | Color Sugerido | Justificación Breve |
| :--- | :--- | :--- |
| `env:dev` |  Gris oscuro | Tareas que impactan solo en el entorno local de desarrollo de los alumnos. |
| `env:test` |  Naranja | Código desplegado en el servidor de pruebas internas del grupo. |
| `env:prod` |  Rojo brillante | Cambios que van directos a la versión estable final expuesta para evaluación. |

### 3. Por Tipo de Tarea
| Etiqueta | Color Sugerido | Justificación Breve |
| :--- | :--- | :--- |
| `tipo:planificacion`|  Celeste | Gestión de tareas administrativas del equipo, minutas o estimaciones. |
| `tipo:investigacion`|  Turquesa | Análisis previo de tecnologías, librerías o viabilidad técnica. |
| `tipo:configuracion`|  Acero | Configuración de linters, entornos, repositorios y bases de datos. |
| `tipo:duda` |  Rosado | Consultas internas del equipo que necesitan debate antes de resolverse. |
| `tipo:ia` | Purpurina | Tareas destinadas a la experimentación, prompt engineering o uso de agentes. |

### 4. Por Estado Especial (Urgencias y Bloqueos)
| Etiqueta | Color Sugerido | Justificación Breve |
| :--- | :--- | :--- |
| `bloqueado` |  Rojo oscuro | La tarea está frenada por un impedimento externo y requiere atención inmediata. |
| `requiere-docente` |  Naranja oscuro | Se necesita el feedback de la cátedra para destrabar una decisión del issue. |
| `requiere-revision`|  Verde oliva | El desarrollo está listo y espera que un compañero valide el Pull Request. |
| `pendiente-sprint-0`|  Beige | Actividades obligatorias preparatorias previas al inicio del desarrollo formal. |

---

##  Criterios de Aplicación

Para asegurar el uso correcto de las etiquetas, el grupo se compromete a cumplir con la siguiente checklist:

- [ ] Todo issue creado debe contener, como mínimo, una etiqueta de **tipo** y una de **célula**.
- [ ] Las etiquetas de **estado especial** (`bloqueado`, `requiere-docente`) se colocan de forma dinámica en cuanto surge el problema y se quitan al solucionarlo.
- [ ] No se deben acumular más de 4 etiquetas en un mismo issue para no saturar visualmente el tablero Kanban.