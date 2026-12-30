# 10. Saving a project to a file and loading it

With `project_native_exchange` installed you can save a project to a file in one of two formats:

| Format | What it is for | Can it be loaded back? |
|---|---|---|
| **MS Project (XML)** | to keep a copy of a plan, to start a similar project from it, or to bring in a plan made in Microsoft Project | yes, as a new project |
| **Excel (XLSX)** | to show the plan to someone who has no Odoo, to print it or to work with it as a table | no |

The XML file is written in the XML format of Microsoft Project. We test saving from Odoo and loading back into Odoo; how Microsoft Project itself opens a saved file is not part of our tests.

## 10.1 The Exchange menu

Both actions are in the **Project** app, in the **Exchange** menu: **Save xml / Excel** and **Load xml**.

![The Exchange menu of the Project app with its two entries, Save xml / Excel and Load xml](images/10_exchange_menu.png)

| To | You need |
|---|---|
| Save a project | the right **Allow Save**, access to the Project app, and access to the project itself |
| Load a file | the right **Allow Load**, and to be an **Administrator** of the Project app, because loading creates a project |

You see only the entries you have the right for. **Allow Save** covers both formats. The right is asked at every save and every load, not only in the menu. Where these rights are given: [§2.6](02_installing.md#26-rights-to-save-and-to-load-a-project).

## 10.2 Save a project

1. Open **Exchange → Save xml / Excel**.
2. Choose the **Project** and the **Format**. The file name is filled in from the name of the project and the current time; you can change it.
3. Click **Generate export file**, then click the name of the file next to **File** to download it.

![The Save window after Generate export file: the project, the Excel format, the file name and the link that downloads the file](images/10_save_form.png)

When you choose another project or format, the link goes away: click **Generate export file** again.

The file holds the tasks you can read, in the order and at the levels of the project's Gantt. Done and cancelled tasks are included, whatever filter is on. Archived tasks are not.

### When you see only part of a project

- **Some tasks are hidden from you.** The file holds only the tasks you can read. A subtask whose parent is hidden from you moves up a level, as on your Gantt, and a link to a hidden task is left out. The window does not say that tasks are missing. An Excel file says so on its *Read me* sheet, with the line *Not all tasks*; an XML file does not. For a complete copy ask someone who sees the whole project to save it.
- **The project is not in the list.** The list offers only the projects you have access to. Being assigned to a task is not enough: you can work on your task in a project that is open to invited people only, and still not find that project here. Ask its manager to invite you to the project.

## 10.3 The Excel file

The *Plan* sheet is the plan as a table: one row for each task, in the order of the Gantt. Subtasks are indented under their parent and can be folded with the outline buttons at the left edge. The headings and the task names stay in place when you scroll, and every column has a filter.

![The first columns of the Plan sheet: tasks in the order of the Gantt with their dates, duration, constraints, links and resources](images/10_excel_plan.png)

| Columns | What is in them |
|---|---|
| *No.* | the number of the row in this file; *Predecessors* refers to it |
| *WBS*, *Level*, *Task* | the place in the tree and the name. The WBS number is the one the Gantt shows |
| *Mode* | *Auto* or *Manual* |
| *Start*, *Finish* | in the time zone of the project, whoever saves the file |
| *Duration, h* and *Duration, d* | the plan duration in hours, and the same in days. A day has as many hours as a day of the project's working schedule, or 24 when the project has none |
| *Constraint*, *Constraint date* | see [§8.5](08_task_editor.md#85-constraints) |
| *Predecessors* | the tasks this one waits for: *3FS* is the task in row No. 3, linked Finish to Start; *5SS+4h* adds a lag of four hours. The units are *m*, *h*, *d*, and *em*, *eh*, *ed* for an elapsed lag |
| *Resources* | each resource with its load factor in percent: *Marc Demo 50%* |
| *Assignees* | the people assigned to the task in Odoo |
| *Milestone*, *Critical path* | *Yes* or *No* |
| *Deadline*, *Status*, *Stage*, *Tags* | as on the task |
| *Description* | the text only, without formatting, pictures and links |
| *ID* | the number of the task in Odoo |

An Excel cell holds up to 32,767 characters. A longer text in any column, most likely a very long description, is cut there without a message; the whole text stays in Odoo.

Grey cells hold what Odoo counts by itself, such as the dates of an Auto task. The words in the file are always in English. The *Read me* sheet repeats the time zone, the hours in a day and how links are written.

**The file is a copy.** A change you make in it does not reach Odoo, and *Load xml* does not read it.

Not in the file: the bars of the timeline and their colours, attachments, messages, timesheets, archived tasks, links to tasks that are not in the file, and the *Load Control* of a resource.

## 10.4 Load a file

1. Open **Exchange → Load xml** and choose the file under **XML File**. Only XML can be loaded: if you have an *.mpp* file, open it in Microsoft Project and save it with **File → Save As → XML**.
2. If you want to check the file first, click **Parse File**. The *Project* tab then shows the name, the direction of planning and the dates that were read. Nothing is created yet.
3. Click **Import**. The new project appears as a link next to **Project**; click it to open the project.

![The Load xml window after Import: two messages about the file, and the link to the new project](images/10_load_result.png)

**Loading always creates a new project.** It never changes an existing one, not even the project the file was saved from. The new project gets the name from the file with the date and time added. Each click on **Import** creates one more project, so click it once.

Messages next to **Errors** do not mean that the loading failed: the project is created, and each line names something that was not taken from the file as it was:

| Message | What to do |
|---|---|
| *Tasks started but not finished in the file: 2. They are loaded as open; mark the finished part of the work in Odoo.* | See [§10.6](#106-done-started-and-cancelled-tasks) |
| *Link from task 2 to task 5: task 2 is a summary task, and a link from a summary task cannot be made; the link is skipped.* | Link the next task to the subtask it really waits for ([§8.7](08_task_editor.md#links-of-a-task-with-subtasks)). The numbers are the task IDs in the file (*UID*), not row numbers |
| *… a percent lag needs the Duration of task …, which the file does not give; the link is kept with a zero lag.* | Set the lag of that link by hand |

When a value in the file cannot be read, for example *N/A* in *PercentComplete*, nothing is loaded and no project is created. The message names the field, the task and the value: *The file was not loaded: PercentComplete of the task "Fence" (UID 5) is "N/A", and this value cannot be read.* Correct the task in the program the file comes from, save the file and load it again.

A lag given in percent becomes a lag in time; how it is counted is described in [§8.7, Lag](08_task_editor.md#lag).

## 10.5 What an XML file carries over

| Carried over | Not carried over |
|---|---|
| Name, order and level of each task | Assignees, resources and their load factor |
| Start, end, plan duration, schedule mode | Description, deadline, attachments, messages |
| Constraint type and date | Timesheets |
| Milestones | Archived tasks |
| Links between the tasks of the project, with type and lag | Links to tasks of other projects |
| Stage, tags, colour of the bar | Visibility of the project |
| Start and end of the project, direction of planning, time zone | |

Stages, tags, colours and the name of the time zone are additions of Native Gantt to the format. A file saved by Microsoft Project does not have them.

After loading, check these:

- **People.** The *Resources* tab of every task is empty, and Odoo assigns every task to you, because you created it. Choose the assignees and add the resources before you click **Reschedule**: without resources the plan does not know that two tasks need the same person, and may place them side by side.
- **Visibility.** The new project is open to all internal users, even when the original was open to invited people only. If the plan is confidential, change *Visibility* in the project settings right after loading.
- **Hours.** 08:00 in the file is 08:00 in the plan. A file from Microsoft Project names no time zone, so its hours are read in the time zone of the new project, which is yours; when your user has none, that of the working schedule, or on Odoo 20 that of the company. A file saved from Odoo names the time zone of its project, and the new project gets it: a plan saved in Riga and loaded in New York keeps its moments and its time zone.

!!! warning "Update both sides"
    When you move plans between two Odoo databases, update `project_native_exchange` in both. An older version reads the hours of a new file as UTC and shifts the tasks by the time zone. A file saved by an older version still loads at its right hours.

## 10.6 Done, started and cancelled tasks

This section is about XML files. In an Excel file the *Status* column holds the status itself.

| In Odoo | In the file | After loading |
|---|---|---|
| **Done** | 100 % complete | Done, on its dates |
| **Cancelled** | not active | Cancelled, on its dates |
| Any open status | 0 % complete | Open |
| — | started, 1–99 % complete | Open; the percentage is not kept |

Done and cancelled tasks stay on their dates at the next **Reschedule** ([§4.5.2](04_toolbar.md#done-cancelled-and-template-tasks)).

**Started tasks.** Native Gantt keeps no percentage of completion, so a task that is half done in Microsoft Project is loaded as an open task with its whole duration. The message says how many there are. For each of them, split off the finished part as a Done task or shorten the task to the work that is left; otherwise **Reschedule** plans the whole work again.

**Tasks with subtasks.** A done or cancelled task that still has open subtasks is loaded as open. This does not change the plan, because its dates come from its subtasks.
