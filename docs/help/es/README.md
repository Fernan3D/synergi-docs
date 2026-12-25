# Ayuda — Synergi

**Idioma:** Español · [English](../en/README.md) · [Português](../pt/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Italiano](../it/README.md) · [日本語](../ja/README.md) · [中文](../zh/README.md)

Synergi es un tablero de tareas para equipos pequeños (2–8 personas). Sirve para videojuegos y para otros tipos de trabajo, según la plantilla y el enfoque del proyecto. Funciona en escritorio (Windows), con datos **local-first** y sincronización opcional entre PCs.

[imagen]

---

## Inicio

Desde **Inicio** creas proyectos, abres los guardados o te unes a un proyecto compartido.

La barra superior muestra el logo de Synergi (vuelve al Hub), avisos y los botones de ventana. Dentro de un proyecto también ves el icono y el nombre del proyecto, las vistas, el perfil, **Equipo** y **Compartir**.

| Acción | Qué hace |
|--------|----------|
| **Nuevo proyecto** | Nombre, rama o enfoque, carpeta de datos y plantilla de flujo |
| **Proyectos guardados** | Tarjetas locales o compartidos en los que ya participas |
| **Archivados** | Proyectos archivados; puedes restaurarlos |
| **Unirme** | Entras a un proyecto compartido; puedes elegir la carpeta de datos |

[imagen]

En la barra lateral: **Novedades**, **Ayuda**, **Tutoriales** y **Opciones** (perfil, tema, idioma, formato de fecha, inicio del día, avisos de escritorio y sonido).

### Rama o enfoque y carpeta de datos

Al crear un proyecto eliges la **rama o enfoque** (videojuegos, software, producto, marketing, diseño, audiovisual, arquitectura, investigación, eventos u operaciones). Eso orienta tipos de documento y el trabajo habitual.

También puedes elegir en qué carpeta se guardan adjuntos, documentos y copias. Si no eliges ninguna, se usa la carpeta por defecto de Synergi.

En un proyecto ya creado, el panel de Inicio permite **mover los datos a otra carpeta**. En **Opciones del proyecto** puedes cambiar el icono y la **densidad** de las tarjetas de ese proyecto.

---

## Vistas del proyecto

Dentro de un proyecto cambias de vista con el menú superior o el teclado:

| Tecla | Vista |
|-------|--------|
| `1` | Tablero (Kanban) |
| `2` | Lista |
| `3` | Roadmap (hitos) |
| `4` | Calendario |
| `5` | Documentación del proyecto |

`Ctrl+K` abre la paleta para buscar una tarea, cambiar de vista o lanzar una acción. `Ctrl+Z` deshace el último cambio de tareas en el tablero; `Ctrl+Shift+Z` o `Ctrl+Y` lo rehace.

[imagen]

**Tablero:** columnas según la plantilla del proyecto; arrastra tarjetas o usa **Mover a…**.

**Lista:** tabla con filtros. El botón **Columnas** muestra u oculta campos. Selección múltiple para mover etapa, asignar, prioridad o archivar en lote.

**Roadmap:** hitos en carriles. Las barras usan la **fecha de inicio** y la **fecha límite**. En cada hito se muestra el progreso de las tareas vinculadas.

**Calendario:** pinta cada tarea en su **fecha límite** (o en la de inicio si no hay límite). Hay vista **Mes** y **Semana**. **Ir a hoy** vuelve al mes o a la semana actual. **Agenda hoy** abre solo las tareas de hoy, sin mover el calendario.

---

## Calendario

- Clic en un día: agenda con las 24 horas en tramos de 2 horas. El día empieza a la hora configurada en Opciones (por defecto, 6:00).
- Clic en un tramo horario: crea una tarea a esa hora.
- Clic en una tarea de la agenda: abre el detalle maximizado. Clic fuera o `Esc` vuelve a la agenda; `Esc` otra vez cierra el día.
- Arrastra una tarea a otro día, a otra hora o a **Sin fecha**.
- Las tareas sin fecha aparecen bajo el mes o la semana, en lista.
- Una línea roja marca la hora actual en la vista semana y en la agenda del día.
- La **duración** pinta un bloque en la agenda.
- Las repeticiones (cada día, cada semana, cada mes, días o fechas concretas, o personalizada) se ven más tenues que las tareas reales.

La fecha límite no puede ser anterior a la de inicio.

---

## Tareas

- **Clic** en una tarjeta o fila: abre el detalle a la derecha.
- **Segundo clic** en la misma tarea: maximiza el detalle. En el tablero también vale el doble clic.
- Clic en el centro, donde no hay tarea: cierra el detalle lateral. Filtros y organización no lo cierran.
- En la vista maximizada, `←` `→` cambian de etapa y `↑` `↓` de tarea.
- **`C`**: nueva tarea en la primera etapa.
- **`Esc`**: cierra maximizada, detalle o agenda.

En el detalle puedes editar título, descripción, etapa, asignación, seguidores, prioridad, disciplina, fechas, duración, repetición, campos personalizados, checklist, imágenes, documentación adjunta, herramienta/software, subtareas, dependencias y comentarios.

La **disciplina** es una lista (diseño, arte, código…) y admite valores propios del proyecto. Los **hitos** funcionan igual.

[imagen]

### Seguidores, menciones y campos

