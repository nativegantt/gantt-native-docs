# 5. Columns

The left half of the Gantt screen is the grid — a tree-shaped table with one row per task. Columns show task data; the timeline on the right shows the same data as bars on a date axis.

## 5.1 Default columns

The grid has a fixed set of columns:

- **Task name** — the row label, with the expand/collapse toggle for parent tasks.
- **Duration** — the time from the start of the task to its end, clock time: weekends, holidays and nights included. It is the length of the bar, not the work inside it. For a parent task, Duration is the length of its summary bar: from the earliest start to the latest end of its subtasks, not the length of the parent's own dates; a summary of zero length shows as zero. A parent nested inside another task has no summary until the order of the nested tasks is calculated, and until then the column shows the length of its own dates; the same holds for a parent whose subtasks have no dates. The working hours of an **Auto** task are on its form, under **Plan Duration** ([§8.4](08_task_editor.md#84-duration-fields)); a **Manual** task has no Plan Duration — you set its dates yourself and the column shows their length ([§8.3](08_task_editor.md#83-schedule-mode)).
- **Start date / End date** — the planned start and end of the task. They are hidden at first; turn them on with *Show all columns* (see §5.2).
- **WBS** — the number of the task in the tree, with a toggle of its own (see §5.3).

The rest of the task is shown on the timeline, not in columns:

- the **deadline** is a vertical marker on the row ([§6.6](06_settings.md#66-visual-time-markers));
- the **progress** is a thin line along the top edge of the bar, with the percentage on the bar unless the bar shows the task name;
- the **people** of the *Resources* tab stand to the right of the bar;
- the **predecessors** are the arrows between the bars.

![The grid as it opens the first time: the names of phases and tasks in a tree and one column, Duration; the dates are not shown](images/05_default_columns.png)

## 5.2 Column display modes

The Options panel (§4.2.2) switches the grid between three display modes, in a cycle:

1. **Show all columns** — name, duration, start date and end date.
2. **Duration only** — name and duration. The Gantt starts in this mode.
3. **Hide all columns** — the name only.

Click the toggle to advance to the next mode. The chosen mode is remembered between sessions.

With *Show all columns* the grid gets wider, so that the names stay readable beside the dates. Once you drag the edge of the grid (§5.6), it keeps your width in every mode. To give the timeline more room, hide the columns and drag the edge to the left.

![Duration only, the mode the Gantt starts in: names and durations on the left, bars on the right](images/05_display_modes.png)

## 5.3 WBS column

Toggle the WBS column from the Options panel (§4.2.4).

WBS (Work Breakdown Structure) numbering follows the tree shape:

- Top-level tasks: `1`, `2`, `3`…
- Subtasks of `1`: `1.1`, `1.2`, …
- Sub-subtasks of `1.1`: `1.1.1`, `1.1.2`, …

When the column is on, the WBS code appears next to each task name. WBS codes are **only shown on tasks**, not on group headers (projects).

When you reorder tasks (§5.5), the WBS is **recomputed automatically** so the numbering always reflects the current tree shape. After you delete a task, the codes of the remaining tasks run without a gap.

![Grid with the WBS column on: 1 / 1.1 / 1.2 / 2 / 2.1 / 2.2 from the top row down; Anna takes the tasks in the same order](images/05_wbs_column.png)

## 5.4 Editing a task from the grid

The cells of the grid show data and are not typed into. Two things can be edited from here:

- **The name.** Point at the row of a task and click the **pencil** next to its name. Type the new name and press **Enter** or click elsewhere to save it. **Esc** cancels. Group rows have no pencil.
- **Everything else.** Click the name to open the task form, where you change the duration, dates, assignees, predecessors and other fields.

**Edit mode** in the Options panel ([§4.2.6](04_toolbar.md#426-edit-mode)) decides where the form opens:

| Edit mode | A click on the name |
|---|---|
| Off | Opens the form as a page. You leave the Gantt. |
| On | Opens the form in a window over the Gantt. Save it, and the Gantt refreshes behind it. |

A click on the name of a group opens the record of the group, for example the project, in the same way.

![Grid with Edit mode on: the pencil in the Options panel is highlighted and labelled "Edit on"; a click on a task name, here Test plan, now opens the form over the Gantt](images/05_edit_mode.png)

## 5.5 Reordering rows by drag

Drag a task row in the grid to move it. The drop position decides what happens:

- **Drop inside another task** → the dragged task becomes a subtask of the target.
- **Drop just above or below another task** → the dragged task is reordered at the target's level (same parent).

After a reorder:

- The WBS column (if on) is recomputed.
- The project becomes "out of date" — the reschedule-pending indicator (the red exclamation, §4.5.5) appears on the moved row. Click the refresh arrow on the project (§4.5.2) to recompute the schedule.

**Who can move a row.** You can drag any task you are allowed to edit. To drop it inside another task, you need the right to edit that task too. The rows around it only shift, so it does not matter whether you may edit them. If you do not have the right to make the move, Odoo shows an *Access Error* and the row goes back to where it was. The row also goes back, with a message, when you drop a task of a project's own task list onto a task of another project: change the project on the task form first, then drop the row.

**When some tasks of the project are hidden from you.** Access rights can leave you with only a part of the list:

- Your task lands right next to the row you dropped it at: no hidden task is left between the two.
- WBS codes count the hidden tasks as well, so your rows can read `2`, `4`, `6`.
- A subtask whose parent is hidden from you stands in your list as a top-level task. When you move it among the top-level rows, it stays in its parent, and only its place there changes. To take it out, drop it inside a task you can see.

**The order of the rows is the order of work.** When one person has several tasks without links, and **Load control** keeps the person from doing two at once ([§8.8](08_task_editor.md#88-resources-tab)), the planner takes the tasks from the top row down, phase by phase. Drag a task or a whole phase higher, click the refresh arrow, and the person does it earlier. In a plan from the deadline the planner counts back from the end, so the top row stands last. Tasks planned *As late as possible* are placed from the end too, so among them the top row stands last.

A few things come before the order of the rows:

- Links and constraint dates. The planner places a task together with everything that follows it by links, so a linked task from a lower row can take the person's hours before the next row does. When the order between them matters, link them.
- The star of a task: starred tasks are taken first, in the whole project. Dragging an ordinary task above a starred one moves the row, not the dates.

While nobody has dragged a row or numbered the list, tasks stand by their Odoo sequence, and among equal ones the task created first is higher. Dragging a row or showing the WBS column numbers the rows as they stand; showing the column moves no row and no date. A task you add to a numbered list has no number yet: it stands at the top of its group, and the next **Reschedule** takes it first there. Drag it to its place before you reschedule.

A subtask whose parent is archived or belongs to another project stands in the list as a top-level task, because the planner still gives it time. It keeps its place: when a phase is archived or moved to another project, a subtask shown in the project stands where the phase stood, and a task you take out of its parent stands right after it.

!["Code review" mid-drag — the source row is outlined and a ghost row "C." follows the cursor below the grid; release at the desired drop position to reorder or indent](images/05_drag_reorder.png)

## 5.6 Resizing the grid panel

Between the grid and the timeline there's a vertical gutter. Drag it left or right to make the grid narrower or wider — the timeline takes the remaining space.

A second gutter stands between the task names and the columns: drag it to give long names more room.

The positions of both are remembered between sessions, so the layout stays the way you set it.

![Vertical gutter between grid and timeline highlighted (with the resize cursor) — drag horizontally to make the grid wider or narrower](images/05_gutter_resize.png)
