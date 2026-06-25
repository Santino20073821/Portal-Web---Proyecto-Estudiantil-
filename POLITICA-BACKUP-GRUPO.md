#  Política Mínima de Backup - Proyecto Estudiantil 

Este documento establece el marco normativo y operativo para la preservación, respaldo y recuperación de todos los activos digitales y de información generados durante el desarrollo del proyecto anual.

---

##  1. Fuente Oficial del Proyecto

De acuerdo con las reglas de la cátedra, se definen los siguientes niveles de entornos de información:

* **Fuente Única Oficial:** El repositorio asignado en **GitHub Classroom** es la única fuente oficial y de verdad del proyecto. Todo entregable debe estar registrado en este entorno para ser evaluado.
* **Entornos de Respaldo:** Las copias locales en los equipos de los alumnos y el espacio de **Google Drive compartido** actúan exclusivamente como respaldo de contingencia.
* **Entornos de Práctica:** Las cuentas de GitHub personales de los estudiantes se consideran entornos de experimentación y aprendizaje individual, por lo que **no se consideran respaldo oficial** bajo ninguna circunstancia.

---

##  2. Activos Objetos de Respaldo

Los elementos críticos que deben protegerse mediante copias de seguridad son:
1.  **Documentación del Repositorio:** Todos los archivos Markdown (`.md`), incluyendo guías operativas, especificaciones y minutas.
2.  **Código Fuente:** Todo el desarrollo del Frontend, Backend y scripts de inicialización de Base de Datos.
3.  **Artefactos de Diseño:** Diagramas de arquitectura, modelos entidad-relación (DER) y exportaciones de wireframes de Figma.

---

##  3. Matriz de Responsabilidad y Frecuencia

Para garantizar la ejecución de los respaldos, se establece el siguiente esquema de trabajo:

| Elemento | Responsable Inicial | Frecuencia | Destino del Respaldo |
| :--- | :--- | :--- | :--- |
| **Código y Documentación .md** | @[Usuario Git Master] | Semanal (Cierre de Sprint interno) | Google Drive del grupo / Disco Local |
| **Diseños y Prototipos UI** | Célula de UX/UI | Quincenal (Al modificar Figma) | Archivo comprimido en Google Drive |
| **Modelos de Datos / DER** | Célula de Datos | Cada vez que mute la estructura | Exportación SQL/PDF en Google Drive |

---

##  4. Nomenclatura y Versionado de las Copias

Toda copia de seguridad almacenada de forma externa al repositorio oficial deberá seguir estrictamente el siguiente formato de nombres para evitar colisiones de versiones:

```text
[FECHA_AAAAMMDD]-[NOMBRE-DEL-ENTREGABLE]-v[MAYOR].[MENOR].zip

Ejemplos:
- 20260625-POLITICA-BACKUP-GRUPO-v1.0.md
- 20260625-RESPALDO-CODIGO-FUENTE-v0.5.zip