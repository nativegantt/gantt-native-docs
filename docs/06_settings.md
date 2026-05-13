# 6. Display and scheduling settings

This chapter explains the settings that change what the Gantt shows and how it schedules tasks.

## 6.1 Where settings live

There are four places where Gantt-related settings live:

| Setting type | Where | Examples |
|--------------|-------|----------|
| **Quick view toggles** | Options panel in the toolbar — see [§4.2](04_toolbar.md#42-options-panel) | Show/hide WBS, Show/hide resource load, Edit mode |
| **Per-task scheduling** | Task form — *Gantt View* tab — see [Chapter 8](08_task_editor.md) | Schedule mode (auto/manual), constraints, plan duration, predecessors |
| **Per-project** | Project form | Working Schedule (resource calendar), assignees |
| **Working time** | Odoo standard: **Employees → Configuration → Working Schedules** | Working hours, weekends, holidays |

The rest of this chapter walks through the display-side settings that are not covered elsewhere.

## 6.2 Critical path

The critical path is the chain of tasks that, if delayed, will delay the entire project. Native Gantt highlights the critical path automatically when the schedule is computed.

- Tasks on the critical path are tinted in a different colour from regular tasks.
- The dependency arrows leading along the path are also highlighted.
- "Near-critical" tasks (on a chain that has very little slack) are highlighted in a softer warning colour.

The critical path is recomputed every time you click the **refresh arrow** (Reschedule, [§4.5.2](04_toolbar.md#452-reschedule)) on a project row.

![Native Gantt Demo project after Reschedule — the bar tinted and labelled "critical path" is on the project's longest dependency chain; tasks on this chain control the project end date](images/06_critical_path.png)

## 6.3 Resource load panel

Toggle the resource load panel from the Options panel — see [§4.2.5](04_toolbar.md#425-resource-load-panel).

When on, a panel appears at the bottom of the Gantt with one row per resource. Each row shows the resource's load over time as a bar.

### Colour coding

- **Green** — utilisation under 80% (resource has free capacity).
- **Yellow** — utilisation between 80% and 100% (busy but on plan).
- **Red** — utilisation over 100% (resource is overloaded — assignments exceed working time).

### Hover details

Hover a resource row to see:

- Total assigned tasks
- Tasks flagged as having issues (e.g. constraint conflicts)
- Total scheduled hours
- Average utilisation
- An **OVERLOAD** warning if average is over 100%

### Histogram detail mode

Click the expand toggle next to a resource name to switch that row into **histogram mode** — a daily breakdown of how many hours the resource is allocated each day, against their available capacity. Useful for spotting one-off overload days that average out across the week.

![Resource Load panel — Anna and Boris fit within their working time; Carl's row (highlighted) is overloaded because Implementation and Code review overlap, so they stack into two tiers](images/06_resource_load.png)

![Resource Histogram panel collapsed — click the ▶ toggle next to any resource (the cursor is shown on Anna's) to switch that row into histogram mode (daily breakdown vs available capacity)](images/06_resource_histogram.png)

## 6.4 Schedule mode per task

Each task has a **Schedule mode** setting on the form's *Gantt View* tab:

- **Auto** — the task's start and end dates are computed by the auto-scheduler, based on its predecessors, duration, and any constraints set.
- **Manual** — the user pins start/end manually; the auto-scheduler will not move the task.

When you change a task's mode or its scheduling-related fields (duration, constraints, predecessors), the project becomes "out of date" and the reschedule-pending indicator appears (see [§4.5.5](04_toolbar.md#455-reschedule-pending-indicator)). Click the refresh arrow on the project to apply the new schedule.

Detailed coverage of schedule mode, constraints, and predecessors is in [Chapter 8 — Task editor](08_task_editor.md).

## 6.5 Working time and calendars

Native Gantt uses Odoo's standard **Working Schedules** for all date math (auto-scheduling, duration calculation, deadline checks).

- Configure schedules under **Employees → Configuration → Working Schedules**. Standard Odoo: define working days, working hours, and time off.
- Attach a schedule to a project on the project form (the **Working Schedule** field).
- The auto-scheduler honours the schedule: tasks won't be scheduled into non-working days, durations are converted using the schedule's hours-per-day, etc.

Resources (assignees) can have their own personal Working Schedule. When set, the auto-scheduler uses the resource's schedule rather than the project's.

## 6.6 Visual time markers

Several visual elements appear automatically in the timeline based on task data — no toggle needed, but worth knowing what triggers each:

| Marker | Appears when | Looks like |
|--------|--------------|-----------|
| **Today line** | Current date is within the visible time range | Vertical line across the timeline |
| **Deadline marker** | The task has a *Deadline* date set | Vertical slider on the task row, before/after the task bar |
| **Done bar** | The task has a *Done* date | Distinct bar marking when the task was actually completed |
| **Ghost bar** | The task has time-sheet entries (real worked hours from Timesheets) | Thin secondary bar below the planned bar, showing actual work distribution |
| **Summary bar** | The task has subtasks | Bracket-style bar wrapping the children's date range |

The Ghost bar is the link between **planned** (the regular bar) and **actual** (Timesheets). It's useful when reviewing how a project is going against the plan.

![Full Gantt with four numbered callouts: 1 Today line (yellow column), 2 Deadline marker (vertical slider), 3 Done marker (green check-circle), 4 Summary bar (parent rolling its children)](images/06_visual_markers.png)

| # | Marker | What it means |
|---|--------|---------------|
| 1 | Today line | Highlighted column at the current date |
| 2 | Deadline marker | Vertical slider showing the task's `date_deadline` |
| 3 | Done marker | Check-circle on tasks with a `date_finished` value |
| 4 | Summary bar | Bracket-style bar wrapping a parent's children span |

**Ghost bar** is not shown — it appears only when the task has timesheet entries (Timesheets module). Add some `account.analytic.line` records on a task to see actual-vs-planned overlay.

## 6.7 Display modes — recap

Two display toggles cover most "what's visible" questions; both are documented in earlier chapters:

- **Three-mode column display** (Show all / Duration only / Hide all) — see [§5.2](05_columns.md#52-column-display-modes).
- **Expand / collapse rows** (per branch, persistent between sessions) — see [§4.6](04_toolbar.md#46-expand-and-collapse).

Use those when you want to switch between "I'm planning details" (full grid) and "I'm presenting status" (timeline-heavy).
