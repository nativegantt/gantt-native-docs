# 7. Quick task actions

This chapter shows how to do common task operations — add, indent, delete, filter, mark as milestone, remove dependencies. Native Gantt does not group them under a single right-click menu; instead, each action lives where it makes most sense in the UI.

## 7.1 Where to find each action

| You want to… | Where to do it | See |
|--------------|----------------|-----|
| Add a task or subtask | Click the **plus icon** on the row in the grid | [§7.2](#72-add-a-task-or-subtask) / [§4.5.1](04_toolbar.md#451-add-task-subtask) |
| Rename a task | Click the **pencil** next to its name in the grid | [§5.4](05_columns.md#54-editing-a-task-from-the-grid) |
| Reorder, indent, or outdent | **Drag the row** in the grid | [§7.3](#73-reorder-indent-and-outdent) / [§5.5](05_columns.md#55-reordering-rows-by-drag) |
| Mark a task as a milestone | Open the task form → *Gantt View* tab → tick **Is Milestone** | [§7.4](#74-mark-a-task-as-a-milestone) |
| Delete a task | Open the task form → action menu → **Delete** | [§7.5](#75-delete-a-task) |
| Filter the tasks shown | Use the search bar at the top of the Gantt | [§7.6](#76-filter-tasks) / [§4.4](04_toolbar.md#44-search-bar) |
| Remove a dependency arrow | Click the arrow on the timeline → popup → delete | [§7.7](#77-remove-a-dependency-arrow) |
| Reschedule the project after edits | Click the **refresh arrow** on the project row | [§4.5.2](04_toolbar.md#452-reschedule) |
| Edit a task's data | Click the task name in the grid; with **Edit mode** on, the form opens over the Gantt | [Chapter 8](08_task_editor.md) / [§4.2.6](04_toolbar.md#426-edit-mode) |

## 7.2 Add a task or subtask

Click the **plus icon** on the row where you want to add a task:

- On a **group row** — adds a new task with the field of that group filled in, for example the project or the stage.
- On a **task row** — adds a subtask of that task.

Full details and pre-filled fields: [§4.5.1](04_toolbar.md#451-add-task-subtask).

## 7.3 Reorder, indent, and outdent

Drag a row in the grid. The drop position decides what happens:

- **Drop inside another task** → the dragged task becomes a subtask (indent).
- **Drop just above or below another task** → the dragged task is reordered at the target's level (outdent or peer reorder).

The WBS column is recomputed and the project is marked for reschedule. At the next **Reschedule** a person with several tasks takes them in the new order of the rows. Who can move a row and other details: [§5.5](05_columns.md#55-reordering-rows-by-drag).

## 7.4 Mark a task as a milestone

A milestone is a zero-duration marker on the timeline (typically a diamond shape) that pins a project event — a delivery, a sign-off, a go-live.

To convert a task to a milestone:

1. Open the task form (click the task name in the grid).
2. Switch to the **Gantt View** tab.
3. Tick **Is Milestone**.
4. Save.

The task now appears as a milestone marker in the timeline.

![An Auto milestone on the Gantt: a flag where the task before it ends, with links to and from it](images/07_milestone_point.png)

What the plan does with it after **Reschedule**:

- **An Auto task** takes no time: it stands where its predecessors end (in a plan from the deadline, where its successors start) and delays nothing. It is left out of the critical path length and is saved to a Microsoft Project file with a zero duration. Its stored plan duration comes back if you untick **Is Milestone**.
- **A Manual task** keeps the dates and the duration you gave it. For a single point, set the same start and end date, or switch the task to Auto.
- **A task with subtasks** spans its subtasks like any other parent task.

Like any task, only a Manual milestone can be dragged along the timeline.

## 7.5 Delete a task

To delete a task, open the task form (click the task name) and use the standard action menu (the cog/⋮ button) → **Delete**.

!!! warning "Parent tasks"
    Deleting a parent task is refused while one of its subtasks stays behind: the message names up to three of those subtasks, gives their total count, and marks the archived ones. Subtasks you have no access to are counted, not named: ask someone who can open them. Delete the subtasks or move them elsewhere first. Deleting a whole project removes its tasks together with it.

!!! warning "Linked tasks"
    Deleting a task is refused while a task that stays depends on it: that task would lose its link without a word. The message names up to three such tasks and gives their total count; tasks you have no access to are counted, not named. Delete the links first ([§7.7](#77-remove-a-dependency-arrow)), or delete the linked tasks together. When one of the waiting tasks is hidden from you, you cannot see its link, and the message asks you to ask the project manager of those tasks to remove it (for manufacturing orders, someone who has access to them). Links between tasks deleted together go with them, and so do the links of a deleted project, unless a task of another project depends on one of its tasks. Manufacturing orders linked on their own Gantt follow the same rule.

## 7.6 Filter tasks

Use the search bar at the top of the Gantt — typing filters by name, the **Filters** menu applies predefined filters configured for the project module, and **Group By** changes the grouping in the grid.

The search bar is the standard Odoo search widget. Full details: [§4.4](04_toolbar.md#44-search-bar).

## 7.7 Remove a dependency arrow

Dependencies between tasks are drawn as arrows on the timeline. To remove one:

1. **Click the dependency arrow** on the timeline (the line connecting two task bars).
2. A small popup appears next to the arrow, listing every dependency that touches the clicked task — *from* and *to* both directions, with the relationship type.
3. Click the **delete button** (the red ✕ circle) next to the dependency you want to remove.

The arrow disappears immediately. Other dependencies of the same task remain.

![Native Gantt timeline with dependency arrows visible — each arrow has a small endpoint circle on the predecessor side; clicking it opens the delete popup (popup not shown in this static screenshot)](images/07_dependency_delete.png)

You can also manage dependencies on the task form's *Predecessors* tab — see [Chapter 8](08_task_editor.md).
