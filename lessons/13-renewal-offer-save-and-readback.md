# Lesson 13 follow-up: Save a renewal offer and verify its status

**Practice outcome:** Save a renewal offer without contacting anyone. Then verify the difference between **Accepted** in the **Renewal offers** list, the separate **Accepted offers** queue, and an active lease.

Use a disposable lease only. This test used **Renewal Fixture [TRAINING]**, at **Juniper Workshop [TRAINING], Unit 1**. The base lease was **Active**, fixed **Jan 1, 2026 to Jan 31, 2027**, with no rent amount configured. The fictional tenant had no email or phone, the Resident Center welcome switch was off, and no charges were entered. No one signed a document. The existing TRAINING-05 lease and Cedar Court unsigned draft were not used or changed.

## 1. Find the practice lease

Open **Leasing → Lease renewals → Not Started**. In the property filter, search for **Juniper** and select **Juniper Workshop [TRAINING]**. Leave the **Days left** buckets selected and wait for the filter to finish. The test returned one lease, with **51 days** left at capture. Check the unit, tenant, current lease type, rent field, and dates before touching any action.

![Juniper property picker](../screenshots/renewal-offer-readback/04-property-filter.png)
![Filtered Not Started row and current terms](../screenshots/renewal-offer-readback/05-not-started-selected-lease.png)

Open the row menu. The trial displayed **Generate offer**, **Update offer status**, **Renew lease**, and **Record intent to move out**. Choose **Generate offer** only.

![Not Started row menu](../screenshots/renewal-offer-readback/06-renewal-row-actions.png)

## 2. Enter fictional terms and save without sending

The form displayed **Offer 1: Fixed** and **Offer 2: At-will**. Enter **$925.00** for the **12-month fixed** offer ending **Jan 31, 2028**. The fixed term would follow the existing lease, with **Feb 1, 2027** as the intended start; there was no separate start-date input on this form. Enter **$975.00** for the At-will alternative. Its duration and end-date fields were disabled. Both expiry switches stayed off.

Click plain **Save** once. Do not select **Compose offer emails** or **Generate offer mailings**. Open **Renewal offers**, reload, and verify the Juniper row shows **Not sent**. This is an *offer status*, not an eSignature status.

![Fictional terms and the three distinct actions](../screenshots/renewal-offer-readback/07-fictional-offer-terms.png)
![Renewal offers after reload: Not sent](../screenshots/renewal-offer-readback/08-saved-offer-after-reload.png)

## 3. Update the internal status and check both queues

In the same row's menu, choose **Update offer status**. Open the picker. The trial displayed **Waiting response**, **Not sent**, **Review needed**, **Accepted**, and **Declined**. In the fictional exercise only, choose **Accepted** and click **Save**. The dialog did not ask you to choose a specific term, sign, or send anything. Do not mark a real offer Accepted without verified acceptance.

![All five status choices](../screenshots/renewal-offer-readback/10-offer-status-choices.png)
![Accepted selected in the status-only dialog](../screenshots/renewal-offer-readback/11-accepted-review.png)

Open **Accepted offers** and reload. Keep **Juniper Workshop [TRAINING]** and all eSignature statuses selected. The queue still showed **0 matches**. Returning to **Renewal offers** showed the same row with **Accepted** persisted and a separate **Renew Lease** button. Do not click that button for this exercise. No individual accepted term or eSignature status was displayed in the empty queue.

![Accepted offers after reload: zero matches](../screenshots/renewal-offer-readback/13-accepted-tab-after-reload.png)
![Accepted persists in Renewal offers after reload](../screenshots/renewal-offer-readback/14-accepted-status-persists.png)

## 4. Verify the lease itself still has its original term

From **Renewal offers**, open the lease link, not **Renew Lease**. The lease Summary still showed **Active lease**, fixed **Jan 1, 2026 to Jan 31, 2027**, and **“You don't have any eSignature documents for this lease right now.”** No renewal was signed or executed, no communications were sent, and no data was exported. The trial run did not establish what makes a record appear in the separate **Accepted offers** queue.

![Original active lease and empty eSignature section](../screenshots/renewal-offer-readback/15-active-lease-unchanged.png)

**Finish check:** Point to the screen that proves the status was saved. Then point to a different screen that proves the active lease term did not change.
