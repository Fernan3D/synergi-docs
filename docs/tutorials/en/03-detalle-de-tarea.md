# Tutorial 3 — Task detail

**Language:** [Español](../es/03-detalle-de-tarea.md) · English · [Português](../pt/03-detalle-de-tarea.md) · [Français](../fr/03-detalle-de-tarea.md) · [Deutsch](../de/03-detalle-de-tarea.md) · [Italiano](../it/03-detalle-de-tarea.md) · [日本語](../ja/03-detalle-de-tarea.md) · [中文](../zh/03-detalle-de-tarea.md)

**Estimated time:** 12 minutes  

---

## Open the detail

- **One click** on a card: detail panel on the right.
- **Second click** on the same task: maximizes the detail. On the board, double-click also works.
- From **List**: one click opens the detail; another maximizes it.
- In the **day agenda**: one click maximizes the task.
- Click outside or `Esc` closes the maximized view. Click the center, with no task, or `Esc` again closes the side detail.
- In the maximized view, `←` `→` change stage and `↑` `↓` change task.
- A bell or Windows notification opens the expanded detail.

[imagen]

---

## Basic fields

| Field | Use |
|-------|-----|
| Title | Name shown on the card |
| Description | Free text; formatting depends on the editor |
| Stage | Current Kanban column |
| Assignee | Person responsible |
| Watchers | People who get notifications for this task |
| Priority | None / low / medium / high / urgent |
| Discipline | Project list; you can type your own |
| Start date | Beginning; the roadmap uses it for the bar |
| Due date | Deadline; the calendar paints this day |
| Due time | Reminder at that hour, not only on the day |
| Duration | Work block on the day agenda |
| Repeat | Daily, weekly, monthly, specific weekdays or dates, or custom |
| Milestone | Planning on the roadmap |

The due date cannot be earlier than the start date.

[imagen]

---

## Checklist and images

- Add **checklist** items and tick them when done.
- **Add image** in the description or attachments, depending on the detail UI.

[imagen]

---

## Tool / software

Searchable field: pick tools from the project catalog or create a new one for that project (for example engine, DCC, asset manager).

[imagen]

---

## Custom fields

If the project has its own fields (text or number), they appear in the detail. Those values are included in search, filters, and list sort.

[imagen]

---

## Comments and files

- Write **comments** in the task activity.
- `@name` mentions a teammate.
- **Attach file** copies the file into project storage (on shared projects it may sync later).

[imagen]

---

## Archive, duplicate, delete

At the foot of the detail (depending on permissions):

- **Archive** — hides from the active board; can be restored.
- **Duplicate** — copy with a clean history.
- **Delete** — removal with confirmation.

When you complete a repeating task, the next one is created with the date shifted.

[imagen]

---

## Next step

→ [Tutorial 4 — Team and sync](./04-equipo-y-sincronizacion.md)


## Card templates and importing

1. Open **Project options → Card templates**. Select a card, name the template and click **Save**. Choose **Use template** in a board column to create a card with the same fields and unchecked checklist items. Templates are stored per project on this computer.
2. The central administrator can open **Project options → Import cards** and choose a CSV with headers or a Trello board JSON file. Map CSV fields and source stages to columns. Review the preview and click **Add cards**. Trello JSON supports labels and checklists. Comments, attachments and archived Trello cards are outside the import.
