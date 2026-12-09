# Lesson 11: Edit a property and unit, then trace lease, tenant, and owner records

**Goal:** Learn which record holds the information you’re looking for, change two training descriptions, and verify both changes without publishing a listing. Then trace an existing lease and tenant, and find Cedar Court’s owner.

**Starting records:** `Cedar Court [TRAINING]` and its vacant Unit `1` are for editing. The separate `TRAINING-05` unit and `Sandbox Training Five` tenant from [Lesson 5](05-offline-rent-payment-and-deposit.md) are read-only in this lesson. Do not attach a lease to Cedar Court to fill in its empty table. Use [Lesson 10](10-dashboard-search-and-property-navigation.md) if you need help with the property selector or global search.

## 1. Change the property description

1. Open **Rentals → Properties → Cedar Court [TRAINING] → Summary**. Under **Listing information**, click its **Edit** link, not **Property details → Edit**.
2. A dialog titled **Edit listing information** opens over the Summary. Leave **Year built** at the existing sample value. In **Description**, preserve the accounting-practice sentence and add the training note. The saved text in this example is:  
   `Training sample property for Buildium accounting practice. [TRAINING] Unlisted property for Rentals practice.`
3. Click **Save** and confirm the new sentence appears in the property's **Listing information**. If it already matches, don’t add the line again. Don’t change the name, manager, owner, or bank details.

[Existing property edit form](../screenshots/rentals-records/01-property-edit.png) · [Property description before Save](../screenshots/rentals-records/02-property-before-save.png) · [Saved property description](../screenshots/rentals-records/03-property-saved.png)

## 2. Change the unit description separately

1. On the same property, open **Units (1) → Unit list → 1**. Verify this is **Cedar Court [TRAINING] - 1** and that it says **Vacant**.
2. Click **Listing information → Edit**. This editor opens inline, unlike the property dialog. Leave **Market rent**, **Size**, **Bedrooms**, **Bathrooms**, and **Amenities** unchanged. Set **Description** to `[TRAINING] Vacant Unit 1 for Rentals practice. Do not publish.`
3. Click **Save**. Confirm the description appears on **Unit 1**, the **Leases** table remains empty, and you have not used **List unit for rent**. Saving a description is not the same as publishing a listing.

[Unit edit before typing](../screenshots/rentals-records/04-unit-edit.png) · [Unit description before Save](../screenshots/rentals-records/05-unit-before-save.png) · [Saved unit description and empty lease table](../screenshots/rentals-records/06-unit-saved.png)

## 3. Follow a unit to its lease and tenant

1. Open **Search Buildium**, type **TRAINING-05**, and select the **property + TRAINING-05** unit result, not the tenant name or **Lease ledger** shortcut. On the resulting unit, find **Leases**. This unit is on the original sample property, not Cedar Court.
2. In the active row, click the dates **11/1/2026 – 10/31/2027**. Verify the lease is **Active**, **Fixed**, and linked to **Sandbox Training Five**. The lease tabs are **Summary**, **Financials**, **Tenants (1)**, **Communications**, **Tasks**, **Files**, **Notes**, and **Event history**.
3. Open **Tenants (1)**, find the tenant card, and open **Sandbox Training Five**. The tenant record has **Summary**, **Communications**, **Files**, and **Notes**. On **Summary**, distinguish the **Contact information**, **Resident Center**, and **Leases** panels. The active lease appears again there. If the tenant-card link does not navigate, use the same tenant link in **Lease Summary → Lease details**, or the exact tenant result in global search.
4. Do not edit the lease or tenant, add a charge, use **Move out**, or select **Send welcome email**.

[Training unit with one active lease](../screenshots/rentals-records/07-occupied-unit.png) · [Lease Summary with related records](../screenshots/rentals-records/08-lease-summary.png) · [Tenants (1) tab](../screenshots/rentals-records/09-lease-tenants.png) · [Tenant Summary](../screenshots/rentals-records/10-tenant.png)

## 4. Find the owner, notes and files

1. Return to **Cedar Court [TRAINING] → Summary** by global search or **Rentals → Properties**. Under **Rental owners**, click **Packet Test Owner [TRAINING]**. On the owner page, open **Properties (1)**. The single association is Cedar Court. The owner's staff-side tabs are **Summary**, **Financials**, **Properties (1)**, **Communications**, **Files**, and **Notes**.
2. Select **Cedar Court [TRAINING]** from that property row. Choose **Notes** to see **Add note**; choose **Files** to see **Upload file**. These are property-specific tabs. The unit and lease have separate notes and file surfaces. No note or file was added in this lesson.
3. Owner settings and owner portal use are different. The staff-side **Sign in as user** control showed “Two-factor authentication is required to sign in as a different user.” Don’t change permissions to get past it. For the separate, directly verified test email and owner portal delivery, see [Lesson 8](08-november-owner-packet.md).

[Owner Properties (1)](../screenshots/rentals-records/11-owner-properties.png) · [Property Notes](../screenshots/rentals-records/12-property-notes.png) · [Property Files](../screenshots/rentals-records/13-property-files.png)

## Sandbox behavior checks

| Starting screen | Exact control | Observed change and destination | Evidence |
| --- | --- | --- | --- |
| Cedar Court Summary | Listing information → Edit → Save | Modal overlay opens. Save closes it and updates the property’s description in place. | [Before](../screenshots/rentals-records/02-property-before-save.png) / [After](../screenshots/rentals-records/03-property-saved.png) |
| Cedar Court Unit 1 | Listing information → Edit → Save | Inline editor replaces the display panel. Save restores read view with the unit description. No new lease or active listing. | [Before](../screenshots/rentals-records/05-unit-before-save.png) / [After](../screenshots/rentals-records/06-unit-saved.png) |
| TRAINING-05 | Active lease dates | Unit summary gives way to a separate lease record and a different tab set. | [Unit](../screenshots/rentals-records/07-occupied-unit.png) / [Lease](../screenshots/rentals-records/08-lease-summary.png) |
| Lease | Tenants (1) → Sandbox Training Five | Lease tenant card shows the association; the profile opens as a separate record with a lease backlink panel. | [Association](../screenshots/rentals-records/09-lease-tenants.png) / [Profile](../screenshots/rentals-records/10-tenant.png) |
| Cedar Court Summary | Rental owners → Packet Test Owner [TRAINING] → Properties (1) | Owner opens and shows one linked property. | [Owner-property row](../screenshots/rentals-records/11-owner-properties.png) |
| Cedar Court | Notes; Files | Different property tabs expose Add note or Upload file and an empty state. | [Notes](../screenshots/rentals-records/12-property-notes.png) / [Files](../screenshots/rentals-records/13-property-files.png) |

**Finish check:** Show both saved descriptions in their correct places. Explain why Cedar Court Unit 1 has no lease, identify the active lease and resident on TRAINING-05, then return to Cedar Court through its owner’s **Properties (1)** tab.

Only descriptions on Cedar Court were changed. No lease, tenant, owner association, bank account, charge, notification, or listing status was changed. The screenshots are full captured app viewports with account identifiers and incidental seeded details masked.
