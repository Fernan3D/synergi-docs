# Ayuda — Synergi

Synergi es un tablero de tareas para equipos pequeños (2–8 personas), pensado sobre todo para videojuegos y proyectos creativos. Funciona en escritorio (Windows), con datos **local-first** y sincronización opcional entre PCs.

[imagen]

---

## Inicio

Desde **Inicio** creas proyectos, abres los guardados o te unes a un proyecto compartido.

| Acción | Qué hace |
|--------|----------|
| **Nuevo proyecto** | Nombre + plantilla de flujo (Kanban, bugs, videojuegos, etc.) |
| **Proyectos guardados** | Tarjetas locales o compartidos en los que ya participas |
| **Archivados** | Proyectos archivados; puedes restaurarlos |
| **Unirme** | Abre el panel para unirte con carpeta o invitación del administrador |

[imagen]

En la barra lateral: **Novedades**, **Ayuda**, **Tutoriales** y **Opciones** (perfil, tema, idioma, densidad del tablero).

---

## Vistas del proyecto

Dentro de un proyecto cambias de vista con el menú superior o el teclado:

| Tecla | Vista |
|-------|--------|
| `1` | Tablero (Kanban) |
| `2` | Lista |
| `3` | Roadmap (hitos) |
| `4` | Calendario (vencimientos) |
| `5` | Documentación del proyecto |

[imagen]

**Tablero:** columnas según la plantilla del proyecto; arrastra tarjetas o usa **Mover a…**.

**Lista:** tabla con filtros; selección múltiple para mover etapa, asignar, prioridad o archivar en lote.

**Roadmap:** hitos en carriles; en cada hito se muestra el progreso de las tareas vinculadas.

**Calendario:** tareas con fecha de vencimiento según los filtros activos.

---

## Tareas

- **Clic** en una tarjeta: abre el detalle a la derecha.
- **Doble clic** o segundo clic con la ficha abierta: maximiza / abre según contexto.
- **`C`**: nueva tarea en Backlog (en tablero).
- **`Esc`**: cierra selección o detalle.

En el detalle puedes editar título, descripción, etapa, asignación, prioridad, checklist, imágenes, documentación adjunta, herramienta/software, subtareas, dependencias y comentarios.

[imagen]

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

- Barra lateral de filtros guardados y vista **Triage** (criterios de bandeja de entrada).
- Opción para **incluir subtareas** en los resultados.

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

En **Opciones del proyecto** (engranaje dentro del tablero): compartir, exportar/importar, archivar proyecto.

Estado en la tarjeta de Inicio: sincronizado, pendiente, sin conexión con el central, progreso de archivos.

---

## Avisos

La campana muestra asignaciones nuevas y avisos por vencimiento próximo o vencido.

[imagen]

---

## Atajos de teclado (resumen)

| Tecla | Acción |
|-------|--------|
| `C` | Nueva tarea (Backlog) |
| `Esc` | Deseleccionar / cerrar |
| `1`–`5` | Cambiar vista |

---

## Tutoriales paso a paso

Guías con capturas en el repositorio:

- [Índice de tutoriales](../tutorials/README.md)
- [Crear tu primer proyecto](../tutorials/01-crear-proyecto.md)
- [Tablero y vistas](../tutorials/02-tablero-y-vistas.md)
- [Detalle de tarea](../tutorials/03-detalle-de-tarea.md)
- [Equipo y sincronización](../tutorials/04-equipo-y-sincronizacion.md)
- [Subtareas y dependencias](../tutorials/05-subtareas-y-dependencias.md)

---

## Sugerencias y soporte

Desde la app: **Ayuda → Enviar sugerencia** (abre tu cliente de correo).

Versión instalada: en Inicio, al pie del menú lateral (`Synergi x.x.x`).

---

*Documentación de usuario de Synergi. Se actualiza con cada versión mayor.*