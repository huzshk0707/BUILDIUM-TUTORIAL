# Lesson 16: Task due dates, projects, and the Community calendar

**Verified in the staff trial.** One internal To do and one fictional project were saved for **Juniper Workshop [TRAINING], Unit 2**. The due date stayed on the task and appeared on the project task row. It did not create a **Community calendar** event. No event or invitation was sent or published. **MAINT-015 and its linked work order were not edited.**

## 1. Save one To do and reopen it from All tasks

1. Open **Tasks → All tasks → Add task → To do**.
2. Use the subject **[TRAINING] TASK-016 | Juniper Unit 2 supply checklist**. Select **Juniper Workshop [TRAINING]**, then **Unit or other location → 2**. Set **Due** to **December 15, 2026** and verify the signed-in trial staff member is selected under **Assigned to (required)**. Keep the status **New**.
3. Review **Sharing**. The checked Staff card says that staff who opted into task notifications may be emailed. Staff notices were explicitly approved for this test; delivery to staff inboxes was not checked and the staff name is masked in public images.
4. Click **Create task**, not **Create task and schedule event**. Open **All tasks** again, choose the Juniper property if necessary, find exactly one **TASK-016** row, and reopen it. Verify the location, **New** status, assignee, and **12/15/2026** due date.

Evidence: [Assignee, due date and both creation buttons](../screenshots/task-project-calendar/01-task-ready.png) · [Saved confirmation](../screenshots/task-project-calendar/02-task-saved.png) · [All tasks row](../screenshots/task-project-calendar/03-all-tasks.png) · [Reopened task](../screenshots/task-project-calendar/04-task-reopened.png).

## 2. Associate the saved task with the training project

1. The To do form has a **Project → Add to project** picker. With no matching open project, it showed **“No open projects found for Juniper Workshop [TRAINING] - 2.”** The saved task’s **…** menu also offers **Add to project**, and the Juniper-filtered **All projects** directory initially displayed **0 matches**.
2. After separate approval, go to **Tasks → All projects → Create project**. Retain the default **Uncategorized** project type for this exercise. Choose **Juniper Workshop [TRAINING]** and verify the Unit picker selects **2 only**. Enter **Juniper Supply Check [TRAINING]**, choose the trial staff member as the project lead, and leave the project budget and due date blank.
3. Under **Add open tasks**, click **Add task**, search for **TASK-016**, and select only that existing task. Do not include **MAINT-015** or create another task. Click **Create project**.
4. Reload the new project; the result is **1 match**, the **New** TASK-016 row with the same December 15 task due date. Reopen the task and verify the **Project at Juniper Workshop [TRAINING]: Juniper Supply Check [TRAINING]** link. The date shown on the project task row is the task’s due date, not a newly scheduled event.

Evidence: [Saved task menu](../screenshots/task-project-calendar/05-task-action-menu.png) · [Empty Juniper project directory](../screenshots/task-project-calendar/06-project-empty.png) · [Project review with existing task selected](../screenshots/task-project-calendar/07-project-linked-before-save.png) · [Project after reload with one task](../screenshots/task-project-calendar/12-project-after-reload.png) · [Project link on the reopened task](../screenshots/task-project-calendar/13-task-after-project.png).

## 3. Separate a task deadline from a resident event

1. Open **Calendars → Community calendar**. Select only **Juniper Workshop [TRAINING]** from **Add properties**. Reapply the filter if it clears on navigation. Read the **December 2026** month grid, including **December 15**.
2. The December 15 cell stayed empty with Juniper selected, both after creating the task and after saving and verifying the project. The task itself still showed **12/15/2026**.
3. The To do form offers **Create task and schedule event** as a separate creation action. It was captured but not used because the task already exists; its downstream behavior is unverified. No scheduling command appeared in this saved task’s **…** menu.
4. The Community calendar says it displays events to residents at selected properties. Its separate **Create event** control opened an event form. The form was canceled; no resident-facing event was created. Do not teach this surface as a private staff calendar.

Evidence: [Empty calendar after task Save and reload](../screenshots/task-project-calendar/09-calendar-after-task-reload.png) · [Separate Create event dialog, canceled](../screenshots/task-project-calendar/10-resident-event-preview.png) · [Juniper calendar still empty after project association](../screenshots/task-project-calendar/14-calendar-after-project.png).

| Surface | Expected check | Observed result |
| --- | --- | --- |
| All tasks / task summary | Correct Unit 2, task assignee, status, and deadline | Saved and reopened as New, due Dec 15. |
| All projects / project task list | Only TASK-016 belongs to the fictional project | One task after reload; the task summary links back to that project. |
| Community calendar | Check if the same due date creates an event | Dec 15 stayed empty. Event creation is separate and resident-facing on this calendar. |
