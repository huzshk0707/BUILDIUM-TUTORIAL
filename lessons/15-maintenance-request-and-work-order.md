# Lesson 15: Maintenance intake and work-order setup

**Status: Preview and blockers verified.** No task, work order, or vendor was saved. No notification was sent. There is no saved request or work-order status to report yet.

**Practice fixture:** Juniper Workshop [TRAINING], Unit 2; vacant and unlisted. Use one synthetic issue: `[TRAINING] MAINT-015 | Juniper Unit 2 closet door will not latch`. For a completion exercise, the test technician should adjust the strike plate and record that the latch engaged on three consecutive attempts. A visit alone is not a completion check.

## 1. Start in Incoming requests

1. Open **Tasks → Incoming requests → Add task → Resident request**. Inspect **Requested by (required)**. Searching for Juniper Workshop did not offer a resident for the vacant fixture. Do not pick a different resident to get past this field.
2. Buildium marked the requester field in red and displayed **“There is an error above that needs fixing.”** No Create task button was pressed. Cancel the Resident request.
3. From the same **Add task** menu, open **Contact request**. This is the staff-entry alternative for a reported issue at a vacant unit. Its draft used a fictional first and last name, blank phone and email, the subject above, **Category → Maintenance Request**, and the Juniper property. After choosing the property, **Unit or other location** is available. The form initially shows **New** and a default staff assignee. **New** is the form default, not proof of a saved request.
4. Scroll to **Sharing** before saving. The checked staff card says **“Email staff members who opted into task notifications.”** The card did not expose an off switch. The staff notice is separate from resident or vendor communication. Do not click **Create task** or **Create task and schedule event** until the notification scope is authorized.

Evidence: [Incoming requests](../screenshots/maintenance-intake/02-incoming-queue.png) · [Add task menu](../screenshots/maintenance-intake/03-add-task-menu.png) · [Resident request fields](../screenshots/maintenance-intake/04-resident-request-default.png) · [Requester search](../screenshots/maintenance-intake/05-resident-search.png) · [Requester validation](../screenshots/maintenance-intake/06-resident-blocker.png) · [Contact request review](../screenshots/maintenance-intake/08-contact-request-ready.png) · [Staff notification notice](../screenshots/maintenance-intake/09-contact-staff-sharing.png).

## 2. Check the work-order link and assignment

1. Open **Maintenance → Work orders → Add work order → Add to existing task**.
2. Select **Juniper Workshop [TRAINING]**. Buildium says **“There are no open tasks for this property. Create a new task instead.”** The task picker is disabled. Do not switch to another property or create a duplicate to get around the empty picker.
3. **Create new task** is also available on this form. With **Contact request** selected, the preview accepted **Juniper Workshop [TRAINING] → Unit or other location → 2**. The combined form showed a staff assignee, collaborators, contact fields, and a separate **Vendor (required)** field. Search for the training vendor first. In this pass, searching Training showed **Add new**, and the new-vendor form was opened and canceled. No vendor was selected or added.
4. The order has separate **Entry details**, **Entry contact**, **Work to be performed**, **Vendor notes**, **Status**, **Priority**, and **Due Date** fields. The costs section, invoice number, and billing were left alone. No resident/vendor notification confirmation was reached. That does not establish that creating or updating an order never sends a notice.
5. **When authorized:** Save the contact request for Juniper Unit 2, reopen **Incoming requests**, and verify that it appears before using the existing-task selector. If the queue does not show it, document the active filters and check All tasks without creating a second request. Link one work order only, using an approved contact-free fictional vendor. Close only if separately authorized and the simulated completion check is recorded. Reload and read the **request status and work-order status independently**. Do not infer one from the other or from bill payment.

Evidence: [Work orders](../screenshots/maintenance-intake/11-work-orders-entry.png) · [Link mode](../screenshots/maintenance-intake/13-link-existing-task.png) · [Exact no-open-task message](../screenshots/maintenance-intake/14-juniper-task-lookup.png) · [Juniper Unit 2 selected and staff assignee field](../screenshots/maintenance-intake/21-unit-selected.png) · [Vendor creation preview](../screenshots/maintenance-intake/17-vendor-creation-preview.png) · [Order status, cost and submission controls](../screenshots/maintenance-intake/19-work-order-submit-boundary.png).

[Preview evidence clip](../screenshots/maintenance-intake/preview-walkthrough.mp4): 27-second edited sequence of sanitized trial screenshots. Not a continuous recording, and does not depict creation or closeout.

| Role | Starting record | Click path | Expected result | Observed result | Remaining gap |
| --- | --- | --- | --- | --- | --- |
| Staff | Vacant Juniper Unit 2 | Tasks → Incoming requests → Add task → Resident request | Enter one fictional resident request | Required resident unavailable; validation shown | Resident-based intake needs an authorized resident fixture. |
| Staff | Same vacant unit | Incoming requests → Add task → Contact request | Log a staff-entered maintenance issue | Form previewed; no task submitted | Confirm staff notices and verify the saved queue row. |
| Staff | Juniper Workshop, no open task | Maintenance → Work orders → Add work order → Add to existing task | Link a single request | Exact blocker captured; alternate form exposed Unit 2 and required vendor | Save, linkage, notices, and final statuses not verified. |

[Buildium's Tasks guide](https://help.buildium.com/hc/s/article/How-to-use-Tasks) · [Buildium's Work orders guide](https://help.buildium.com/hc/s/article/How-to-use-work-orders)
