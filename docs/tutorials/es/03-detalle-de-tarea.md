# Tutorial 3 — Detalle de tarea

**Idioma:** Español · [English](../en/03-detalle-de-tarea.md) · [Português](../pt/03-detalle-de-tarea.md) · [Français](../fr/03-detalle-de-tarea.md) · [Deutsch](../de/03-detalle-de-tarea.md) · [Italiano](../it/03-detalle-de-tarea.md) · [日本語](../ja/03-detalle-de-tarea.md) · [中文](../zh/03-detalle-de-tarea.md)

**Tiempo estimado:** 12 minutos  

---

## Abrir el detalle

- **Un clic** en una tarjeta: panel de detalle a la derecha.
- **Segundo clic** en la misma tarea: maximiza el detalle. En el tablero también vale el doble clic.
- Desde **Lista**: un clic abre el detalle; otro lo maximiza.
- En la **agenda del día**: un clic maximiza la tarea.
- Clic fuera o `Esc` cierra el maximizado. Clic en el centro, sin tarea, o `Esc` otra vez cierra el detalle lateral.
- En la vista maximizada, `←` `→` cambian de etapa y `↑` `↓` de tarea.
- Un aviso de la campana o de Windows abre el detalle ampliado.

[imagen]

---

## Contenido básico

| Campo | Uso |
|--------|-----|
| Título | Nombre visible en la tarjeta |
| Descripción | Texto libre; admite formato según editor |
| Etapa | Columna Kanban actual |
| Asignación | Persona responsable |
| Seguidores | Quienes reciben avisos de esta tarea |
| Prioridad | Ninguna / baja / media / alta / urgente |
| Disciplina | Lista del proyecto; puedes escribir una propia |
| Fecha de inicio | Comienzo; el roadmap la usa para la barra |
| Fecha límite | Vencimiento; el calendario pinta este día |
| Hora de entrega | Recordatorio a esa hora, no solo al día |
| Duración | Bloque de trabajo en la agenda del día |
| Repetir | Cada día, cada semana, cada mes, días o fechas concretas, o personalizada |
| Hito | Planificación en el roadmap |

La fecha límite no puede ser anterior a la de inicio.

[imagen]

---

## Checklist e imágenes

- Añade ítems de **checklist** y márcalos al completar.
- **Añadir imagen** en la descripción o adjuntos según la UI del detalle.

[imagen]

---

## Herramienta / software

Campo con buscador: elige herramientas del catálogo del proyecto o crea una nueva para ese proyecto (por ejemplo motor, DCC, gestor de assets).

[imagen]

---

## Campos personalizados

Si el proyecto tiene campos propios (texto o número), aparecen en el detalle. Esos valores entran en la búsqueda, en los filtros y en el orden de la lista.

[imagen]

---

## Comentarios y archivos

- Escribe **comentarios** en la actividad de la tarea.
- `@nombre` menciona a alguien del equipo.
- **Adjuntar archivo** copia el fichero al almacenamiento del proyecto (en proyectos compartidos puede sincronizarse después).

[imagen]

---

## Archivar, duplicar, eliminar

En el pie del detalle (según permisos):

- **Archivar** — oculta del tablero activo; restaurable.
- **Duplicar** — copia con historial limpio.
- **Eliminar** — borrado con confirmación.

Al completar una tarea que se repite, nace la siguiente con la fecha desplazada.

[imagen]

---

## Siguiente paso

→ [Tutorial 4 — Equipo y sincronización](./04-equipo-y-sincronizacion.md)


## Plantillas de tarjetas e importación

1. En **Opciones del proyecto → Plantillas de tarjetas**, selecciona una tarjeta, nombra la plantilla y pulsa **Guardar**. Desde **Usar plantilla**, en una columna, crea una tarjeta con los mismos campos y la lista de verificación sin marcar. Las plantillas son locales al equipo y al proyecto.
2. En **Opciones del proyecto → Importar tarjetas**, el administrador central puede elegir un CSV con encabezados o un JSON de tablero de Trello. Asigna los campos del CSV y las etapas a columnas. Revisa la vista previa y pulsa **Agregar tarjetas**. El JSON admite etiquetas y listas de verificación. Quedan fuera los comentarios, los adjuntos y las tarjetas archivadas de Trello.
