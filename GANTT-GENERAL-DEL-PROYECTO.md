#  Gantt General del Proyecto - [Nombre de tu Grupo]

Este documento detalla la planificación temporal cronológica del proyecto del portal laboral, vinculando los grandes hitos de la hoja de ruta con las semanas de ejecución real estimadas para el ciclo lectivo.

---

##  1. Cronograma General por Sprints (Tabla de Planificación)

Para garantizar la viabilidad del proyecto, dividimos el año en **Sprints de 2 semanas** cada uno, mapeando las actividades críticas solicitadas:

| Fase / Hito Técnico | Sprints Asociados | Duración Estm. | Descripción Operativa y Entregable |
| :--- | :--- | :--- | :--- |
| **Módulo 4 / Sprint 0** | Sprint 0 | 2 semanas | Configuración inicial del entorno, inyección de labels, plantillas y primer backup base. |
| **Prueba de Concepto (PoC)** | Sprint 1 - Sprint 2 | 4 semanas | Validación técnica de conexión de la base de datos con el Backend y renderizado básico. |
| **Prototipo Interactivo** | Sprint 2 - Sprint 3 | 4 semanas | Diseño de pantallas en Figma (Candidato y Empresa) y validación de flujos de navegación UX. |
| **Mínimo Viable (MVP)** | Sprint 4 - Sprint 6 | 6 semanas | Funcionalidades core: Registro, publicación de ofertas básicas y postulación funcional. |
| **Integración de Módulos** | Sprint 7 | 2 semanas | Unión del Frontend definitivo con el Backend; consolidación de la arquitectura del portal. |
| **Pruebas (QA / Testing)** | Sprint 8 | 2 semanas | Ejecución de pruebas unitarias, de caja negra y reporte de bugs por la célula de calidad. |
| **UAT / Validación** | Sprint 9 | 2 semanas | Pruebas de aceptación con usuarios reales (simulados) y validación de criterios de éxito. |
| **Despliegue Final** | Sprint 10 (Inicio) | 1 semana | Paso del código estable a producción (`env:prod`), configuración de hosting y dominio final. |
| **Presentación Final** | Sprint 10 (Cierre) | 1 semana | Defensa del proyecto completo ante el tribunal docente y cierre de la documentación. |

---

##  2. Gráfico de Gantt (Renderizado Automático en GitHub)

*Nota: GitHub transformará el siguiente bloque de código en un gráfico de barras visual de forma automática gracias al motor Mermaid incorporado.*

```mermaid
gantt
    title Planificación Temporal - Portal Laboral 2026
    dateFormat  X
    axisFormat Sprint %d

    section Preparación
    Módulo 4 / Sprint 0            :active, p0, 0, 2
    
    section Core del Proyecto
    Prueba de Concepto (PoC)        :p1, 2, 6
    Prototipo Figma (UX/UI)        :p2, 4, 8
    Desarrollo del MVP             :p3, 8, 14
    
    section Estabilización
    Integración de Módulos         :p4, 14, 16
    Pruebas Integrales (QA)        :p5, 16, 18
    UAT / Validación de Usuarios    :p6, 18, 20
    
    section Cierre
    Despliegue Final (env:prod)    :p7, 20, 21
    Presentación Final             :crit, p8, 21, 22