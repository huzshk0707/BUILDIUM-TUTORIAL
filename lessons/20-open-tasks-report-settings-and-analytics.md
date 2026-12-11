# Lesson 20: Open tasks, report settings, and Analytics Hub

**Verified in the staff trial:** A Juniper-only **Open tasks** run returned **two Unit 2 training records**. Analytics Hub still required an upgrade. No settings or task records were changed, and nothing was exported.

## 1. Find and run a non-accounting report

1. Go to **Reports → Individual reports**. Search for `task` in **Search by title or description to find a report**, then open **Open tasks**. The catalog describes it as “Open tasks by property, assignee, and task type during a specified time frame.” Other results included **Tasks performance**, **Completed tasks**, and **Work sessions**; they were not run.
2. Read the filters before changing anything. The form opened with these selections in the trial:

   | Field | Initial selection |
   | --- | --- |
   | Properties | Cedar Court [TRAINING] was already selected. Check this each time instead of assuming every property is included. |
   | Assigned to | Multiple (6) |
   | Category | Multiple (7) |
   | Task status | All (2) |
   | Date range | Last 90 Days: September 12 through December 11, 2026, on the day of this capture |
   | Is part of project? | Show all |
   | Report message | Blank |

3. Replace Cedar Court with **Juniper Workshop [TRAINING]**. Keep the other filters unchanged and click **Run report**. Running shows the result on screen. Leave **Export** and **Save as custom report** untouched.

![Searching Individual reports for task and finding Open tasks](../screenshots/reports-settings/01-report-catalog-task-search.png)
![Open tasks form as first opened](../screenshots/reports-settings/02-open-tasks-defaults.png)
![Juniper selected and Last 90 Days retained](../screenshots/reports-settings/03-open-tasks-juniper-filters.png)

### Verify the result

Both records were created on December 11, 2026 and appeared under **Juniper Workshop [TRAINING]**, Unit **2**.

| Training record | Status | What confirms the match |
| --- | --- | --- |
| **MAINT-015**: Closet door will not latch | New | The fictional vendor **Juniper Test Repairs [TRAINING]** appears; no due date was shown. |
| **TASK-016**: Unit 2 supply checklist | New | The report shows the December 15, 2026 due date from [Lesson 16](16-task-project-and-calendar.md). |

The date range, selected property, and rows are visible together. The task ID numbers are covered in the screenshot; the training subjects still identify the records. This is a task-list report, not a list of dispatched or completed work orders. See [Lesson 15](15-maintenance-request-and-work-order.md) for the linked order walkthrough.

![Juniper results with both training tasks and the active date range](../screenshots/reports-settings/04-open-tasks-juniper-result.png)

## 2. Review Report settings without saving

Return to **Reports → Report settings**. Under **Prepared by**, the trial had **Use the following information (can be left blank)** selected. Five text fields were visible, with three populated and two blank. The other option was **Use Buildium account information**. The **Logo** section showed an existing logo preview and **Remove logo image…**. Neither a radio button, the text fields, nor logo was changed. **Save** was not clicked.

![Report settings, including the current Prepared by selection and logo preview](../screenshots/reports-settings/05-report-settings-defaults.png)

## 3. Recheck Analytics Hub

Open **Analytics Hub** from the staff sidebar. It still displayed **“Upgrade to unlock data and insights!”** The area showed topic labels including **Resident Center usage**, **ePay adoption**, and **Maintenance**, but not the underlying analytics. No upgrade was attempted.

![Analytics Hub still showing the upgrade message](../screenshots/reports-settings/06-analytics-hub-upgrade.png)

**Already covered for accounting:** [Lesson 3](03-priority-report-click-through.md) shows Rent Roll, Cash Flow, and Unpaid Bills report navigation and filters. [Lesson 7](07-november-financial-reports.md) shows how the November financial reports reconcile to the training records. Reuse those results; do not rerun or export them for this lesson.
