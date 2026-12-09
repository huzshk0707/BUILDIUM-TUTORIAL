# Lesson 10: Start at Dashboard and find a rental unit

**Goal:** Find Cedar Court from global search, distinguish the property from its unit and owner, then return to the Properties grid. This is a read-only staff exercise.

**Starting data:** The signed-in staff trial has `Cedar Court [TRAINING]`, one vacant unit numbered `1`, and the controlled owner `Packet Test Owner [TRAINING]`. Do not create duplicates. The Cedar Court unit has no lease. For a resident example use the separate `TRAINING-05` record from [Lesson 5](05-offline-rent-payment-and-deposit.md).

## Follow the route

1. Click **Dashboard**. The cards are summaries, not separate records. Try the **Tasks** card title to reach **All tasks**, then return with **Dashboard**. No tasks need updating.
2. Click **Search Buildium** in the top bar, type **Cedar Court**, and leave **All categories** selected. The search overlay shows three related results: **Packet Test Owner [TRAINING]**, **Cedar Court [TRAINING]** (property; shows **1 unit**), and **Cedar Court [TRAINING] - 1** (unit; shows **Vacant**). Select the **property name**, not the owner, unit name, or 1 unit link.
3. On **Summary**, check the property title and the tabs **Summary**, **Financials**, **Units (1)**, **Tasks**, **Event history**, **Notes**, **Files**, **Vendors**, and **Inventory and assets**. **Property details** and **Listing information** are separate panels. The training description is in **Listing information**. No editing is needed.
4. Select **Units (1) → Unit list**. The single row shows **Unit**, **Address**, **Tenants**, and **Most recent event**. The row’s three-dot menu offers **View unit** and **Unit settings**. Close it and use the **1** link. The unit summary shows **Vacant** and an empty **Leases** table. **List unit for rent**, **Add lease**, and **Create applicant** are separate actions; leave them untouched.
5. Click **Rentals → Properties**. This is the all-property list, not the unit list or the prior search overlay. Open its property selector, search **Cedar**, and select **Cedar Court [TRAINING]**. Verify **1 match**, property type, and the controlled owner. If you choose **Add filter option**, the choices seen were **Status**, **Location**, **Preferred vendor**, and **Type**.

**Finish check:** Fiza can open Unit 1 without help, explain why there are no tenants or leases shown for it, and find Cedar Court again in **Rentals → Properties**. No record should change.

## Click-by-click evidence for the sandbox developer

| Starting screen | Exact control clicked | What changed | Where the user landed | Screenshot |
| --- | --- | --- | --- | --- |
| Staff sidebar | Dashboard | Dashboard cards and header controls appeared. The Tasks card title navigates to All tasks. | Dashboard | [01-dashboard.png](../screenshots/dashboard-property-navigation/01-dashboard.png) |
| Dashboard | Search Buildium; type Cedar Court | Overlay opens over a dimmed page. Results group the training owner, property and vacant unit. | Global search results | [02-search.png](../screenshots/dashboard-property-navigation/02-search.png) |
| Search results | Cedar Court [TRAINING], property name | Search overlay goes away; property name and tabs are shown. | Property Summary | [03-property.png](../screenshots/dashboard-property-navigation/03-property.png) |
| Property Summary | Units (1) | Unit navigation appears: Unit list, Meter readings, Unit settings. Grid shows one unit. | Unit list | [04-unit-list.png](../screenshots/dashboard-property-navigation/04-unit-list.png) |
| Unit list | Unit 1 row … | An anchored dropdown opens. It does not change the active list. | Same list with View unit and Unit settings | [05-unit-actions.png](../screenshots/dashboard-property-navigation/05-unit-actions.png) |
| Unit list | 1 | The outer property context remains; the center changes to the unit summary. | Unit 1, vacant | [06-unit.png](../screenshots/dashboard-property-navigation/06-unit.png) |
| Unit 1 | Rentals → Properties; select Cedar Court in the property selector | Returns to the Properties grid. Applying the property filter reduces it to one row. | Filtered Properties list | [07-property-list.png](../screenshots/dashboard-property-navigation/07-property-list.png) |
| Dashboard | Shortcuts | Tall scrollable menu opens beside the sidebar. Add to do, Add resident request, Add rental owner request, Add contact request, Add work order and Add lease were confirmed as direct form destinations. No forms submitted. | Shortcuts flyout | [08-shortcuts.png](../screenshots/dashboard-property-navigation/08-shortcuts.png) |
| Search overlay | Type no-match-training-qxz917 | No navigation; it shows **No matching results found**. | Search empty state | [09-no-results.png](../screenshots/dashboard-property-navigation/09-no-results.png) |

**Search comparison:** Searching **Sandbox Training Five** or **TRAINING-05** showed the Lesson 5 resident and the linked property/unit record. This pass did not verify a distinct direct lease result; use [Lesson 1](01-navigation-and-rent-roll.md) for the working Rent Roll route.

**Capture note:** The desktop browser reported an app viewport of 1363 × 936 CSS pixels. With a vertical scrollbar, captures were 1348 × 926; the others were 1363 × 936. Published files retain their full captured bounds, with private tenant-domain, staff, banking, and incidental seeded data masked. The browser supplied JPEG captures; they were saved as PNG without resizing. No Save, delete, listing publication or permission changes were needed.

See the [staff coverage map](../authoring/staff-trial-coverage.md) for exact menu names, trial blockers and outstanding controls.
