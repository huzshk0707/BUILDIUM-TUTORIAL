# Lesson 13: Lease renewals, move-ins, move-outs, and vacancies

**Goal:** Find the right queue, verify the property and tenant, and recognize the last safe review step before changing a lease.

**Training records:** Use the existing fictional lease **TRAINING-05** to inspect renewal and move-out forms. Use the vacant **Cedar Court [TRAINING], Unit 1** for the vacancy exercise. Read the record name before opening any form. No renewal, move-in, move-out, transfer, listing, or offer was submitted in this walkthrough. The Cedar Court draft was still unsaved during this walkthrough. A separate controlled test on December 11, 2026, saved and reopened one unsigned draft for Cedar Court, Unit 1. See the [verified save in Lesson 12](12-leasing-vacancy-to-unsigned-draft.md#follow-up-save-once-and-reopen-the-unsigned-draft). The lease was not executed, no signature request was sent, and Applicant Center welcome-email delivery was not verified.

## 1. Find an upcoming renewal

1. Open **Leasing → Lease renewals**. Buildium opens **Lease management → Renewals → Not Started**.
2. Choose a property. For this exercise, search for the sample property that contains **TRAINING-05** and choose its entry under **Rental properties**. The filter also surfaced **Groups** and **Rental owners**; those choices can include more than one property.
3. Check the **Days left** filter. If Fiza can't find the lease, check the property and the days range before concluding the lease is missing. In the trial, the filter offered eight buckets from **241+ days** through **Expired**. The Cedar Court filter produced **0 matches**. The sample property produced three matching rows; the walkthrough used only **TRAINING-05**.
4. In the matching row, read **Days left**, the unit and tenant, **Current terms**, and the end date. Tab counts may differ from the number of filtered matches; read the match count above the grid.

![Renewals Not Started with Cedar Court selected and no filtered matches](../screenshots/lease-lifecycle/01-renewals.png)
![Property dropdown with property, group and owner sections](../screenshots/lease-lifecycle/10-renewal-filter.png)
![The fictional TRAINING-05 row in the renewal queue; unrelated rows and owner removed](../screenshots/lease-lifecycle/11-renewal-training-row.png)

## 2. Review the renewal choices

1. Open the **…** menu on **TRAINING-05**. The trial showed **Generate offer**, **Update offer status**, **Renew lease**, and **Record intent to move out**.
2. Choose **Generate offer** to open **Generate renewal offers**. Compare **Current terms** with the two visible options, **Fixed** and **At-will**. Check lease end, proposed rent, optional expiration, and offer description. Treat shown defaults as review values, not an approved offer.
3. Identify the separate buttons **Compose offer emails**, **Generate offer mailings**, and **Save**. For this exercise, use **Cancel**. No offer or message is created.
4. Open **Renewal offers** to find the offer-status and last-updated columns. Open **Accepted offers** to find signature status and terms. Both were empty with Cedar Court selected. A saved offer, acceptance, signature and completed renewal are separate things to verify; this trial pass did not generate any of them.

![Renewal row actions on the fictional training lease](../screenshots/lease-lifecycle/12-renewal-actions.png)
![Full-screen renewal review with fixed and at-will options](../screenshots/lease-lifecycle/14-offer-review.png)
![Renewal offers filtered to Cedar Court](../screenshots/lease-lifecycle/02-offers.png)
![Accepted offers filtered to Cedar Court](../screenshots/lease-lifecycle/03-accepted.png)

## 3. Tell notice from move-out

1. From **Renewals → Not Started**, open the **…** menu on **TRAINING-05** and choose **Record intent to move out**.
2. The dialog is titled **Move out tenants**. Check **Tenant**, **Notice Given Date** and **Move-Out Date** separately. The dialog also allows files to be attached.
3. Read the warning before doing anything else. Buildium says that if everyone moves, the lease ends on the last move-out date; if someone stays, a renewal is needed. The dialog also warns that renters insurance policies are permanently deleted upon move-out. **Do not use the final Move out button just to practice recording a notice.** Choose **Cancel** on the training lease.
4. In **Lease management → Leasing → Move outs**, check the columns **Status**, **Notice given date**, **Move out date**, **Comments**, and **Next lease**. An empty filtered queue means only that no matching row is shown. It does not authorize ending a lease.

![Move out tenants review, including dates, warning and Cancel](../screenshots/lease-lifecycle/13-moveout-review.png)
![Move outs queue with no matching Cedar Court leases](../screenshots/lease-lifecycle/04-move-outs.png)

## 4. Track the incoming lease and vacancy

1. Stay in the **Leasing** tab of **Lease management** and open **Move ins**. Use **New lease**, **Lease start date**, **Current lease end date**, and **Move out date** to check the handoff between occupants. Cedar Court shows **0 matches** in this rehearsal. Do not add a lease just to populate the queue.
2. Open **Vacancies**. With **Cedar Court [TRAINING]** selected, confirm **Unit 1** is the only match. The **Listed** column shows **List unit**, and the available date and listing rent were blank. **List unit** leads into listing preparation, not a step to perform during this queue check. See [Lesson 12](12-leasing-vacancy-to-unsigned-draft.md) for the posting boundary.
3. Open the row’s **…** menu. It includes **Add comment**, prospect and applicant actions, **Add lease**, **List unit**, and **View unit**.
4. Select **Add comment**, type `[TRAINING] Check readiness before listing.`, and confirm **Save** becomes available. Choose **Cancel**, then verify the same vacancy is still listed in the grid with no comment. This is a form rehearsal, not a saved note.

![Move ins queue with the incoming and outgoing lease dates](../screenshots/lease-lifecycle/05-move-ins.png)
![Vacancies with the unlisted Cedar Court Unit 1](../screenshots/lease-lifecycle/06-vacancies.png)
![Cedar Court vacancy row actions](../screenshots/lease-lifecycle/07-vacancy-actions.png)
![Blank Add comment dialog](../screenshots/lease-lifecycle/08-comment-review.png)
![Completed training comment before choosing Cancel](../screenshots/lease-lifecycle/09-comment-filled.png)
![Vacancy readback with no comment and still unlisted](../screenshots/lease-lifecycle/15-vacancy-readback.png)

## Practice check

- **Where would you look for a signed renewal?** Start in **Accepted offers** for its **Signature status**, then check the lease record before treating the renewal as complete.
- **What if the Move ins tab shows a count but the grid says 0 matches?** Check the active property and filters.
- **How do you tell a vacancy from a published listing?** Check the property and unit in **Vacancies**, then read **Listed** and verify the listing separately. In this sample the row offers **List unit**.
- **Which steps still need a disposable lease?** Saving and accepting an offer, completing a renewal, scheduling or completing an actual move-out and verifying the result, completing a move-in, and transferring a lease. Do not use TRAINING-05 for those changes; its ledger supports the accounting lessons.

Further reading: [Buildium Lease Management](https://help.buildium.com/hc/s/article/Lease-Management) · [Buildium lease renewal process](https://help.buildium.com/hc/s/article/Announcement-New-Lease)

**Next:** [Save an offer and verify the status without executing a renewal](13-renewal-offer-save-and-readback.md).

**Next:** [Read the populated Move ins and Move outs queues and inspect the Unit selector](13-move-in-out-and-transfer-review.md).
