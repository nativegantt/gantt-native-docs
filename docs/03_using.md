# 3. Using Native Gantt

This chapter shows how to open the Gantt view and how its screen is laid out. The toolbar at the top is covered separately in [Chapter 4 — Toolbar](04_toolbar.md).

## 3.1 How to open Native Gantt

Once `web_gantt_native` and `project_native` are installed, two entry points become available in Odoo's standard **Project** app:

**1. From the projects list.** Open **Project → Projects**. In the view switcher (top-right of the list), click the Gantt icon (tooltip *Native Gantt*). The view shows all projects, by default grouped by customer.

**2. From inside a project.** Open any project. The tasks page opens. Click the same Gantt icon in the view switcher. The view now shows the tasks of that project, grouped by project by default.

![Projects list page (kanban) showing several demo projects including "Native Gantt Demo"](images/03_entry_projects_list.png)

![A project tasks page (Kanban) — the Native Gantt icon (highlighted, last in the view switcher) is the entry point to the Gantt view](images/03_entry_inside_project.png)

!!! note "MRP and Leave"
    `mrp_gantt_native` and `hr_holidays_gantt_native` add the same Gantt icon to **Manufacturing → Manufacturing Orders** and **Time Off → Leave Requests** respectively. The layout described below applies to all three apps.

## 3.2 Layout overview

The Gantt screen has three regions:

```
┌────────────────────────────────────────────────────────────────────────┐
│  Toolbar  (Chapter 4)                                                  │
├────────────────────────┬───────────────────────────────────────────────┤
│                        │                                               │
│   Grid                 │   Timeline                                    │
│   (task list +         │   (bars, dependencies, deadlines, ghosts)     │
│    columns)            │                                               │
│                        │                                               │
│   Chapter 5            │   Chapters 6–8                                │
│                        │                                               │
└────────────────────────┴───────────────────────────────────────────────┘
```

### Left — Grid

A tree of tasks with editable columns (name, start, end, duration, progress, assignee, predecessors, WBS, etc.). You can expand and collapse summary tasks, drag rows to reorder, and click a column header to add/remove fields. Columns are covered in [Chapter 5 — Columns](05_columns.md).

### Right — Timeline

The time scale at the top, the bars below. Each task row in the grid has a corresponding row in the timeline. Several bar types may appear on the same row:

| Bar | Meaning |
|-----|---------|
| **Regular bar** | The planned task (start → end, with progress fill) |
| **Summary bar** | A group/parent that wraps its children's span |
| **Deadline marker** | A vertical slider showing the task's `date_deadline` |
| **Ghost bar** | Actual time spent on the task, derived from timesheets |
| **Done bar** | Marks the date the task was completed |
| **Dependency arrow** | An arrow from one bar to another (FS / SS / FF / SF) |
| **Critical-path highlight** | Bars on the critical path are tinted differently |
| **Resource load row** | Optional panel below the timeline: one row per resource, overlapping tasks stacked into tiers |

Settings that toggle most of these (dependencies, baselines, rollups, critical path, resource panel) are covered in [Chapter 6 — Settings UI](06_settings.md).

### Top — Toolbar

Quick actions: zoom, Today, options panel, search bar. Per-task actions (add task, reschedule, focus) live as icons on each row in the grid. See [Chapter 4 — Toolbar](04_toolbar.md).

![Full Native Gantt screen of "Native Gantt Demo" project: toolbar (top), grid with WBS column (left), timeline with task bars and dependency arrows (right), Resource Load panel (bottom)](images/03_layout_overview.png)

### Multiple projects in one view

When the Gantt is opened from the projects list, multiple projects can be loaded at once: each appears as a top-level group in the grid, with its tasks underneath. This is the default scope of the entry point in §3.1 (1).
