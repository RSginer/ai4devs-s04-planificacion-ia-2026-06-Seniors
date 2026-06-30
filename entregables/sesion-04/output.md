### Épica: Autenticación y gestión de cuenta

**AUTH-01**
Como visitante, quiero crear una cuenta con email y contraseña, para empezar a usar FlowSync con mis propios datos.

Criterios de aceptación:
- Given que no tengo cuenta, When introduzco un email no registrado y una contraseña de al menos 8 caracteres, Then se crea mi cuenta y quedo autenticado.
- Given que introduzco una contraseña de menos de 8 caracteres, When intento registrarme, Then el sistema muestra un error claro indicando el requisito mínimo.
- Given que el email ya está registrado, When intento registrarme con ese email, Then el sistema lo indica y me ofrece ir a iniciar sesión.
- Given que me registro con éxito, When llego a la app por primera vez, Then veo una pantalla de bienvenida que explica FlowSync en una frase y me invita a crear mi primera tarea.

**AUTH-02**
Como usuario registrado, quiero iniciar sesión con mi email y contraseña, para acceder a mis tareas.

Criterios de aceptación:
- Given que tengo una cuenta, When introduzco mi email y contraseña correctos, Then accedo a mi listado de tareas.
- Given que introduzco una contraseña incorrecta, When intento iniciar sesión, Then el sistema muestra un error claro sin indicar si el email existe o no (asumido).
- Given que introduzco un email no registrado, When intento iniciar sesión, Then el sistema muestra un error claro de credenciales inválidas.
- Given que inicio sesión correctamente, When la operación se completa, Then recibo un token de acceso que mantiene mi sesión iniciada.

**AUTH-03**
Como usuario autenticado, quiero cerrar sesión, para proteger mi cuenta cuando uso un dispositivo compartido (asumido).

Criterios de aceptación:
- Given que tengo una sesión activa, When pulso "cerrar sesión", Then mi token de acceso deja de ser válido.
- Given que cierro sesión, When intento acceder de nuevo a mis tareas, Then se me redirige a la pantalla de inicio de sesión.
- Given que cierro sesión, When inspecciono el almacenamiento local del navegador, Then no quedan credenciales ni tokens utilizables (asumido).

---

### Épica: Gestión de tareas (CRUD)

**TASK-01**
Como usuario autenticado, quiero crear una tarea indicando al menos un título, para registrar un pendiente.

Criterios de aceptación:
- Given que estoy autenticado, When creo una tarea con solo un título, Then la tarea se guarda con estado `pending` y sin descripción ni fecha límite.
- Given que estoy creando una tarea, When añado descripción y/o fecha límite, Then ambos campos se guardan junto con el título.
- Given que intento crear una tarea sin título, When confirmo la creación, Then el sistema muestra un error claro indicando que el título es obligatorio.
- Given que creo una tarea con éxito, When la operación se completa, Then la tarea aparece inmediatamente en mi listado.

**TASK-02**
Como usuario autenticado, quiero ver el listado de mis tareas, para saber qué pendientes tengo.

Criterios de aceptación:
- Given que tengo tareas creadas, When accedo al listado, Then veo título, estado y fecha límite (si existe) de cada una.
- Given que solo veo mis propias tareas, When otro usuario tiene tareas en el sistema, Then esas tareas nunca aparecen en mi listado.
- Given que tengo hasta 200 tareas, When cargo el listado, Then la carga tarda menos de 1 segundo (NFR de rendimiento del PRD).

**TASK-03**
Como usuario autenticado, quiero editar cualquier campo de una tarea existente, para corregir o actualizar su información.

Criterios de aceptación:
- Given que tengo una tarea creada, When edito su título, descripción o fecha límite, Then los cambios se guardan y se reflejan en el listado.
- Given que edito una tarea, When elimino el título dejándolo vacío, Then el sistema muestra un error claro porque el título sigue siendo obligatorio (asumido).
- Given que edito la fecha límite de una tarea ya sincronizada con Google Calendar, When guardo el cambio, Then el evento correspondiente se actualiza (dependencia con SYNC-02).

**TASK-04**
Como usuario autenticado, quiero borrar una tarea, para eliminar pendientes que ya no necesito.

Criterios de aceptación:
- Given que tengo una tarea creada, When la borro, Then desaparece de mi listado de forma permanente.
- Given que la tarea borrada estaba sincronizada con Google Calendar, When la borro, Then el evento correspondiente se elimina o marca según corresponda (dependencia con SYNC-02).
- Given que intento borrar una tarea, When el sistema me pide confirmación, Then no se borra hasta que confirmo la acción (asumido).

**TASK-05**
Como usuario autenticado, quiero cambiar el estado de una tarea, para reflejar su progreso (pendiente, completada o archivada).

