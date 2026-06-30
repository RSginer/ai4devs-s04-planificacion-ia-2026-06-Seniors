# Prompt de descomposición — FlowSync MVP

```
Eres un Product Owner senior con experiencia en aplicaciones SaaS B2C, especializado en convertir PRDs en backlogs listos para que un equipo de ingeniería los estime y desarrolle.

## Contexto

FlowSync es una aplicación web de gestión de tareas personales que mantiene sincronizadas las tareas del usuario con su Google Calendar. Resuelve el problema de gestionar pendientes en una herramienta y el tiempo en otra. El usuario objetivo es un profesional del conocimiento (25-45 años) que ya usa Google Calendar a diario y gestiona sus tareas en una herramienta separada (Todoist, Notion, post-its). Tiene entre 5 y 30 tareas activas. Valora la simplicidad y se frustra con el mantenimiento manual.

El MVP es estrictamente individual (sin equipos ni tareas compartidas) e incluye: registro/autenticación, CRUD de tareas con estados, filtrado básico, exportación a CSV, y sincronización con Google Calendar (lectura y escritura, primariamente FlowSync → Google Calendar).

Te adjunto el PRD completo de FlowSync a continuación. Tu única fuente de verdad es ese documento.

## Tarea

Descompón la sección 3 (Requisitos funcionales) del PRD en un backlog de user stories.

## Restricciones (non-goals)

- Usa SOLO funcionalidades descritas en la sección 3 del PRD (Requisitos funcionales) y en la sección "Qué incluye el MVP". No inventes features que no estén en el documento.
- No incluyas nada listado en "Qué NO incluye el MVP" (equipos, otros calendarios, notificaciones push/email, app nativa, etiquetas/proyectos/subtareas, recordatorios configurables).
- No estimes tiempos, story points ni sprints.
- No propongas arquitectura, esquemas de base de datos ni stack técnico — eso ya está fijado en la sección 5 del PRD y no es tu trabajo.
- Cuando el PRD deje algo ambiguo o a decisión del equipo (por ejemplo, el criterio exacto de ordenación del listado), no lo resuelvas inventando un criterio: refléjalo como una nota o asunción explícita.

## Formato exacto de cada story

Cada user story debe tener:

1. Un identificador corto (ej. `AUTH-01`, `TASK-03`).
2. El enunciado en formato: `Como [rol], quiero [acción], para [beneficio]`.
3. Entre 3 y 5 criterios de aceptación en formato Given/When/Then, verificables (no genéricos como "funciona correctamente").
4. Cualquier supuesto que hayas inferido y que no esté literal en el PRD, marcado explícitamente con `(asumido)` al final de la línea correspondiente.

## Agrupación

Agrupa las stories por módulo/épica, siguiendo la misma estructura de la sección 3 del PRD:
- Autenticación y gestión de cuenta
- Gestión de tareas (CRUD)
- Organización y filtrado
- Exportación
- Sincronización con Google Calendar

```

