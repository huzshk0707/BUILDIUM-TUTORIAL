# Lesson 15: Maintenance intake and work-order setup

**Status: Saved and verified.** One fictional contact request for Juniper Unit 2 and one linked work order remained **New** after reload. No resident or vendor was notified; closeout was not authorized. Sections 1 and 2 preserve the earlier preview blockers.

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
5. The original preview stopped here. The approved follow-up below uses the saved request’s own **Work orders** tab instead of starting a new task.

Evidence: [Work orders](../screenshots/maintenance-intake/11-work-orders-entry.png) · [Link mode](../screenshots/maintenance-intake/13-link-existing-task.png) · [Exact no-open-task message](../screenshots/maintenance-intake/14-juniper-task-lookup.png) · [Juniper Unit 2 selected and staff assignee field](../screenshots/maintenance-intake/21-unit-selected.png) · [Vendor creation preview](../screenshots/maintenance-intake/17-vendor-creation-preview.png) · [Order status, cost and submission controls](../screenshots/maintenance-intake/19-work-order-submit-boundary.png).

[Preview evidence clip](../screenshots/maintenance-intake/preview-walkthrough.mp4): 27-second edited sequence of sanitized trial screenshots. Not a continuous recording, and does not depict creation or closeout. For the saved workflow, continue below.

## 3. Save the contact request and find the actual queue

1. On the authorized training pass, create one **Contact request**, with fictional reporter **Training Reporter**, blank email and phone, category **Maintenance Request** (subcategory **General**), property **Juniper Workshop [TRAINING]**, and **Unit or other location → 2**. Keep the approved **Staff** sharing disclosure in view.
2. If changing the property or location clears the assignee, pick the signed-in staff account again. In the trial, the first **Create task** stopped on **Assigned to → Required** and created nothing. With the assignee selected, **Create task** opened the saved request. Do not choose the scheduling variant.
3. Open **Tasks → Incoming requests** with Juniper selected. It still showed **0 matches**. Open **Tasks → All tasks** with the Juniper filter instead. It showed one matching **Contact request**, marked **New**, for **Juniper Workshop [TRAINING] - 2**. Open the existing row. Do not create another request to make it appear in Incoming requests.

Evidence: [Required assignee validation](../screenshots/maintenance-save/04-contact-save-validation.png) · [Ready to Save with staff sharing](../screenshots/maintenance-save/05-contact-assignment-ready.png) · [First saved request screen](../screenshots/maintenance-save/06-request-after-save.png) · [Incoming requests stayed empty](../screenshots/maintenance-save/07-incoming-saved.png) · [One saved row in All tasks](../screenshots/maintenance-save/08-all-tasks-saved.png).

## 4. Add one order from the existing request

1. In the saved request open **Work orders → Add work order**. Check that the header reads **Add work order for [TRAINING] MAINT-015…**. This preserves the existing task. Do not choose **Create new task** through the standalone work-order flow.
2. At **Vendor**, choose **Add new** only for an approved training company. In the trial, **Company** was checked and **Juniper Test Repairs [TRAINING]** was saved with no primary email or phone. Buildium warned: **“The selected vendor is missing insurance information. If you would like to add this information, you can do so on the vendor’s summary page.”** No insurance data was supplied for the fictional company.
3. Enter the work order subject and scope. Keep entry contacts blank and leave **Make this vendor preferred for the selected property** unchecked. Confirm **Send work order link to vendor** is unchecked. Do not open the share link or send anything to a resident or vendor. Use **Save work order**, not the scheduling button. No bill, payment, parts, labor, or calendar event was entered.

Evidence: [Request Work orders tab before creation](../screenshots/maintenance-save/10-task-work-orders-empty.png) · [Existing task in the order-form heading](../screenshots/maintenance-save/11-linked-order-inherited.png) · [Contact-free vendor before Save](../screenshots/maintenance-save/12-fictional-vendor-before-save.png) · [Vendor warning and assignment](../screenshots/maintenance-save/13-assigned-vendor-ready.png) · [Order subject and work scope](../screenshots/maintenance-save/15-order-subject-and-scope.png) · [Vendor link send unchecked](../screenshots/maintenance-save/16-vendor-send-unchecked.png) · [First order screen after Save](../screenshots/maintenance-save/17-order-after-save.png).

## 5. Reload and read the statuses independently

- **Request:** **New**, type **Contact request**, location **Juniper Workshop [TRAINING] - 2**.
- **Work order:** **New**, assigned to **Juniper Test Repairs [TRAINING]**, same location, and no bill. The task’s **Work orders** tab lists exactly one order. The work-order detail page also has a separate **Linked work orders** section for linking one work order to another. That section was empty; it does not mean the order is detached from its parent task.
- Both records were deliberately left open. No completion or closeout was tested. The task-wide staff notice was authorized; whether any staff inbox received it was not checked.

Evidence: [Work order after reload](../screenshots/maintenance-save/18-order-reloaded.png) · [Request reopened separately](../screenshots/maintenance-save/19-request-reloaded.png) · [One work-order row under the same request](../screenshots/maintenance-save/20-one-linked-order.png).

[Save-to-readback evidence clip](../screenshots/maintenance-save/save-and-verify.mp4): 36-second edited sequence of the actual trial screenshots, not a continuous live recording.

| Role | Starting record | Click path | Expected result | Observed result | Remaining gap |
| --- | --- | --- | --- | --- | --- |
| Staff | Vacant Juniper Unit 2 | Tasks → Incoming requests → Add task → Resident request | Enter one fictional resident request | Required resident unavailable; validation shown | Resident-based intake needs an authorized resident fixture. |
| Staff | Same vacant unit | Incoming requests → Add task → Contact request | Log a staff-entered maintenance issue | Form previewed; no task submitted | Follow-up verified one New row in All tasks; Incoming requests stayed empty. |
| Staff | Juniper Workshop, no open task | Maintenance → Work orders → Add work order → Add to existing task | Link a single request | Exact blocker captured; alternate form exposed Unit 2 and required vendor | Follow-up linked one order through the saved task. Both records were New after reload; closeout remains untested. |

[Buildium's Tasks guide](https://help.buildium.com/hc/s/article/How-to-use-Tasks) · [Buildium's Work orders guide](https://help.buildium.com/hc/s/article/How-to-use-work-orders)
