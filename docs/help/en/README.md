# Help — Synergi

**Language:** [Español](../es/README.md) · English · [Português](../pt/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Italiano](../it/README.md) · [日本語](../ja/README.md) · [中文](../zh/README.md)

Synergi is a task board for small teams (2–8 people). It works for games and for other kinds of work, depending on the project template and focus. It runs on desktop (Windows), with **local-first** data and optional sync between PCs.

[imagen]

---

## Home

From **Home** you create projects, open saved ones, or join a shared project.

The title bar shows the Synergi logo (returns to the Hub), notifications, and window buttons. Inside a project you also see the project icon and name, views, profile, **Team**, and **Share**.

| Action | What it does |
|--------|----------------|
| **New project** | Name, branch or focus, data folder, and workflow template |
| **Saved projects** | Local cards, or shared projects you already belong to |
| **Archived** | Archived projects; you can restore them |
| **Join** | Enter a shared project; you can choose the data folder |

[imagen]

In the sidebar: **What’s new**, **Help**, **Tutorials**, and **Options** (profile, theme, language, date format, day start, desktop notifications, and sound).

### Branch or focus, and data folder

When you create a project you pick a **branch or focus** (video games, software, product, marketing, design, audiovisual, architecture, research, events, or operations). That steers document types and typical work.

You can also choose where attachments, documents, and copies are stored. If you skip this, Synergi uses its default folder.

On an existing project, the Home panel can **move the data to another folder**. In **Project options** you can change the icon and the **card density** for that project.

---

## Project views

Inside a project you switch views from the top menu or the keyboard:

| Key | View |
|-----|------|
| `1` | Board (Kanban) |
| `2` | List |
| `3` | Roadmap (milestones) |
| `4` | Calendar |
| `5` | Project documentation |

`Ctrl+K` opens the palette to find a task, switch view, or run an action. `Ctrl+Z` undoes the last board task change; `Ctrl+Shift+Z` or `Ctrl+Y` redoes it.

[imagen]

**Board:** columns follow the project template; drag cards or use **Move to…**.

**List:** table with filters. **Columns** shows or hides fields. Multi-select to move stage, assign, set priority, or archive in bulk.

**Roadmap:** milestones in lanes. Bars use **start date** and **due date**. Each milestone shows progress of linked tasks.

**Calendar:** paints each task on its **due date** (or start date if there is no due date). **Month** and **Week** views. **Go to today** returns to the current month or week. **Today’s agenda** opens only today’s tasks without moving the calendar.

---

## Calendar

- Click a day: agenda with 24 hours in 2-hour slots. The day starts at the hour set in Options (default 6:00).
- Click a time slot: create a task at that hour.
- Click a task in the agenda: opens the maximized detail. Click outside or `Esc` returns to the agenda; `Esc` again closes the day.
- Drag a task to another day, another hour, or **No date**.
- Undated tasks appear under the month or week, as a list.
- A red line marks the current time in week view and in the day agenda.
- **Duration** paints a block on the agenda.
- Repeats (daily, weekly, monthly, specific weekdays or dates, or custom) look fainter than real tasks.

The due date cannot be earlier than the start date.

---

## Tasks

- **Click** a card or row: opens detail on the right.
- **Second click** on the same task: maximizes the detail. On the board, double-click also works.
- Click the center, where there is no task: closes the side detail. Filters and sorting leave it open.
- In the maximized view, `←` `→` change stage and `↑` `↓` change task.
- **`C`**: new task in the first stage.
- **`Esc`**: close maximized view, detail, or day agenda.

In the detail you can edit title, description, stage, assignee, watchers, priority, discipline, dates, duration, repeat, custom fields, checklist, images, attached documentation, tool/software, subtasks, dependencies, and comments.

**Discipline** is a list (design, art, code…) and accepts project-specific values. **Milestones** work the same way.

[imagen]

### Watchers, mentions, and fields

