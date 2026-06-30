# AI as poke-holes — crítica de SYNC-02

## Story sometida a crítica

**SYNC-02**
Como usuario con Google Calendar conectado, quiero que mis tareas con fecha límite aparezcan como eventos en mi calendario, para ver mis pendientes y mi tiempo en un solo lugar.

Criterios de aceptación:
- Given que tengo Google conectado, When creo una tarea con fecha límite, Then aparece un evento correspondiente en mi Google Calendar.
- Given que cambio la fecha de una tarea ya sincronizada, When guardo el cambio, Then el evento en Google Calendar se actualiza a la nueva fecha.
- Given que completo o borro una tarea sincronizada, When la operación se confirma, Then el evento correspondiente se elimina o marca según corresponda en Google Calendar.
- Given que la API de Google no está disponible o devuelve error durante una sincronización, When esto ocurre, Then la tarea se guarda igualmente en FlowSync y la sincronización se reintenta más tarde.

## Prompt usado

```
Aquí tienes esta user story con sus criterios de aceptación:
[SYNC-02, pegada arriba]

Tu tarea: identifica edge cases, supuestos implícitos,
escenarios faltantes, y dependencias o riesgos no
mencionados. No reescribas la story, solo lista lo
que falta o lo que asumiste.
```

## Hallazgos

1. **Zona horaria sin definir.** Los AC dicen "aparece un evento" pero no especifican a qué hora del día se crea el evento ni en qué zona horaria. El PRD (sección 7) marca esto explícitamente como riesgo, pero la story no lo recoge como criterio ni como nota abierta. ¿Es un evento de todo el día? ¿Tiene una hora concreta? No hay respuesta en la tarea de FlowSync (solo "fecha límite", no hora).

2. **"Se marca según corresponda" es ambiguo y no verificable.** El tercer AC dice que al completar una tarea el evento "se elimina o se marca según corresponda" — eso es exactamente el tipo de criterio genérico que el prompt pedía evitar. No queda claro si completar una tarea borra el evento, lo marca como hecho (¿existe ese concepto en Google Calendar?), o lo deja intacto. Son tres comportamientos distintos con distinto coste de implementación.

3. **No hay AC para el caso de fallo de sincronización al crear (solo al "sincronizar" genérico).** El cuarto AC habla de que la API de Google falla "durante una sincronización", pero no distingue si esto ocurre en la creación inicial, en una actualización o en un borrado — cada uno tiene una semántica de reintento distinta (por ejemplo, reintentar una creación es más seguro que reintentar un borrado si el estado pudo cambiar entretante).

4. **No se contempla qué pasa si la tarea pierde su fecha límite.** Si una tarea sincronizada (con evento creado) se edita y se le quita la fecha límite, ¿qué pasa con el evento ya existente en Google Calendar? La story no lo cubre, y es una transición de estado real permitida por TASK-03.

5. **Conflicto entre reintentos y ediciones concurrentes.** Si la sincronización de una tarea falla y queda pendiente de reintento, y mientras tanto el usuario vuelve a editar la misma tarea, ¿qué versión se sincroniza cuando el reintento finalmente se ejecuta? El AC de reintento no menciona idempotencia ni orden de operaciones, lo cual es justo el tipo de riesgo de conflicto que el propio PRD señala como motivo para no comprometer la sincronización inversa sin un spike.

## Nota

El propio PRD ya anticipaba el riesgo de zonas horarias y de la complejidad de Google Calendar (sección 7), pero la story generada por la IA no heredó esas advertencias como criterios o notas — las "perdió" al descomponer el documento en formato Given/When/Then.
