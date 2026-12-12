# Lesson 13 follow-up: Read the move-in and move-out queues

**Practice outcome:** Explain why an incoming draft and an outgoing notice can both appear for an occupied unit. Use the queue, the lease record, and the unit record to verify different facts.

## 1. Use two separate fictional records

This trial exercise used **Juniper Workshop [TRAINING], Unit 2**. The fixtures had no contact email or phone, no uploaded agreement, and no charges entered.

| Record | Dates | Starting state |
| --- | --- | --- |
| Outgoing Lifecycle [TRAINING] | Jan 1–Dec 31, 2026 | Active fixed lease |
| Incoming Lifecycle [TRAINING] | Jan 3–Dec 31, 2027 | Unsigned fixed draft |

The incoming draft was saved using plain **Save** and **Create applicants → Continue** for the contact-free fictional record. Buildium warns that saving can send an Applicant Center welcome to eligible applicants. Do not use an actual address or activate, sign, or send a draft for this exercise. TRAINING-05, the Cedar Court draft, and Juniper Unit 1's renewal fixture were preserved.

## 2. Find the incoming draft in Move ins

1. Go to **Leasing → Lease renewals → Leasing → Move ins** in the staff trial. Select **Juniper Workshop [TRAINING]**. **Add filter option** displayed **Unit or tenant** and **Start - End**. The property filter alone isolated one row.
2. Reload and wait for results. Verify **Incoming Lifecycle [TRAINING]**, **Draft lease**, and **Jan 3, 2027** as the lease start. The **Current lease end date** was **Dec 31, 2026**, and the linked date opened the outgoing lease. **Move out date** was initially blank (**--**).
3. Open the row menu. It showed **Add comment**, **Add lease agreement**, **Financials**, **Tenants**, **Draft lease summary**, and **Activate lease**. Open the draft via its row link or **Draft lease summary**, not **Activate lease**. The summary showed an unsigned fixed draft with no eSignature documents.

![Move ins filter options](../screenshots/move-in-out-readback/07-move-in-filter-options.png)
![Move-in draft row actions](../screenshots/move-in-out-readback/08-move-in-actions.png)
![Move ins after reload before the outgoing notice](../screenshots/move-in-out-readback/09-move-in-after-reload.png)
![Incoming draft summary and original dates](../screenshots/move-in-out-readback/05-incoming-draft-details.png)

## 3. Preview the move-out and get approval before the final button

With **Juniper Workshop [TRAINING]** selected, **Move outs** initially had **0 matches**. Having an active lease that ends in December did not, by itself, populate this trial queue.

From the outgoing lease, open **Tenants (1) → Move out**. The **Renewals → Not Started → row menu → Record intent to move out** route opened the same final-action dialog. The form showed the selected tenant, the existing fixed term, **Notice Given Date**, required **Move-Out Date**, optional files, and **Move out** and **Cancel**. There was no separate draft or notice-only Save in the form. Buildium warns that the lease will end on the last move-out date if everyone moves out and that renters insurance policies are permanently deleted upon move-out.

![Empty Move outs queue before approval](../screenshots/move-in-out-readback/12-move-outs-empty-before-approval.png)
![Record intent opens the Move out tenants form and warning](../screenshots/move-in-out-readback/14-record-intent-final-boundary.png)

For this test only, the account holder approved one contact-free move-out for the disposable outgoing tenant with notice **Dec 13, 2026** and move-out **Dec 31, 2026**. The action was submitted once, without any outbound message or attachment. Do not use another record or repeat the submission.

## 4. Verify the populated Move outs row and compare views

| Where to look | What the trial showed after the move-out was scheduled |
| --- | --- |
| **Move outs** after reload | One outgoing Juniper Unit 2 row: **Notice given**, notice **Dec 13, 2026**, move-out **Dec 31, 2026**. **Comments** and **Next lease** were blank. |
| **Move outs** row menu | **Add comment**, **Update status**, **Add lease**, **Financials**, **Tenants**, **Lease summary**. The Comment field was required in its separate dialog; no comment was entered or saved. |
| **Move ins** | The same incoming lease was still a **Draft lease**. The **Move out date** now showed **Dec 31, 2026**. The incoming draft did not populate the outgoing row's **Next lease** cell in this trial. |
| **Unit 2** record | **Occupied**. The Leases table listed the outgoing lease **Active** and the incoming lease **Draft**. |
| **Outgoing lease** | **Active lease**, ending **Dec 31, 2026**. The tenant tab showed **MOVING OUT**, and **Undo move out** was visible but not used. |

The success toast said **Tenants moved out**. Use the dated row and the independent lease and unit records to check what actually happened: the future move-out was scheduled, and the unit was still occupied. Do not treat the toast as proof of immediate vacancy.

![Move outs row actions](../screenshots/move-in-out-readback/21-move-out-row-actions.png)
![Add comment dialog, canceled unsaved](../screenshots/move-in-out-readback/22-move-out-comment-preview.png)
![Move outs readback: Notice given with dates, blank comments and next lease](../screenshots/move-in-out-readback/23-move-outs-after-reload.png)
![Move ins shows the updated move-out date; the incoming lease remains draft](../screenshots/move-in-out-readback/24-move-ins-after-move-out.png)
![Unit 2 is still occupied; active and draft rows coexist](../screenshots/move-in-out-readback/25-unit-after-scheduled-move-out.png)
![Outgoing lease remains active on its original dates](../screenshots/move-in-out-readback/26-outgoing-lease-after-scheduling.png)
![Outgoing tenant controls show the scheduled move-out](../screenshots/move-in-out-readback/19-outgoing-tenant-after.png)

## 5. Inspect unit reassignment without moving the tenant

No dedicated **Transfer** action appeared in the Rent roll row, lease Tenants tab, or tenant profile inspected. In **outgoing lease Summary → Edit**, **Unit** is a required selector and the form displays **Type**, **Start**, **End**, **Move tenants out automatically when lease ends**, and **Eviction pending**. Opening **Unit** showed **1** and **2**. Unit 1 is reserved for the separate renewal fixture. The form showed **Save** and **Cancel**, with no separate transfer warning or review step before Save. No different unit was selected or saved; this is evidence of a unit selector, not a verified tenant or ledger transfer.

![Unit selector and Save boundary; no reassignment performed](../screenshots/move-in-out-readback/17-unit-picker-before-save.png)

**Finish check:** Explain how **Notice given**, **Moving out**, **Active lease**, **Occupied**, and **Draft lease** can all be true at once. No notifications, signatures, activation, transfers, or exports were initiated in this exercise.

[Buildium reference: Lease Management](https://help.buildium.com/hc/s/article/Lease-Management)
