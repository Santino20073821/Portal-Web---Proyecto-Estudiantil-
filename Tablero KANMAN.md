##  Diseño del Tablero Kanban (GitHub Projects)

Para la gestión visual del proyecto, adoptamos una metodología Kanban. A continuación, se definen las reglas operativas, el flujo de trabajo y las políticas de movimiento de tarjetas.

---

### 1. Definición de Columnas y Criterios de Entrada

*   ** Backlog**
    *   *Significado:* Banco de ideas, historias de usuario o requisitos a futuro que aún no se han planificado para el ciclo actual.
    *   *Criterio de entrada:* Cualquier integrante puede crear un issue aquí cuando surja una nueva necesidad.
*   ** Por hacer (To Do)**
    *   *Significado:* Tareas priorizadas y aprobadas por el equipo para ser ejecutadas de forma prioritaria durante el Sprint vigente.
    *   *Criterio de entrada:* La tarea debe estar completamente definida, tener un responsable asignado (o estar disponible) y contar con sus respectivos criterios de aceptación.
*   ** En proceso (In Progress)**
    *   *Significado:* Tareas que están siendo desarrolladas activamente en este preciso momento.
    *   *Criterio de entrada:* Cuando el responsable asignado comienza a trabajar en ella. No se permite tener más de 2 tareas en simultáneo por persona para evitar la sobrecarga.
*   ** Bloqueado (Blocked)**
    *   *Significado:* Tareas pausadas debido a un impedimento externo o dependencia técnica que impide su avance.
    *   *Criterio de entrada:* Cuando el desarrollador no puede continuar por falta de definiciones, fallos del entorno o dependencia de otra tarea no finalizada.
*   ** En revisión (In Review)**
    *   *Significado:* El trabajo de desarrollo técnico o documental está finalizado, pero requiere validación de pares antes de unirse al proyecto principal.
    *   *Criterio de entrada:* Cuando se abre un *Pull Request* (PR) en GitHub apuntando a la rama de desarrollo.
*   ** Hecho (Done)**
    *   *Significado:* Tareas completamente terminadas, integradas y funcionales.
    *   *Criterio de entrada:* Cumple estrictamente con la evidencia requerida (detallada más abajo).

---

### 2. Políticas de Movimiento y Responsabilidades

*   **¿Quién puede mover una tarea?**
    *   Cada integrante es dueño y responsable de mover sus propios issues entre las columnas *Por hacer*, *En proceso* y *Bloqueado*.
    *   El paso a *En revisión* ocurre idealmente de forma automática al vincular el Issue con un Pull Request.
    *   El paso definitivo a *Hecho* **solo** lo puede realizar el integrante que hace la revisión del código/documento (Reviewer), nunca el propio autor de la tarea.

---

### 3. Protocolo de Gestión de Bloqueos y Revisiones

####  Cómo se registran los bloqueos
Cuando una tarea entra en la columna **Bloqueado**, el responsable debe:
1. Dejar un comentario en el Issue de GitHub detallando exactamente *cuál* es el impedimento.
2. Arrobar (`@usuario`) al compañero o célula que puede ayudar a destrabarlo.
3. Añadir la etiqueta (label) de color rojo que indique urgencia (ej: `bug` o `impedimento`).

#### 🔍 Cómo se revisan las tareas
*   Ningún cambio se sube directo a la rama principal. Se debe crear una rama secundaria y abrir un Pull Request (PR).
*   Se requiere que al menos **un integrante de la célula correspondiente** (o el Git Master del grupo) revise el PR, verifique los criterios de aceptación y deje comentarios de aprobación o corrección.

---

### 4. Evidencia Requerida para pasar a "Hecho"

Para arrastrar una tarjeta a la columna final de **Hecho**, se debe contar con las siguientes comprobaciones obligatorias:

- [ ] El Pull Request asociado fue aprobado por un revisor y mergeado sin conflictos.
- [ ] La funcionalidad o documento cumple con el 100% de los criterios de aceptación del Issue.
- [ ] En caso de desarrollo de software, el código no rompe funcionalidades existentes y pasa las pruebas locales.
- [ ] En caso de documentación, el archivo `.md` no posee errores de formato y se visualiza correctamente en la interfaz de GitHub.