# 6. Display and scheduling settings

This chapter explains the settings that change what the Gantt shows and how it schedules tasks.

## 6.1 Where settings live

There are four places where Gantt-related settings live:

| Setting type | Where | Examples |
|--------------|-------|----------|
| **Quick view toggles** | Options panel in the toolbar — see [§4.2](04_toolbar.md#42-options-panel) | Show/hide WBS, Show/hide resource load, Edit mode |
| **Per-task scheduling** | Task form — *Gantt View* tab — see [Chapter 8](08_task_editor.md) | Schedule mode (auto/manual), constraints, plan duration, milestone, colour. Links and people have tabs of their own, *Predecessor* and *Resources* |
| **Per-project** | Project form — *Gantt View* tab | Direction of planning, start or end date, Working Time, defaults for new tasks, critical path |
| **Working time** | Odoo standard: **Employees → Configuration → Working Schedules** | Working hours, weekends, holidays |

The rest of this chapter walks through the display-side settings that are not covered elsewhere.

## 6.2 Critical path

The critical path is the chain of tasks that, if delayed, will delay the entire project. Native Gantt highlights the critical path automatically when the schedule is computed.

- The bars of the tasks on the critical path have a red outline. Their own colour does not change.
- An arrow is red when both tasks it links are on the path.

The **Critical Path Shows** switch in the *Critical Path* group of the project form turns this highlight off for the project's tasks and arrows; the critical path itself is still computed.

A task without subtasks is critical when its float, measured at its start or at its finish, is zero or negative: delaying it delays the project end. A task with float is not critical, however long it is. Tasks that have subtasks are not marked.

Float is how far a task can move without delaying any of its successors or the project end. To see it on the chart, turn on **Critical Path Detail** next to *Critical Path Shows* (it is off by default) and click **Reschedule**: labels with the float and the early and late start appear around the critical bars. The label shows the smaller of the float at its start and the float at its finish. For a Manual task it is counted from the dates you pinned: the whole window moves, whatever its Plan Duration or resource load.

The critical path is recomputed every time you click the **refresh arrow** (Reschedule, [§4.5.2](04_toolbar.md#452-reschedule)) on a project row.

The *Critical Path Analysis* block of the project form carries the result: **Critical Tasks** counts the tasks of the path, **Duration** is the working time of its longest chain — the lags between tasks are not counted — and the text below names that chain task by task, in order. A project whose critical tasks run in several parallel branches shows the length of one branch, never the sum of all of them.

If the plan is built but the critical path cannot be computed, a warning titled *Critical path not computed* appears. The dates of the plan are kept, but the critical marks of the earlier plan are cleared instead of being shown as current, and the *Critical Path Analysis* block of the project form reads *Critical path not computed*. Plan again; if it repeats, ask the administrator to check the server log.

![Native Gantt Demo project after Reschedule: the bar of Schema review has a red outline because the task is critical; the red "critical path" tag was added to the picture](images/06_critical_path.png)

## 6.3 Resource load panel

Toggle the resource load panel from the Options panel — see [§4.2.5](04_toolbar.md#425-resource-load-panel).

When on, a panel appears at the bottom of the Gantt with one row per resource. Each row shows the resource's tasks as bars on the timeline; the bars take the same colours as on the timeline. Bars that overlap in time stack into separate tiers within the row.

What a bar covers depends on **Detail Plan** (of the project or of the task):

- **On**, after planning: the bars show when the resource works on the task. A free day, a weekend, time off or a free shift leaves a gap, so one task can be drawn as several bars; nights and lunch breaks do not break a bar. Each person of a task sees their own days.
- **Off**: one bar from the start of the task to its end.

A bar also covers the whole task for a **Manual** task, for a resource assigned after the last planning, and when the dates of the task no longer fit the saved detail plan. The panel shows the last planning: time off entered afterwards appears after the next **Reschedule**.

Hover the name of a resource to see how many tasks it is assigned to in this Gantt. Hover a bar to see the task, the resource, and the first and last day of the task. The bars and the days are in your time zone, so a bar of the panel stands under the bar of the same task on the timeline, and the days are written in the date format of your language.

![Resource Load panel with Detail Plan off — one row per resource: Anna and Boris each hold a single tier, while Carl's Implementation and Code review overlap in dates and stack into two tiers](images/06_resource_load.png)

## 6.4 Schedule mode per task

Each task has a **Schedule mode** setting on the form's *Gantt View* tab:

- **Auto** — the task's start and end dates are computed by the auto-scheduler, based on its predecessors, duration, and any constraints set.
- **Manual** — the user pins start/end manually; the auto-scheduler will not move the task.

When you change a task's mode or its scheduling-related fields (duration, constraints, predecessors), the project becomes "out of date" and the reschedule-pending indicator appears (see [§4.5.5](04_toolbar.md#455-reschedule-pending-indicator)). Click the refresh arrow on the project to apply the new schedule.

Detailed coverage of schedule mode, constraints, and predecessors is in [Chapter 8 — Task editor](08_task_editor.md).

## 6.5 Working time and calendars

Native Gantt plans by Odoo's standard **Working Schedules**.

- Configure schedules under **Employees → Configuration → Working Schedules**. Standard Odoo: define working days, working hours, and time off.
- Attach a schedule to a project on the *Gantt View* tab of the project form: tick **Use Calendar** and choose the schedule in **Working Time**.
- The auto-scheduler honours the schedule: tasks are not placed into non-working days, and a Plan Duration is counted in working hours: 24 hours take three days of a schedule with 8 hours a day.

Resources (assignees) can have their own personal Working Schedule. When set, the auto-scheduler uses the resource's schedule rather than the project's.

- **Timezone of a resource.** The hours of a resource's schedule are read in the resource's own timezone, as Odoo reads them: a schedule of 09:00-17:00 gives a resource in New York different moments than one in Brussels, and the hours follow the resource's daylight saving changes. A resource without a timezone is read in the project's timezone, and so is a task with no resources, which uses the hours of the project's schedule.
- **Timezone of the project.** The hours of the project's schedule are read in the project's timezone; if the project has none, in the timezone of the schedule, then of the project's company, and in UTC only when none of them is set. They never depend on who plans.
- **Time off.** For the tasks the planner places, a leave of the schedule or of the resource is cut out of the working hours, whatever the Load control setting, also when the leave starts or ends in an hour that a clock change repeats. A Manual task keeps its dates, leave or not, and on a day the resource is on leave it holds none of that resource's hours. Company holidays and the way to set them are in [§6.5.3](#653-company-holidays-and-time-off).
- **Lag on a calendar.** A task is planned by working time when its project uses a schedule or the task has resources, and the schedule has working hours. For such a link a lag in days, hours or minutes counts the working time of the successor, the task the link leads to (the schedules of its resources, the project's when it has none): with an 8-hour project schedule a lag of 2 days is 16 working hours and weekends are skipped. A Backward plan counts the same pause back from the successor, so a plan from the deadline keeps the pause a plan from the start would. The *elapsed* kinds (elapsed day, hour, minute) count clock time, nights and weekends included. A lag on a task that is not planned by working time, including one whose resource has a schedule without hours, is clock time, and a day is 24 hours. See [§8.7](08_task_editor.md#87-predecessors-tab).
- **Flexible hours.** A schedule set to *flexible hours* asks for a number of hours instead of daily start and end times; Native plans its resources by the working intervals Odoo computes for it, and its week counts from Monday. See [§6.5.4](#654-flexible-hours).

## 6.5.1 Project dates

The project form has a *Planned Date* pair (start and end). After planning, Native keeps the pair whole, and the end follows the plan when Native set it:

- **An end Native set** follows the plan: an empty end, the default of one day after the start, or the end written by the last planning. It moves to the end of the plan — for a Forward plan the latest end among the tasks, manual tasks included, so it grows and shrinks with the plan; for a Backward plan the latest of the project's end date and the ends of its tasks. The project's *Ending Date* carries the same rule: an end the plan itself wrote — or the one-day default of a new project — is rewritten at every planning, so the project bar in the Gantt and the exported FinishDate show where the plan really ends; an end you set yourself is never rewritten, and repeated Reschedules leave every date alone. An end set back to the very value the plan last wrote counts as the plan's again: an echo of the form cannot be told from a person re-entering the same date, and the plan sees only the value. To keep an end as yours, set a different one. With a Backward plan the start of the pair is also set by Native: the earliest start among the tasks.
- **An end you set yourself** stays where you put it, so an overrun of the plan stays visible.
- **Giving the end back to the plan.** On the project form, *Gantt View* tab, click **Planned end follows the plan**. If the project has a start date and something to follow, the end moves to the end of the plan at once and follows it again at every planning, until you set another end. If the project has nothing to follow yet, such as no tasks, the end stays and follows the plan from the next planning on. A project without a start date is left as it is.

![The Gantt View tab of a project form: the Planned Date pair at the top, the New Task Starts and Ends row under Default for Task, and the Planned end follows the plan button under the scheduling settings](images/06_planned_end_button.png)

The planner starts from an *anchor* date: the project's start date for a Forward plan, its end date for a Backward plan. Dates it cannot work with are refused when you enter them, and a plan whose stored dates are outside the range is refused too, with one exception — the end a Forward plan wrote itself (below):

- The anchor must lie between 01.01.1970 and 3650 days (about ten years) from today.
- An *Ending Date* you set yourself is held to that range too: an end outside it refuses the plan, naming the field and the date. The end a Forward plan writes is its own output: the plan places the tasks first and records where they end, even past the range, and the next plan reads that end without refusing — it replaces it at the next Reschedule, like any other end the plan owns.
- A constraint date (for constraint types that use one) and the dates of a Manual task must lie within 3650 days either side of the anchor. A project without an anchor measures from today.
- The start and the end of any task, an Auto one too, are refused before 1960 and more than twenty years from today, whether you type them, import them or send them from another program. The planner itself may place a task of a long chain further, and such a task can still be edited.

The message names the field, the value and the allowed range.

### Copying a project

**Duplicate** in the actions menu of a project gives you the same plan from another start: the copy starts today. On Odoo 19 and 20 a project created from a project template is copied the same way and starts on the day you choose in the wizard.

| In the copy | What you get |
|---|---|
| Links between tasks | The same, with their type and lag. A link from a task of another project is not copied |
| Resources | The same people, with their load factor and *Load control* |
| Order of the rows | As in the source |
| Dates of tasks, constraint dates | Moved by as many days as the start of the project moved. The hour stays the same on the clock of the project, also when the clocks change in between |
| *Ending Date* | Moved the same way when you set it yourself, and always in a **Backward** project. Otherwise the plan of the copy writes its own |
| Done tasks | Open again |

Press **Reschedule** in the copy to plan it. To start it on another day, change the start of the project first, then check the constraint dates and the *Manual* tasks: changing the start does not move them. When the copy starts on another day of the week than the source, a *Manual* task may land on a weekend.

A constraint date, or the dates of a *Manual* task, more than ten years away from the start of the copy (from its end in a **Backward** project) stay behind: the task is copied without them.

The people of the copy are booked by it like by any other project: other projects see their hours after the copy is planned.

**Duplicate** of a single task or of a task with subtasks keeps its dates and stands beside the source. It waits for the same tasks as the source; nothing waits for the copy. On Odoo 19 and 20 a task created from a task template starts anew instead of standing on the dates of the template.

## 6.5.2 Resource assignments list

**Project → Resource → Resource Task Link** lists every assignment of a resource to a task, with the resource, its calendar, the task, the start, the end and the duration. It opens as a list, a form or a Gantt grouped by resource, and shows the assignments of active tasks by default. Any user who can work in the Project app can open it.

![The Resource menu of the Project app with its single entry, Resource Task Link](images/06_resource_menu.png)

![The Resource Task Link list: one row per assignment with resource, calendar, task, start, end and duration](images/06_resource_task_link.png)

On the Gantt of this screen each row is a person with the tasks you can open. The hours the person is booked in tasks you cannot open show as grey days on the same row, with the number of hours in the tooltip; no task and no project is named. A project administrator sees those tasks by name and has no grey days. What the hours count is told in [§8.8](08_task_editor.md#88-resources-tab).

![The Gantt of Resource Task Link for a project user: the person has one open task as a bar, and grey days with the hours booked in tasks the user cannot open](images/06_busy_days.png)

## 6.5.3 Company holidays and time off

The planner leaves out the days that Odoo records as time off: a holiday of the company and the time off of a person. A task does not run through such a day, and the tasks that follow it move later.

### Set a holiday

1. Open **Time Off → Configuration → Public Holidays**. You need the Time Off administrator rights. On Odoo 20 the menu is named **Company Holidays**, and its list carries a **Load Public Holidays** button that imports a whole year of public holidays from the bundled country data.
2. Click **New** and fill the row: **Name**, **Start Date** and **End Date** to cover the working day. Leave **Working Hours** empty for a holiday of the whole company, or choose a working schedule to limit the holiday to it.
3. Save the row, open the project in Native Gantt and click **Reschedule** on its row ([§4.5.2](04_toolbar.md#452-reschedule)). A holiday is read when the plan is built, so the bars stay where they were until you reschedule.

![The Public Holidays list with the Company day row: start and end date and the Working Hours column filled with Standard 40 hours/week](images/06_public_holidays_list.png)

!!! note "Whose holiday it is"
    A holiday with **Working Hours** empty applies to every working schedule of its **Company**, and the planner takes it for the tasks of the projects and of the resources of that company only. A holiday of another company does not move your tasks. A record of the *Worked Time* type is working time, not a day off, and the planner does not cut it out.

### What the plan does with it

The example is a project of three Auto tasks on the Standard 40 hours/week schedule. *Move the furniture* takes 24 working hours and starts on Wednesday 17 March 2027. The holiday is Thursday 18 March.

![The Gantt of the Office Move project before Reschedule: Move the furniture runs from Wednesday to Friday, Set up the new office on Monday and Tuesday after it](images/06_holiday_plan_before.png)

After **Reschedule**, Thursday is skipped: *Move the furniture* works on Wednesday, Friday and Monday, and *Set up the new office* starts after it. The Gantt does not mark the holiday; the bar of the task goes over it.

![The same Gantt after Reschedule: Move the furniture runs from Wednesday 17 to Monday 22 March, Set up the new office follows on Tuesday 23](images/06_holiday_plan_after.png)

| Holiday or time off | Result of the plan |
|---|---|
| A whole day, with **Working Hours** empty or with the schedule of the project | The day is skipped. A task of 40 working hours still gets 40 working hours and ends later. |
| Two days in a row | Both days are skipped. |
| Part of a day | Only those hours are taken out of the working time of the day. |
| A holiday on another schedule than the one the task works by | Not used for that task. A resource with its own schedule needs the holiday on that schedule, or with **Working Hours** empty. |
| Time off of a resource, recorded on the schedule of that resource | The tasks of that resource skip it; the tasks of other resources do not. |
| **Working Hours** empty, the holiday of another company | Not used. A holiday without a schedule belongs to its company only. |
| Time off of a resource with **Working Hours** empty | The tasks of that resource skip it. |
| A Manual task | Keeps its dates, holiday or not. |

### How the planner reads the schedule

The planner reads the work detail lines of a schedule as a weekly pattern: a line without dates repeats with the same hours on the same weekdays, every week. Two things about the pattern are worth knowing before you plan.

- **Two weeks at once.** On Odoo 18 and 19 a schedule can be set to *Calendar in 2 weeks mode*, with work detail lines marked *First* or *Second* week; Odoo alternates the two, and Native plans both weeks alike.
- **A span on a line.** On Odoo 18 a work detail line may carry *Starting Date* and *End Date*; the planner counts the hours of such a line only inside the span. On Odoo 19 the lines carry no dates at all. On Odoo 20 a dated line lives in a schedule of type *Variable* — Odoo keeps one kind of line per schedule, and a *Fixed* schedule holds none — and Native places work only on the dates those lines work on, whether they stand once or repeat.

## 6.5.4 Flexible hours

A schedule of flexible hours sets no fixed daily start and end: the employee works the hours the schedule asks for, spread over the days. Such a schedule carries hour targets instead of work detail lines — with flexibility on, the daily lines play no part — and Native places the tasks of its resources by the working intervals Odoo computes for it. Odoo 18, 19 and 20 behave alike; only the screen where you turn it on differs.

### Set it up

1. Open **Employees → Configuration → Working Schedules** and open a schedule, or click **New**. Where flexibility lives differs by version:

| Version | Turn it on with | Then set |
|---|---|---|
| Odoo 18 | the **Flexible Hours** checkbox | **Hours per Week**, the weekly target, and **Average Hour per Day**, the most one day may carry |
| Odoo 19 | the **Schedule Type** switch — choose **Flexible** | **Avg … hours/day** and **Total … hours/week** |
| Odoo 20 | the **Calendar Type** choice — select **Undefined** | **Hours per Week** and **Average Hour per Day** |

2. Save the schedule, open the employee's record and pick it in the **Schedule** section. Tasks of that employee are then planned by this schedule rather than by the project's.

![The Working Schedule form with flexible hours on: the Flexible Hours checkbox ticked, Hours per Week set to 40:00 and Average Hour per Day to 08:00, and no Working Hours page left](images/06_flexible_schedule_form.png)

### What the plan does with it

The weekly target is the amount of work the schedule commits to, and the daily cap the most it gives in one day: an employee of 40 hours a week under an 8-hour cap works five weekday windows of eight hours each, and the weekend stays free. The detail rows of the plan show the days and hours each task works in.

| Situation | Result of the plan |
|---|---|
| An Auto task of the employee | Takes the working windows Odoo gives the schedule, in order, from the Monday of the anchor week ([§6.5.1](#651-project-dates)); hours outside them stay free |
| The week itself | Counts from Monday, in the timezone the resource's hours are read in (§6.5 above) — the employee's, or the project's when the employee has none |
| A Manual task | Keeps its dates, flexible or not |
| Work detail lines of the schedule | None take part: the plan runs by the hour targets |
| A fixed schedule, the project's included | Unchanged: flexibility belongs to the schedule it is turned on for |
| On Odoo 20, a flexible schedule with no hour target | Odoo counts the resource as available around the clock, and so does the plan: a task runs through nights at 24 hours a day. Set **Average Hour per Day** and **Hours per Week** to plan by working days |
| On Odoo 18 and 19, a flexible schedule with no weekly target | The person is available around the clock: a task runs through nights at 24 hours a day, and time off is taken out. Set **Hours per Week** (Odoo 18) or **Total … hours/week** (Odoo 19) to plan by working days |

![The Gantt of Online Store Relaunch after Reschedule: Upload product catalog works Monday 4 and Tuesday 5 January in two eight-hour windows, Design storefront Wednesday 6, both named with their resource Maya Fischer; Design storefront carries the red ring of the critical path because the end of the plan follows it; the Planning Complete toast confirms the run](images/06_flexible_gantt_after.png)

The ring around Design storefront is the mark of the critical path ([§6.2](#62-critical-path)): it is the last task of the plan, and the end of a Forward plan follows the end of its tasks.

## 6.6 Visual time markers

Several visual elements appear automatically in the timeline based on task data — no toggle needed, but worth knowing what triggers each:

| Marker | Appears when | Looks like |
|--------|--------------|-----------|
| **Today** | Current date is within the visible time range | The column of today is highlighted, red in the header and yellow below it |
| **Deadline marker** | The task has a *Deadline* and no *Done Date* | Vertical slider at the deadline, joined to the bar by a strip: green when the deadline is after the end of the task, red when it is before. Drag the slider to change the deadline |
| **Done mark** | The task has a *Done Date* | Green check mark at that date |
| **Ghost bar** | The task has time-sheet entries (real worked hours from Timesheets) | Small marks at the bottom of the row, one per timesheet entry, joined by a dotted line. A mark is as long as the hours of the entry |
| **Summary bar** | The task has subtasks | Bracket-style bar wrapping the children's date range |

The number at the deadline marker counts the days between today and the deadline: **+** days are left, **-** days have passed. It does not tell how late the task ends. The number at the done mark compares the Done Date with the deadline: **+** the task was done before it, **-** after it.

The Ghost bar is the link between **planned** (the regular bar) and **actual** (Timesheets). It's useful when reviewing how a project is going against the plan.

![Full Gantt with four numbered callouts: 1 Today (yellow column), 2 Deadline marker (vertical slider), 3 Done marker (green check-circle), 4 Summary bar (parent rolling its children)](images/06_visual_markers.png)

| # | Marker | What it means |
|---|--------|---------------|
| 1 | Today | Highlighted column at the current date |
| 2 | Deadline marker | Vertical slider at the deadline of the task |
| 3 | Done mark | Check mark at the Done Date of the task |
| 4 | Summary bar | Bracket-style bar wrapping a parent's children span |

**Ghost bar** is not shown — it appears only when the task has timesheet entries. Log some hours on a task to see them next to the plan.

## 6.7 Display modes — recap

Two display toggles cover most "what's visible" questions; both are documented in earlier chapters:

- **Three-mode column display** (Show all / Duration only / Hide all) — see [§5.2](05_columns.md#52-column-display-modes).
- **Expand / collapse rows** (per branch, persistent between sessions) — see [§4.6](04_toolbar.md#46-expand-and-collapse).

Together with the edge of the grid ([§5.6](05_columns.md#56-resizing-the-grid-panel)) they give more room to the list while you plan and to the timeline while you present.
