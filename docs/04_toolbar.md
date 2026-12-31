# 4. Toolbar and row actions

The Native Gantt has two layers of controls:

- A **toolbar** at the top — Options panel, zoom controls, Today, the standard Odoo search bar.
- **Per-row icon actions** in the grid — icons for the common actions, shown **on the row they act on**.

You don't need to "select" a task before doing something to it. The icons on the row are always tied to that row.

## 4.1 Where the toolbar lives

```
┌──────────────────────────────────────────────────────────────────────┐
│  Options panel + Zoom + Today  │  Search bar (filter / groupby / …) │
├────────────────────────────────┴────────────────────────────────────┤
│  Grid (rows have icon actions, see §4.5)  │  Timeline                │
```

The right-side area is the **standard Odoo search bar** — filters, group-by, favorites work as everywhere else in Odoo. The left-side area is unique to Native Gantt and is described below.

## 4.2 Options panel

The Options panel is a row of icons. The toggles remember their state between sessions; number 4 is a button and number 8 an indicator.

![Close-up of the Options panel: 8 icons numbered 1–8 from left to right; the WBS toggle, number 5, is drawn here with an earlier icon, now it is a numbered list](images/04_options_panel.png)

| # | Toggle | See |
|---|--------|-----|
| 1 | List filter (column-display cycle) | [§4.2.2](#422-list-filter) |
| 2 | Industry show / hide | [§4.2.3](#423-industry-show-hide) |
| 3 | Week type (ISO / regular) | [§4.2.1](#421-week-type) |
| 4 | Export to file (PDF) | [§4.2.8](#428-export-to-file) |
| 5 | WBS column show / hide | [§4.2.4](#424-wbs-column-show-hide) |
| 6 | Resource load panel | [§4.2.5](#425-resource-load-panel) |
| 7 | Edit mode | [§4.2.6](#426-edit-mode) |
| 8 | Tree view indicator | [§4.2.7](#427-tree-view-indicator) |

### 4.2.1 Week type

Switches the week numbers of the **Weeks** zoom between **ISO week** (default) and the regular count, where week 1 is the week that holds 1 January. The other zoom levels show no week numbers. Icon: a calendar.

### 4.2.2 List filter

Cycles between three column-display modes for the grid:

- **Show all columns** — name, duration, start date and end date.
- **Duration only** — name and duration. This is the mode you start with.
- **Hide all columns** — the name only.

Click the icon to go to the next mode; its tooltip names the mode a click switches to. With all the columns shown the grid is wider, unless you have set its width yourself, see [§5.6](05_columns.md#56-resizing-the-grid-panel).

### 4.2.3 Industry show / hide

Shows or hides, on each group row of a grouped Gantt, the bars of the tasks the group contains. Hide them when you want a group row to stay clean. The button's tooltip names what a click does: *Hide Industry* while the bars are shown, *Show Industry* while they are hidden. The choice is remembered between sessions. Icon: a factory.

### 4.2.4 WBS column show / hide

Toggles the WBS (Work Breakdown Structure) numbering column. Green when WBS is visible, gray when hidden. Icon: a numbered list.

### 4.2.5 Resource load panel

Shows or hides the **resource load panel** at the bottom of the Gantt — one row per resource, with the resource's task bars laid over time and overlapping tasks stacked into separate tiers, so double-booked work shows at a glance. With **Detail Plan** on, the panel draws when each resource works, not the whole task ([§6.3](06_settings.md#63-resource-load-panel)). Two tiers do not always mean two jobs at once: they mean that two bars overlap, and a short task inside a longer one may be done before or after its work. Green when shown, gray when hidden. Icon: people. The button is in the Gantt of tasks; the other Gantt views (work orders, time off, projects, resources, the detail plan) have no such button and no panel.

### 4.2.6 Edit mode

Decides how the form opens when you click a name in the grid. With Edit mode on, it opens in a window over the Gantt; with Edit mode off (**Info mode**), it opens as a page and you leave the Gantt. The cells of the grid are not edited in either mode, see [§5.4](05_columns.md#54-editing-a-task-from-the-grid). The choice is remembered between sessions. Green when Edit mode is on. Icon: a pencil.

### 4.2.7 Tree view indicator

The sitemap icon is green while rows are shown as a tree and red while they are a flat list. Point at it or click it to read why:

- **In the Gantt of tasks** the tree is shown for one project, grouped by project, with no filter other than **Open Tasks**. On Odoo 19 and 20 this filter is called **Open**. *Tasks → All Tasks* is always a flat list; open a project to see its tree and move its rows.
- **In the other Gantt views** (work orders, time off, projects, resources, the detail plan) rows are shown as a flat list and cannot be moved in this view.

The hand cursor appears only over a row that can be moved.

### 4.2.8 Export to file

Prints the rows on the screen to a PDF; the tooltip reads *Screen to PDF*. It works in the Gantt of tasks and needs the module `project_native_report_advance`; without the module a message asks you to install it. Rows under a collapsed branch are not printed. A project is saved to an XML or Excel file from the **Exchange** menu instead, see [Chapter 10](10_exchange.md). Icon: a sheet of paper.

## 4.3 Zoom and Today

A button group sitting next to the Options panel.

### 4.3.1 Today

Jumps the timeline to today's date and centers the viewport on it.

The chart also opens on today when today falls inside the plan. When the plan is over or has not started yet, it opens on the first open task; when every task is done, on the last bar.

### 4.3.2 Intra-day zoom: 1H / 2H / 4H / 8H

Zooms the timeline so each cell represents 1, 2, 4, or 8 hours. Use these for plans where individual workdays matter and tasks are scheduled to specific hours.

### 4.3.3 Over-day zoom: Days / Month / Weeks / Quarter

Zooms the timeline to show one cell per day, month, week, or quarter. Use these for plans that span weeks to years.

The active zoom level is highlighted in the button group.

![Close-up of Today button and 8 zoom buttons numbered 1–9, with Days active](images/04_zoom_today.png)

| # | Button | See |
|---|--------|-----|
| 1 | Today | [§4.3.1](#431-today) |
| 2 | 1H | [§4.3.2](#432-intra-day-zoom-1h-2h-4h-8h) |
| 3 | 2H | [§4.3.2](#432-intra-day-zoom-1h-2h-4h-8h) |
| 4 | 4H | [§4.3.2](#432-intra-day-zoom-1h-2h-4h-8h) |
| 5 | 8H | [§4.3.2](#432-intra-day-zoom-1h-2h-4h-8h) |
| 6 | Days | [§4.3.3](#433-over-day-zoom-days-month-weeks-quarter) |
| 7 | Month | [§4.3.3](#433-over-day-zoom-days-month-weeks-quarter) |
| 8 | Weeks | [§4.3.3](#433-over-day-zoom-days-month-weeks-quarter) |
| 9 | Quarter | [§4.3.3](#433-over-day-zoom-days-month-weeks-quarter) |

### 4.3.4 What the chart keeps in view

The date in the middle of the screen stays there when you change the filter or the zoom, when you reschedule, and when you come back from a task form. If the new filter leaves that date outside the plan, the chart stands at its nearest end and returns to the date when the filter goes.

## 4.4 Search bar

The right half of the toolbar is the **standard Odoo search bar**:

- **Search** — type to filter tasks by name (and any other indexed search field configured for the task model).
- **Filters** — the filters of the Odoo task list, for example *My Tasks*, *Unassigned* and *Open Tasks*. On Odoo 19 and 20 *Open Tasks* is called **Open**; this manual uses the name of Odoo 18.
- **Group By** — group rows by stage, assignee, project, etc. The Gantt respects the grouping in the grid, and its groups stand in the order of the Odoo list grouped the same way. Priority is the exception: the list of tasks puts High first, the Gantt does not. When the first Group By is a date field, you can group by day, week, month, quarter or year (month when none is named): one group per period, in the order of the dates and in your timezone, with the records that have no date in a *None* group at the end. Weeks start on the first day of the week of your language.
- **Favorites** — saved searches.

![Tasks grouped by the month of the deadline: one group row per month in date order, with the tasks that have no deadline in a None group at the end](images/04_group_by_date.png)

Behaviour matches the search bar in any other Odoo view.

## 4.5 Per-row actions (in the grid)

Each row in the grid exposes a set of inline icons. The icons available depend on whether the row is a **group** (a project / grouping header) or a **task**.

![Project root row "Native Gantt Demo" with three numbered icons (1 Reschedule, 2 Add, 3 Export wizard)](images/04_row_actions.png)

| # | Icon | Action | See |
|---|------|--------|-----|
| 1 | refresh | Reschedule the project (project rows) | [§4.5.2](#452-reschedule) |
| 2 | plus | Add task / subtask (appears when you point at the row) | [§4.5.1](#451-add-task-subtask) |
| 3 | arrow | Export to PDF (project rows) | [§4.5.6](#456-export-to-pdf) |

**Note.** *Open task form* (§4.5.3) is triggered by clicking the task name itself — there is no separate icon. Point at a task row and a **pencil** appears next to the plus: it renames the task ([§5.4](05_columns.md#54-editing-a-task-from-the-grid)). *Focus on row* (§4.5.4) and the *Reschedule pending indicator* (§4.5.5) stand at the left edge of the grid. In the picture the icons are green and red; now they are gray.

### 4.5.1 Add task / subtask

Icon: a **plus**. It appears when you point at the row.

- On a **group row** — creates a new task in that group. The task form opens with the field of the group pre-filled: the project on a project row, the stage in a Gantt grouped by stage, and so on. With several levels of grouping, the groups above the row are filled in too.
- On a **task row** — creates a subtask of that task. The form opens with the parent task pre-filled.

Save the form and the Gantt refreshes automatically.

### 4.5.2 Reschedule

Icon: a **refresh arrow**.

Available on the row of a project. The group of tasks that have no project has no Reschedule icon (and no export icon), because a plan is built for a project; its plus icon still adds a task, and the task is created without a project. Triggers the auto-scheduler for that project. On success, you get a notification with the number of tasks updated. If a Manual task stands earlier than its link allows, the plan is still built and a yellow notice lists the links that are not kept ([§9.4](09_planner_refusals.md#94-the-plan-is-built-but-a-link-to-a-manual-task-is-not-kept)). The same happens when the plan cannot keep a link to a task of another project ([§9.4](09_planner_refusals.md#a-link-to-a-task-outside-the-project)). On failure, the notification says why the plan was not built, and the dates of the tasks and of the project stay as they were. Chapter 9 lists each message and what to do about it; fix the cause and click Reschedule again.

#### Done, cancelled and template tasks

Reschedule plans the work that is still ahead. What it does with the rest depends on the status of the task:

| Task | What the plan does with it |
|---|---|
| **Done**, with a start and an end | Leaves it on its dates. Its people are busy in the hours of the task, and the tasks linked after it count from its end. A link that its own dates break is not reported |
| **Done**, without dates | Leaves it out |
| **Cancelled** | Leaves it out, like an archived task: it holds no hours and no links, and it does not move the end of the project or the critical path. Its dates are not changed |
| A task template and its subtasks (Odoo 19 and 20) | Leaves them out |
| Tasks of a project template (Odoo 19 and 20) | The template is planned by itself; its hours keep nobody busy in other projects |

A Done task that still has open subtasks is a group like any other: its dates come from its subtasks. A Done task dated more than ten years away from the start of the project (from its end, in a Backward plan) is left out, and its dates are not changed. Set a task back to an open status and the next **Reschedule** plans it again.

A task the planner placed before it was done keeps the hours it was given: time off or another schedule entered later does not change them.

A task finished ahead of time keeps its people until its end date, because Native does not know when the work really stopped. To free them, shorten the task to the day it was finished and click **Reschedule**. A task linked after a Done task that ends in the future waits for that date.

If you change the people of a Done task or their load factor, the next **Reschedule** books the new assignment within the dates of the task. If you shorten it, the hours outside the new dates are freed; if you make it longer, its people are booked for the new dates.

Done and cancelled tasks are hidden while the **Open Tasks** filter is on; remove the filter to see them.

### 4.5.3 Open task form

Click the **task name** in the grid. The standard Odoo task form opens — same form a user would see in the list view. With **Edit mode** on ([§4.2.6](#426-edit-mode)) it opens in a window over the Gantt, otherwise as a page. All Gantt-specific fields (plan duration, schedule mode, constraints) are on the form's *Gantt View* tab.

### 4.5.4 Focus on row

Icon: a **crosshair**.

Brings the start of the task's bar to the middle of the timeline. Useful in long task lists. On a group row the icon does nothing.

### 4.5.5 Reschedule pending indicator

Icon: a red **exclamation mark**.

Read-only indicator. It appears on rows where a planning recalculation is pending — the task data was changed in a way that affects scheduling, but the project hasn't been rescheduled yet. Click the refresh arrow on the project row (§4.5.2) to clear it.

### 4.5.6 Export to PDF

Icon: an **arrow**.

Stands on the rows of projects and needs the module `project_native_report_advance`; without the module a message asks you to install it. Opens the export wizard pre-filled with the project and current zoom level. The dates of the tasks, the months and the week labels in the report follow your language and its date format, and the times are in your time zone.

*Date From* and *Date To* set the edges of the chart. A bar that runs past an edge is cut there; a task outside the dates keeps its row without a bar.

![The PDF Report window for a project: the scale, Date From and Date To, the WBS codes, and the link to the finished file](images/04_pdf_window.png)

A task with *Set Color Task* ticked is printed in its own colour, the others in the usual colour of their schedule mode: here *Order furniture* is Manual and the rest are Auto. The corner of the sheet names the time zone of its dates.

![The printed sheet from 4 to 23 January: the task list with dates and durations on the left, the bars and links on the right, bars that run past the dates are cut at the edge](images/04_pdf_sheet.png)

## 4.6 Expand and collapse

The grid is a tree. Each parent row has an expand/collapse element next to its name.

- Click the toggle to expand or collapse a single branch.
- The expand/collapse pattern is **remembered between sessions**. Reopen the Gantt later and the tree opens exactly the way you left it.

Expand/collapse is per branch — there is no single button that opens or closes everything at once.

The tree is there when you open the tasks of a project, with the **Open Tasks** filter on — you do not need to clear the filter to see branches and their toggles. **Tasks → All Tasks** shows the tasks of all projects as a flat list; to work with branches, open the project.

A task you have **closed** stays on the schedule as a **gray, italic row** while it still has open subtasks. It is kept only to hold those open subtasks in their place; you cannot move or resize it on the timeline. Once every subtask below it is closed too, the row disappears from the Open Tasks view.

Remove the **Open Tasks** filter to see the whole project: done and cancelled tasks come back to their places in the tree, each as a gray, italic row. Without the filter you can drag these rows like any other, and change the dates of a closed Manual task on the timeline.

![The whole project without the Open Tasks filter: done tasks and a cancelled one stand in their places as gray, italic rows between the open ones](images/04_closed_rows.png)

![A closed parent task with open subtasks shown as a gray, italic anchor row that holds its open children in place](images/04_tree_anchor.png)

![Highlighted chevron toggle next to "Phase 1: Backend" — click it to collapse the branch (or to expand a collapsed one)](images/04_expand_collapse.png)