- **Watch** a task: you get notifications about its activity.
- In comments, `@name` mentions a teammate.
- The admin can define and **edit custom fields** (text or number). They work in search, filters, and sort.

### Subtasks and epics

- An **epic** can have child tasks.
- A normal task can have **subtasks** (`parentTaskId`).
- **×** on a subtask **unlinks** it from the parent; it does not delete the board card.

### Dependencies

- **Depends on** lists predecessors that should be resolved before working the task.
- Cycles are not allowed. If you delete a predecessor, the dependency is cleared on the others.

[imagen]

### Blocked work and bugs

- Mark **blocked** with a reason; clear it when resolved.
- **Bug** type with severity for triage.

---

## Filters and inbox

- Sidebar of saved filters and **Triage** view.
- **+ Filter** includes date: overdue, today, this week, or no date.
- In the project summary, **Overdue** lists late tasks.
- Option to **include subtasks** in results.
- Search looks at the title and other fields, including custom ones.

[imagen]

---

## Team and sync

### Local project

It exists only on your PC until you share it as **central admin**.

### Shared project

1. The central admin turns on sharing and gives the path/code.
2. Other members use **Join** on Home.
3. Periodic sync keeps the board and metadata aligned; attachments may download in the background.

[imagen]

| Role | Summary |
|------|---------|
| **Central admin** | Invites, approves requests, permissions, project options |
| **Second in command** | Can take over if the central admin is away |
| **Member** | According to permissions: create/edit only own or assigned work |

Join requests are accepted or rejected in **Share**. **Leave project** is in project properties (Home panel and gear).

In **Project options** (gear): sharing, custom fields, density, export/import, archive or leave the project.

Status on the Home card: synced, pending, no connection to the central admin, file progress.

---

## Notifications

The bell shows assignments, mentions, activity on tasks you watch, and due dates. The unread count is red. Each notification can be deleted. The tray icon shows a red dot when there are unread notifications.

If the window is not focused, Windows may show a desktop notification (Synergi icon). It only arrives if the task is assigned to you or you watch it. In **Options** you can turn those notifications off, choose the types, or change the sound; picking a sound plays a preview.

A click on the desktop notification opens the project and the task detail, including from Home.

If you change the time of a task that already notified, the reminder can fire again when it is due.

[imagen]

---

## Keyboard shortcuts (summary)

| Key | Action |
|-----|--------|
| `C` | New task (first stage) |
| `Esc` | Close maximized view, detail, or day agenda |
| `←` `→` | Maximized view: previous or next stage |
| `↑` `↓` | Maximized view: previous or next task |
| `1`–`5` | Switch view |
| `Ctrl+K` | Find a task, view, or action |
| `Ctrl+Z` | Undo a board task change |
| `Ctrl+Shift+Z` / `Ctrl+Y` | Redo |

---

## Step-by-step tutorials

- [Tutorial index](../../tutorials/en/README.md)
- [Create your first project](../../tutorials/en/01-crear-proyecto.md)
- [Board and views](../../tutorials/en/02-tablero-y-vistas.md)
- [Task detail](../../tutorials/en/03-detalle-de-tarea.md)
- [Team and sync](../../tutorials/en/04-equipo-y-sincronizacion.md)
- [Subtasks and dependencies](../../tutorials/en/05-subtareas-y-dependencias.md)

---

## Suggestions and support

From the app: **Help → Send suggestion** (opens your mail client).

Installed version: on Home, at the foot of the sidebar (`Synergi x.x.x`).

---

*Synergi user documentation. Updated with each version.*


## Card templates and importing

Open **Project options → Card templates**. Select a card, name the template and click **Save**. Choose **Use template** in a board column to create a card with the same fields and unchecked checklist items. Templates are stored per project on this computer.

The central administrator can open **Project options → Import cards** and choose a CSV with headers or a Trello board JSON file. Map CSV fields and source stages to columns. Review the preview and click **Add cards**. Trello JSON supports labels and checklists. Comments, attachments and archived Trello cards are outside the import.
