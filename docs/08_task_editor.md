# 8. Task editor

When you click a task's name in the grid, the standard Odoo task form opens. This chapter walks through the tabs that control how the task behaves on the Gantt.

## 8.1 Opening the task editor

Click the **task name** in the grid (not on any of the row icons — those have their own actions, see [§4.5](04_toolbar.md#45-per-row-actions-in-the-grid)).

The standard task form opens as a page, or in a window over the Gantt when **Edit mode** is on ([§4.2.6](04_toolbar.md#426-edit-mode)). The familiar Odoo fields (project, assignees, deadline, description, tags, attachments) work as everywhere else in Odoo. Below those, a set of Gantt-specific tabs is added.

![Implementation task form — top fields (Project, Milestone, Assignees, Tags, Done Date, Customer, Deadline) and tab row (Description / Timesheets / Gantt View / Predecessor / Resources / Info / Sub-tasks)](images/08_task_form_overview.png)

## 8.2 The Gantt-related tabs

| Tab | Purpose |
|-----|---------|
| **Gantt View** | All scheduling settings for this task — duration, mode, constraints, milestone flag, custom colour, WBS code |
| **Predecessor** | Tasks this one depends on — type and lag for each link |
| **Resources** | People / resources assigned to this task and how heavily they're loaded |
| **Info** | Read-only messages from the scheduler (conflict warnings, etc.) |

The rest of this chapter walks through each tab.

## 8.3 Schedule mode

The first decision on the Gantt View tab is **Schedule mode**:

- **Auto** — the start and end dates are computed by the auto-scheduler from the task's predecessors, plan duration, constraints, and the project's Working Schedule. The Start / End fields are read-only.
- **Manual** — you pin the start and end dates yourself. The auto-scheduler will not move the task. The Plan Duration field is hidden because the duration is derived from your dates.

Mix freely: one project can have most tasks on Auto and a few key dates pinned Manual (e.g. an external delivery). The scheduler honours the Manual tasks as anchors and schedules everything else around them.

A task the planner has placed keeps its working hours when you switch it to Manual: its people stay busy in the hours the last plan gave it, and the free part of the bar stays free. Time off entered later is taken out of these hours. When you change its dates, its load factor or the schedule its hours no longer fit, and for a Manual task the planner never placed, the people are busy in all the working time of the bar, by their load factor.

A Manual task without dates holds nothing. When all the predecessors of an Auto task are such tasks, the plan places it as if it had none: at the start of the project in a Forward plan.

## 8.4 Duration fields

Three duration values appear on the Gantt View tab:

- **Plan Duration** — how long the task is *planned* to take. Used by the auto-scheduler to compute the end date when in Auto mode.
- **Native Duration** — the *actual* duration computed from start and end dates. In Auto mode, this is what the scheduler decided. In Manual mode, this is end - start.
- **Detail Plan Work** — total *effective work time* across the task (excluding non-working time). Useful when a 5-day task contains a weekend — Plan Duration says 5 days, Detail Plan Work says 24 hours.

All three are duration fields — you can type "2d 4h" or "16h 30m" and the value is normalised. In a duration field, a negative duration is shown with one minus in front of all its parts, and editing a part keeps the value negative and gives back exactly what you typed; read-only text and group sums in lists show the minus too.

## 8.5 Constraints

A constraint locks a task's start or end date in some way. Set the **Constraint type** and **Constraint date** on the Gantt View tab:

| Constraint | Means |
|------------|-------|
| **As soon as possible** (default) | No constraint; the scheduler places the task as early as predecessors allow |
| **As late as possible** | The scheduler keeps the length of the task and places it as late as it can without breaking links or moving the end of the plan; see the note below |
| **Start no earlier than** | The task may not start before the constraint date |
| **Start no later than** | The task may not start after the constraint date |
| **Finish no earlier than** | The task may not finish before the constraint date |
| **Finish no later than** | The task may not finish after the constraint date |
| **Must start on** | The task starts exactly on the constraint date |
| **Must finish on** | The task finishes exactly on the constraint date |

!!! note "Where a task planned as late as possible stands"
    In a Forward plan the task moves towards the end of the plan, or towards the *Ending Date* when you set a later one yourself. Its successors move along, but only as far as they still finish by that end. A successor that does not move holds the task back: it ends before a *Manual* task starts, before a task of another project starts, and by the date of a successor that has *Start no earlier than* or *Must start on*. When the task of another project is linked further down the chain, and moving the task later would break that link or break it by more, the task keeps its early dates.

    Hours for which its resource is already booked are skipped, and the task never starts before its predecessors allow. When booked resources leave no room for its successors, the task may stay at its earliest place. A task without any link stays there too: there is nothing it could be late for.

!!! note "Conflicts between constraints and predecessors"
    A constraint moves a task only as far as its links allow. When the date and a link disagree, the link wins, in Forward and in Backward plans alike, and also when the other task of the link belongs to another project. The task stands where the link puts it, and a date it could not keep then shows as negative float.

    After **Reschedule** a notice names each such task, the constraint and its date, and the link ([§9.5](09_planner_refusals.md#95-the-plan-is-built-but-a-constraint-date-is-not-kept)). The bar and the Info tab ([§8.9](#89-info-tab)) say that the date is not kept.

    Microsoft Project by default lets the constraint win; this planner keeps the link.

    The date is compared with the edge of the bar, not with the end of the work. When a link holds the bar until 18:00, *Finish no later than* 16:00 is not kept, even if the people finish the work at 14:00 ([§8.7](#a-bar-longer-than-its-work)).

!!! note "When the people of the task are busy or away"
    A task whose people are booked or on leave on the constraint date takes the nearest free time on the side of the date the constraint allows: with *Finish no earlier than* it moves later, with *Start no later than* earlier. It stays inside the project: when there is no free time between the start of the project and the date, it takes the first free time after it (in a Backward plan, the last free time before the date). The same holds for work that is simply too long to fit between the edge of the project and the date. A date on the first or the last day of the project counts as inside it, whatever its hour. A date you set on another day outside the project is your own choice, and the task goes there.

    **Reschedule** names each date that was not kept, with the reason ([§9.5](09_planner_refusals.md#95-the-plan-is-built-but-a-constraint-date-is-not-kept)). Two cases are not reported, because the date is kept in substance: a date on a day off of the project moves to the next working time, and a person whose own working day starts later or ends earlier than that of the project works on the day of the date in their own hours.

## 8.6 Other Gantt View options

- **Is Milestone** — marks the task as a milestone: an Auto task without subtasks then takes no time in the plan, and its *Plan Duration* is hidden. See [§7.4](07_right_click.md#74-mark-a-task-as-a-milestone).
- **Task name on gantt** — writes the name of the task on its bar.
- **Custom colour** — tick *Set Color Task* and pick a colour. The bar will use this colour instead of the default project colour.
- **WBS code** — read-only; computed from the task's position in the tree (see [§5.3](05_columns.md#53-wbs-column)).

## 8.7 Predecessors tab

A predecessor is a task this one depends on. Add a row for each link:

- **Predecessor task** — the task we depend on.
- **Type** — the relationship between the predecessor's date and this task's date.
- **Lag quantity** — how much delay (or lead) to add between them.
- **Lag unit** — day / hour / minute, or the elapsed kind of each: elapsed day / elapsed hour / elapsed minute. Day, hour and minute count working time where the task is planned by working time (see below); the elapsed kinds always count clock time.

### Dependency types

| Type | Means | Example |
|------|-------|---------|
| **FS — Finish to Start** | This task starts after the predecessor finishes | "Build" → "Test" |
| **SS — Start to Start** | This task starts at the same time as the predecessor | Two parallel work streams kicking off together |
| **FF — Finish to Finish** | This task finishes at the same time as the predecessor | "Code review" must finish at the same time as "Code freeze" |
| **SF — Start to Finish** | This task finishes when the predecessor starts | Rare; used for hand-offs |

### Links of a task with subtasks

A link to a task with subtasks holds its subtasks at every depth: the ones that have no subtasks of their own wait for it. The task that gathers them has no work of its own, its bar follows them.

| Link | What the plan does |
|------|--------------------|
| **FS** or **SS** to a task with subtasks | Each subtask starts no earlier than the link allows |
| **FS** or **FF** from a task that got subtasks after the link was made | The next task waits for the last subtask |
| **FF** or **SF** to a task with subtasks, **SS** or **SF** from one | These speak of the start or the end of the whole bar. With a single subtask the plan keeps them; with several it moves no subtask, and says when the link is not kept ([§9.6](09_planner_refusals.md#96-the-plan-is-built-but-a-link-of-a-task-with-subtasks-is-not-kept)) |

A new link can lead **to** a task with subtasks, not **from** it: choose the subtask the next task really waits for. A link between a task and the parent it belongs to cannot be kept, because the task would wait for itself: the plan is built without it and names it.

### Links between people on different shifts

An **FF** or **SF** link asks a task to end no earlier than a certain moment, and its people may be off shift then. The work is done in their last shift before that moment, and the bar reaches the moment itself. After a predecessor that ends on Friday at 18:00, a 6-hour **FF** task of a person on a 06:00–14:00 shift is worked on Friday from 08:00 to 14:00, and its bar ends at 18:00. The task behind it starts after 18:00, never while the predecessor is still at work. When the predecessor ends later, this task never starts earlier.

![A task of a person on a 06:00–14:00 shift linked FF to a predecessor that ends at 18:00: the work is dark, the light tail reaches 18:00](images/08_link_between_shifts.png)

Time in which nobody works is not a gap. When neither the predecessor nor this task works between the end of the shift and the moment of the link, the bar ends with the shift: with one schedule for everyone, a link that asks for Monday 08:00 is met by Friday 16:00.

A Backward plan does the same from the other side with **SS** and **SF** links, which hold the start of the task: the bar starts at the moment of the link, and the work starts with the next shift.

### A bar longer than its work

So a bar can be longer than its work: the people finished their shift, are on leave, have a public holiday, are busy with another task or work part of the time (**Load factor** below `1.0`). All the work is done before the moment the link asks for, and the last part of the bar has no work in it. With **Detail Plan** on, the darker parts of the bar on the timeline show when the work is done. With it off, the bar is one colour and nothing shows where the work ends.

With **Detail Plan** on, the Resource Load panel leaves the part without work empty ([§6.3](06_settings.md#63-resource-load-panel)); with it off, the panel draws the whole bar, so there the person looks busy until its end. The PDF report draws it in one colour, too. In an XML file for MS Project the *Finish* of the task is the end of the bar, and its *Duration* is the work.

For example, the predecessor ends on Wednesday at 16:00 and the person of the **FF** task is on leave from Monday to Friday. The work is done on the Friday before, and the bar reaches Wednesday 16:00. If the task must not be finished that early, use an **FS** link.

### Links that hold by the clock

Three links count every hour, nights and weekends included: a link with an *elapsed* lag, a link with a task of another project, and, in a Backward plan, a link to a *Manual* task, because its dates are yours. In a Forward plan the same goes for a link from an **As Late As Possible** task to a *Manual* one.

When such a link asks a task to end at a moment when nobody is on shift, the task ends one minute into the next shift: at 08:01 when the shift starts at 08:00. That minute is on purpose. An end at 08:00 is the same working moment as the end of the shift before, so all the work would be done before the wait is over. In a Backward plan it goes the other way: the task starts one minute before the end of the last shift, for example at 13:59.

The rest of the work stays before that minute. After a task of another project that ends on Friday at 16:00, a 40-hour **FF** task of a person on a 06:00–14:00 shift runs from Monday 06:01 to the next Monday 06:01.

A milestone has no work and needs no shift: it stands exactly at the moment of the link, at night or on a weekend too. Two elapsed days after Thursday 16:00 it stands on Saturday at 16:00, and the task behind it starts on Monday.

### Links with a task of another project

The other task keeps its dates, and the link holds by the clock, as described above. The plan moves only the tasks of the project it builds. When the link leads **from** another project, the task of this project waits for it, or the plan is refused ([§9.1](09_planner_refusals.md#91-before-planning-starts)). When the link leads **to** another project (in a Backward plan, **from** it) and the dates do not fit, the plan is built and a yellow notice says so ([§9.4](09_planner_refusals.md#a-link-to-a-task-outside-the-project)).

### Links with an archived task

An archived task is not part of the plan. Its links hold nothing: the tasks after it are planned as if the link were not there. When an Auto task that waited for it now stands earlier than the link allows, **Reschedule** says so in a notice ([§9.7](09_planner_refusals.md#97-the-plan-is-built-but-a-link-with-an-archived-task-is-not-kept)). The link itself stays and works again when you unarchive the task and click **Reschedule**. The people of an archived task are free for other tasks after the next **Reschedule** of its project.

### Links with a cancelled task

A cancelled task is not part of the plan, so its links hold nothing, as with an archived one: the tasks after it do not wait for the tasks before it through it. See [§4.5.2](04_toolbar.md#done-cancelled-and-template-tasks).

### Lag

The lag quantity can be **negative** to express **lead time**: with FS and lag = -2 days, this task can start two days **before** the predecessor finishes (overlap).

Where a task is planned by working time (its project uses a schedule or it has resources, and the schedule has working hours), a lag of 2 days waits two working days and a lag of -2 days goes back two working days, weekends skipped; a day is the hours per day of the project's schedule. The wait is counted in the working time of the successor, the task the link leads to, in a Forward and in a Backward plan alike. An Auto task keeps its duration and lies in working time; a Manual task keeps the dates you gave it, weekend or not. An *elapsed* lag of 2 days is 48 clock hours, weekend included. Where a task is not planned by working time, including a task whose resource has a schedule without hours, every lag is clock time and a day is 24 hours.

![A lag of 2 days counts 16 working hours and skips the weekend, while an elapsed lag of 2 days counts 48 clock hours straight through it](images/08_lag_calendar.png)

A percent lag in an imported MS Project file is turned into a lag in time: the given share of the predecessor's Duration in the file. If the file gives no Duration for the predecessor, the link is kept with a zero lag and the import result names it.

![Predecessors tab on Implementation task: Schema review as Parent Task, type Finish to Start (FS), lag 0 day](images/08_predecessors_tab.png)

## 8.8 Resources tab

The Resources tab assigns people (or generic resources) to the task:

- **Resource** — the resource record. Each resource carries its own working calendar.
- **Load factor** — how much of the resource's capacity this task takes. `1.0` = full-time, `0.5` = half-time, `0.25` = quarter-time. Values above `1.0` are valid. The share must be greater than zero; an assignment saved with `0` by an older version is named by Reschedule — its refusal says which task and which resource hold it. A share below `1.0` is taken from the hours the resource works that day, after its time off: for a resource working 08:00-16:00 with a share of `0.5`, an Auto task takes 2 hours on a day with an afternoon leave and on a day with a morning leave alike. A share above `1.0` does not lengthen the working day: an Auto task stays inside the resource's working hours, and the hours that would run past the end of the shift carry over to the following working windows — after a reschedule such a task can end later than its duration alone suggests.
- **Resource type** — the kind of resource (user, equipment, etc., from standard Odoo resources).
- **Load control** — how the auto-scheduler treats this assignment:
    - **No** — this assignment holds nobody and waits for nobody. The planner places the task without looking at the other tasks of the resource, and no other task, in this project or another, waits for its hours. The resource may work on both at once. Leaves of its schedule and of the resource still count.
    - **In project** — when it places this task, the planner keeps clear of the other tasks of the resource in the same project.
    - **Everywhere** — when it places this task, the planner keeps clear of the other tasks of the resource in any project.

    The hours of a task set to **In project** or **Everywhere** are taken: tasks that look at them, as listed above, are planned around them. Another project sees these hours only when **Detail Plan** is on for the project of the task or for the task itself. A change of Load control reaches another project at its next **Reschedule**. On the Resource Task Link Gantt a project user sees the hours of tasks they cannot open as grey days on the person's row; grey hours can also come from a project the planner does not keep clear of, because **Detail Plan** is off there. On Odoo 18 and 19, for a person without **Working Time** the grey days show the hours by the clock, 24 h for a full day, as the planner places such a person's tasks.

    For the tasks the planner places, the check holds whichever way a link pulls a task into place, finish-to-finish links included.

When multiple resources are assigned, the auto-scheduler honours each resource's own working calendar — a day-shift and a night-shift resource on the same task can together cover 16 hours per calendar day.

![Resources tab on Implementation task: Anna and Carl with Load Factor 1.00, Type Human, Load Control Everywhere](images/08_resources_tab.png)

## 8.9 Info tab

A read-only list of messages produced by the scheduler about this task. Examples:

- A constraint date the plan did not keep, for example *⚠ Must Start On 12/01/2026 not kept* (see [§8.5](#85-constraints)). The same words stand to the right of the bar. Dates in this text and in the critical path labels are shown in your own timezone and language.
- A scheduling failure for this task that you should look into.

The Info tab is the easiest way to find out **why** the scheduler did what it did.

## 8.10 Saving and applying changes

After saving the form, the task changes are persisted but the **project schedule is not yet recomputed**. The task row in the grid will show the reschedule-pending indicator (red exclamation, [§4.5.5](04_toolbar.md#455-reschedule-pending-indicator)).

Click the **refresh arrow** on the project row ([§4.5.2](04_toolbar.md#452-reschedule)) to apply the new schedule across the project. The indicator clears and the timeline updates.