Criterios de aceptación:
- Given que tengo una tarea en `pending`, When la marco como completada, Then su estado cambia a `completed`.
- Given que tengo una tarea, When la archivo, Then su estado cambia a `archived` y deja de aparecer en los listados por defecto (asumido).
- Given que cambio el estado de una tarea, When la transición es válida, Then puedo moverla entre cualquiera de los tres estados sin restricciones de orden (asumido, el PRD no especifica una máquina de estados).

---

### Épica: Organización y filtrado

**FILTER-01**
Como usuario autenticado, quiero filtrar mis tareas por estado, para ver solo las que me interesan en cada momento.

Criterios de aceptación:
- Given que tengo tareas en distintos estados, When filtro por "pendientes", Then solo veo tareas con estado `pending`.
- Given que filtro por "completadas", When aplico el filtro, Then solo veo tareas con estado `completed`.
- Given que no aplico ningún filtro, When accedo al listado, Then veo todas mis tareas según el orden por defecto.

**FILTER-02**
Como usuario autenticado, quiero que mis tareas más relevantes para hoy aparezcan primero en el listado por defecto, para priorizar mi día sin esfuerzo adicional.

Criterios de aceptación:
- Given que tengo tareas con distintas fechas límite, When accedo al listado sin filtros, Then las tareas se muestran ordenadas según un criterio de relevancia para "hoy" (el PRD deja el criterio exacto a decisión del equipo en refinamiento — no asumido aquí, marcado explícitamente como abierto).
- Given que tengo tareas sin fecha límite, When se aplica el ordenamiento por defecto, Then el sistema decide su posición de forma consistente (asumido, pendiente de definir junto con el criterio de ordenación).

**FILTER-03**
Como usuario autenticado con cero tareas, quiero ver un estado vacío con invitación a crear mi primera tarea, para entender qué hacer a continuación.

Criterios de aceptación:
- Given que soy un usuario recién registrado sin tareas, When accedo al listado, Then veo un mensaje de estado vacío con una llamada a la acción para crear mi primera tarea.
- Given que tengo todas mis tareas archivadas, When accedo al listado por defecto, Then también veo el estado vacío (asumido, ya que no quedan tareas visibles).

---

### Épica: Exportación

**EXPORT-01**
Como usuario autenticado, quiero exportar mis tareas a un archivo CSV, para conservar o llevarme mis datos fuera de FlowSync.

Criterios de aceptación:
- Given que tengo tareas creadas, When exporto, Then se descarga un archivo CSV con título, descripción, estado y fecha límite de cada tarea.
- Given que no tengo tareas, When intento exportar, Then el sistema genera un CSV solo con cabeceras o indica que no hay datos para exportar (asumido).
- Given que exporto mis tareas, When el archivo se genera, Then solo incluye tareas de mi propia cuenta, nunca de otros usuarios.

---

### Épica: Sincronización con Google Calendar

**SYNC-01**
Como usuario autenticado, quiero conectar mi cuenta de Google a FlowSync mediante OAuth, para habilitar la sincronización con mi calendario.

Criterios de aceptación:
- Given que no tengo Google conectado, When inicio el flujo de autorización OAuth y concedo permisos, Then mi cuenta de Google queda conectada a FlowSync.
- Given que cancelo o deniego el permiso durante el flujo OAuth, When vuelvo a FlowSync, Then mi cuenta permanece sin conectar y se muestra un mensaje claro al respecto (asumido).
- Given que conecto mi cuenta de Google, When la conexión se completa, Then mis tokens de Google se almacenan de forma segura (NFR de privacidad del PRD).

**SYNC-02**
Como usuario con Google Calendar conectado, quiero que mis tareas con fecha límite aparezcan como eventos en mi calendario, para ver mis pendientes y mi tiempo en un solo lugar.

Criterios de aceptación:
- Given que tengo Google conectado, When creo una tarea con fecha límite, Then aparece un evento correspondiente en mi Google Calendar.
- Given que cambio la fecha de una tarea ya sincronizada, When guardo el cambio, Then el evento en Google Calendar se actualiza a la nueva fecha.
- Given que completo o borro una tarea sincronizada, When la operación se confirma, Then el evento correspondiente se elimina o marca según corresponda en Google Calendar.
- Given que la API de Google no está disponible o devuelve error durante una sincronización, When esto ocurre, Then la tarea se guarda igualmente en FlowSync y la sincronización se reintenta más tarde.

**SYNC-03**
Como usuario con Google Calendar conectado, quiero poder desconectar mi cuenta de Google en cualquier momento, para dejar de sincronizar sin perder mis tareas.

Criterios de aceptación:
- Given que tengo Google conectado, When desconecto la cuenta, Then FlowSync deja de sincronizar nuevas tareas con Google Calendar.
- Given que desconecto mi cuenta de Google, When reviso mis tareas en FlowSync, Then ninguna tarea ya creada se borra o modifica.
- Given que desconecto mi cuenta, When reviso mi Google Calendar, Then los eventos ya creados permanecen tal cual quedaron (el PRD no especifica si se limpian al desconectar — asumido que no se tocan).