- **Seguir** una tarea: recibes avisos de su actividad.
- En comentarios, `@nombre` menciona a alguien del equipo.
- El administrador puede definir y **editar campos personalizados** (texto o número). Sirven en la búsqueda, en filtros y en el orden.

### Subtareas y épicas

- Una tarea **épica** puede tener tareas hijas.
- Una tarea normal puede tener **subtareas** (`parentTaskId`).
- **×** en una subtarea la **desvincula** del padre; no borra la tarjeta del tablero.

### Dependencias

- **Depende de** lista predecesores que deben estar resueltos antes de trabajar la tarea.
- No se permiten ciclos. Si eliminas una tarea predecesora, la dependencia se limpia en las demás.

[imagen]

### Bloqueo y bugs

- Marca **bloqueada** con motivo; quítala cuando esté resuelto.
- Tipo **bug** con severidad para triage.

---

## Filtros y bandeja

- Barra lateral de filtros guardados y vista **Triage**.
- **+ Filtro** incluye fecha: caducadas, hoy, esta semana o sin fecha.
- En resumen del proyecto, **Caducadas** lista las tareas vencidas.
- Opción para **incluir subtareas** en los resultados.
- La búsqueda mira título y el resto de campos, incluidos los personalizados.

[imagen]

---

## Equipo y sincronización

### Proyecto local

Solo existe en tu PC hasta que lo compartes como **administrador central**.

### Proyecto compartido

1. El administrador central activa compartir y entrega ruta/código.
2. Otros miembros usan **Unirme** en Inicio.
3. La sincronización periódica mantiene tablero y metadatos alineados; los archivos adjuntos pueden descargarse en segundo plano.

[imagen]

| Rol | Resumen |
|-----|---------|
| **Administrador central** | Invita, aprueba solicitudes, permisos, opciones del proyecto |
| **Segundo al mando** | Puede asumir si falta el central |
| **Miembro** | Según permisos: crear/editar solo lo propio o asignado |

Las solicitudes de acceso se aceptan o rechazan en **Compartir**. **Salir del proyecto** está en las propiedades (panel de Inicio y engranaje).

En **Opciones del proyecto** (engranaje): compartir, campos personalizados, densidad, exportar/importar, archivar o salir del proyecto.

Estado en la tarjeta de Inicio: sincronizado, pendiente, sin conexión con el central, progreso de archivos.

---

## Avisos

La campana muestra asignaciones, menciones, actividad de tareas que sigues y vencimientos. El contador de no leídos es rojo. Cada aviso se puede borrar. El icono de bandeja muestra un punto rojo si hay avisos sin leer.

Si la ventana no tiene el foco, Windows puede mostrar un aviso de escritorio (icono de Synergi). Solo llega si la tarea está asignada a ti o la sigues. En **Opciones** puedes desactivar esos avisos, elegir los tipos o cambiar el sonido; al elegir un sonido, se reproduce una prueba.

Un clic en el aviso de escritorio abre el proyecto y el detalle de la tarea, también desde Inicio.

Si cambias la hora de una tarea ya avisada, el recordatorio puede volver a salir cuando corresponda.

[imagen]

---

## Atajos de teclado (resumen)

| Tecla | Acción |
|-------|--------|
| `C` | Nueva tarea (primera etapa) |
| `Esc` | Cerrar maximizada, detalle o agenda |
| `←` `→` | Vista maximizada: etapa anterior o siguiente |
| `↑` `↓` | Vista maximizada: tarea anterior o siguiente |
| `1`–`5` | Cambiar vista |
| `Ctrl+K` | Buscar tarea, vista o acción |
| `Ctrl+Z` | Deshacer cambio de tareas en el tablero |
| `Ctrl+Shift+Z` / `Ctrl+Y` | Rehacer |

---

## Tutoriales paso a paso

- [Índice de tutoriales](../../tutorials/es/README.md)
- [Crear tu primer proyecto](../../tutorials/es/01-crear-proyecto.md)
- [Tablero y vistas](../../tutorials/es/02-tablero-y-vistas.md)
- [Detalle de tarea](../../tutorials/es/03-detalle-de-tarea.md)
- [Equipo y sincronización](../../tutorials/es/04-equipo-y-sincronizacion.md)
- [Subtareas y dependencias](../../tutorials/es/05-subtareas-y-dependencias.md)

---

## Sugerencias y soporte

Desde la app: **Ayuda → Enviar sugerencia** (abre tu cliente de correo).

Versión instalada: en Inicio, al pie del menú lateral (`Synergi x.x.x`).

---

*Documentación de usuario de Synergi. Se actualiza con cada versión.*


## Plantillas de tarjetas e importación

En **Opciones del proyecto → Plantillas de tarjetas**, selecciona una tarjeta, nombra la plantilla y pulsa **Guardar**. Desde **Usar plantilla**, en una columna, crea una tarjeta con los mismos campos y la lista de verificación sin marcar. Las plantillas son locales al equipo y al proyecto.

En **Opciones del proyecto → Importar tarjetas**, el administrador central puede elegir un CSV con encabezados o un JSON de tablero de Trello. Asigna los campos del CSV y las etapas a columnas. Revisa la vista previa y pulsa **Agregar tarjetas**. El JSON admite etiquetas y listas de verificación. Quedan fuera los comentarios, los adjuntos y las tarjetas archivadas de Trello.
