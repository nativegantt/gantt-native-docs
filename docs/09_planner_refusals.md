# 9. When the plan is not built

Clicking **Reschedule** ([§4.5.2](04_toolbar.md#452-reschedule)) either builds a plan or refuses. A refusal never leaves a half-built plan: **the dates of the tasks and of the project stay exactly as they were before the click**, and the notification says why. This chapter lists the messages and what to do about each.

![From the Reschedule click to the outcome: a refusal that leaves every date as it was, a saved plan, or a saved plan with a Critical path not computed notice](images/09_planner_flow.png)

A plan can also be built while something around it could not be kept or computed. That is a warning, not a refusal. A long notice scrolls inside its box, so the end of a long list stays within reach. See [§9.3](#93-the-plan-is-built-but-the-critical-path-is-not), [§9.4](#94-the-plan-is-built-but-a-link-to-a-manual-task-is-not-kept), [§9.5](#95-the-plan-is-built-but-a-constraint-date-is-not-kept), [§9.6](#96-the-plan-is-built-but-a-link-of-a-task-with-subtasks-is-not-kept) and [§9.7](#97-the-plan-is-built-but-a-link-with-an-archived-task-is-not-kept).

## 9.1 Before planning starts

| Message | What it means | What to do |
|---------|---------------|------------|
| *Not work in manual mode. Please set in project: Backwork or Forward* | The project's **Scheduling Type** is *Manual*, so there is nothing to plan. | On the project form, *Gantt View* tab, set the type to *Forward* or *Backward*. |
| *Circular dependencies detected in project tasks. The following tasks are involved…* | The links form a loop: a task depends, through other tasks, on itself. A link to a task with subtasks counts for each of its subtasks, so a loop can run through it; the task with subtasks is then named as well. | Open the named tasks and delete one link of the loop on the *Predecessor* tab. |
| *This project is being rescheduled by another user. Try again in a moment.* | Another planning of the same project is running. | Wait a moment and plan again. |
| *… is …, outside the planning horizon: dates from … to … can be planned.* | A date stored on the project or on a task lies outside the range the planner can work with. The message names the field, the task or project, the value and the allowed range (see [§6.5.1](06_settings.md#651-project-dates)). The end a Forward plan wrote itself never causes this refusal: it is the plan's own output, and the next plan replaces it. | Correct the named date. |
| *The plan was not built: the link between task '…' and task '…', which is outside the project, cannot be kept: '…' starts …, but the link needs it not before …* (a Backward plan: *ends …, but the link needs it not after …*) | A task is linked to a task of another project, or to a task that has no project. The plan never moves that other task; its dates bound the task of this project. The task cannot be placed where the link needs it for a reason other than its own constraint date, so nothing is saved. A constraint date never causes this refusal: it yields to the link ([§9.5](#95-the-plan-is-built-but-a-constraint-date-is-not-kept)). A task in *Manual* mode is never refused for such a link: see [§9.4](#94-the-plan-is-built-but-a-link-to-a-manual-task-is-not-kept). | Move the other task, change the constraint of the named task, or delete the link on the *Predecessor* tab. |
| *The plan was not built: the link between task '…' and a task of another project that you cannot access cannot be kept: '…' cannot be placed where the link needs it.* | The same refusal when you have no access to the other task. The message does not name it and does not show its dates. | Ask someone with access to that task to move it or to remove the link. |

![A refusal notification after clicking Reschedule on a project whose Scheduling Type is Manual](images/09_refusal_notice.png)

## 9.2 While the plan is built

When planning fails after it has started, the message reads **The plan was not built: *phase* failed: *reason***. The phase says where it stopped:

| Phase in the message | Where it stopped |
|----------------------|------------------|
| data preparation | reading the project, tasks, links and calendars |
| forward pass calculation | the earliest dates of the tasks |
| backward pass calculation | the latest dates of the tasks, from which float and the critical path are taken; it runs for plans of both directions |
| project date recalculation / project date finalization | the dates of the project itself |
| ALAP constraint processing | tasks planned *as late as possible* |
| writing results | saving the new dates |

The reason after the colon is what to act on. The usual ones:

- ***Cannot schedule task "…" … Maximum iteration limit (3650 days) reached.*** The planner looks for working time at most 3650 days (about ten years) from where a task's search starts, in the direction of the pass: later for a forward pass, earlier for a backward one. A task that cannot be placed in that span is refused, for example at the end of a very long queue of tasks on one resource. The message lists the remaining working time per resource. Shorten the tasks, add resources or working hours, or split the queue.

If the reason is not one of these, the server log holds the details; send the message to your administrator.

## 9.3 The plan is built, but the critical path is not

A yellow notice titled **Critical path not computed** means the plan is built and its dates are kept, but the critical path could not be computed. The critical marks of the earlier plan are cleared, so they are not read as current, and the *Critical Path Analysis* block of the project form reads *Critical path not computed*. Plan again; if the notice repeats, ask your administrator to check the server log.

## 9.4 The plan is built, but a link to a Manual task is not kept

A *Manual* task keeps the dates you pinned ([§8.3](08_task_editor.md#83-schedule-mode)). When one stands earlier than its link allows, for example it starts before its predecessor ends, the plan is still built and saved, the Manual task stays where it is, and the link is not kept. A yellow notice titled **Links to Manual tasks not kept** says so and explains what happened and then lists the links, one bullet line for each: the Manual task, the task it is linked with, and by how much the dates miss, in days, hours and minutes. Five links are shown; if there are more, the list ends with a line *…and N more*. A Critical path notice, if there is one, follows the list in the same notice.

![The notice after Reschedule on a project where three Manual tasks start before their predecessors end, one line for each link](images/09_manual_links_notice.png)

To clear it, move the Manual task, or change the dates or the constraint of the task before it, then click **Reschedule** again. When no link is left unkept, the green *Planning Complete* notice appears as before. The notice is not stored on the task and does not come back by itself. This holds for links to tasks of other projects too. A link between two Manual tasks is not checked: both dates are yours.

### A link to a task outside the project

A plan moves only the tasks of its own project. A link that leads from a task of the project to a task outside it (in a Backward plan, from a task outside it to a task of the project) therefore does not move the other task. When the finished plan breaks such a link, the plan is still built and saved, and a yellow notice titled **Links to other projects not kept** lists one line for each link: the task of this project, the date it got, the other task, the date the link needs, and how much they miss by. When you have no access to the other task, the line names only your task: it shows neither the other name nor any date.

Two tasks can also wait for each other through links between projects, directly or through other tasks. The plan does not keep the links that close such a loop: it is built without them, the same notice names them, and the dates stay where they are from one **Reschedule** to the next. Remove one link of the loop.

On Odoo 18 and 20, when the lag of a link with a task of another project cannot be counted, because the working calendar has no hours that far, the line says so and names the calendar and the day up to which (in a Backward plan, from which) it has working hours. Extend the lines of the calendar.

A link between two *Manual* tasks is not checked, and neither is a link into a task that is done. Five links are shown; if there are more, the list ends with a line *…and N more*. When the same plan also has other links or dates that are not kept, one notice titled **Some dates and links not kept** lists them all.

To clear it, move the other task, change the dates, the duration or the people of the task of this project, or delete the link on the *Predecessor* tab, then click **Reschedule** again.

## 9.5 The plan is built, but a constraint date is not kept

The plan is built and saved, but some tasks could not take the date of their constraint ([§8.5](08_task_editor.md#85-constraints)). A yellow notice titled **Constraint dates not kept** lists one line for each such task: the task, the constraint and its date, and one reason.

| The line says | What it means | What to do |
|---------------|---------------|------------|
| *… the link with '…' needs it to start not before …* | A link does not allow the date. The link is kept, and the line names the other task and the date the link requires. When you have no access to the other task, the line names neither it nor its dates. | Change the date, the constraint, the link, or the task it comes from. |
| *… the people of the task are not available at that time* | The people are booked on other tasks, on leave, or do not work on that day. What keeps them is not named: it may belong to a project you cannot see. | Change the date or the people of the task. |
| *… the work does not fit between the start of the project and that date* (in a Backward plan: *between that date and the end of the project*) | The work is longer than the time there is, counted in the working hours of the project or of the people of the task. | Move the date or the edge of the project, or shorten the work. |

When several reasons hold at once, the first of them in this order is named. Five lines are shown; if there are more, the list ends with a line *…and N more*. When links to Manual tasks ([§9.4](#94-the-plan-is-built-but-a-link-to-a-manual-task-is-not-kept)) are broken in the same plan, one notice titled **Some dates and links not kept** lists both.

![The notice after Reschedule when three constraint dates are not kept, each for its own reason, with the mark on each bar](images/09_constraint_notice.png)

After the change click **Reschedule** again. The bar and the Info tab keep the mark until the next plan.

## 9.6 The plan is built, but a link of a task with subtasks is not kept

Some links speak of the start or the end of a whole group of subtasks ([§8.7](08_task_editor.md#87-predecessors-tab)). The plan does not move the subtasks for them. When the finished plan breaks such a link, a yellow notice titled **Links of groups not kept** lists one line for each: the task with subtasks, the task it is linked with, and the date the link needs. A group whose people finished their shift while the predecessor still works is named too. The same notice names a link between a task and the parent it belongs to, which no plan can keep. When you have no access to one of the tasks, the line names neither it nor any date.

![The notice after Reschedule when a link needs the whole group of subtasks to end later than it does](images/09_group_links_notice.png)

To clear it, link the subtask that really has to wait, or change the type of the link, then click **Reschedule** again; a link between a task and its own parent has to be deleted. When the same plan also breaks links to Manual tasks or misses constraint dates, one notice titled **Some dates and links not kept** lists them all.

## 9.7 The plan is built, but a link with an archived task is not kept

An archived task is not part of the plan, so the plan does not wait for it ([§8.7](08_task_editor.md#links-with-an-archived-task)). When a task that waited for an archived one now stands earlier than the link allowed, the plan is built and a yellow notice titled **Links to archived tasks not kept** names both tasks and says by how much the dates miss. A link the dates still keep is not listed. When you have no access to the archived task, the line does not name it. To clear the notice, restore the archived task or remove the link, then click **Reschedule** again. When the same plan also leaves other links or constraint dates unkept, one notice titled **Some dates and links not kept** lists them all.

![The notice after Reschedule when a task stands earlier than its link with an archived task allows](images/09_archived_links_notice.png)
