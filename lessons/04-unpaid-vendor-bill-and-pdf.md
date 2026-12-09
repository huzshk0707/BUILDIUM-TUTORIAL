# Record a $75 vendor bill and export the unpaid report

**Verified in the Buildium trial:** One dummy bill, **MC-102**, was saved and left unpaid. Its row was visible in Bills, in the dated report, and in the generated one-page Portrait PDF. No payment was made. Screens and the PDF use sanitized sample labels.

## 1. Record the invoice

Open **Accounting → Bills → Record bill**. Choose the sample vendor. Enter the bill date **11/18/2026**, due date **11/25/2026**, and reference **MC-102**. Check the list first so you don't post it twice. In **Item details**, select the sample property, choose **Property level** for this shared repair, confirm **Repairs** as the account, and enter **$75.00**. Even though the expense is property-wide, the trial required a **Unit** selection; choose **Property level** explicitly.

Verify the total is **$75.00** and **Apply bill markups** is off, then select **Save**. In **Unpaid bills**, filter to the same property. Verify MC-102, its due date and amount. **Do not** select **Pay bills** for this example.

[Blank form](../screenshots/vendor-bill/02-blank-bill.jpg) · [Vendor picker](../screenshots/vendor-bill/03-vendor-choice.jpg) · [Review before Save](../screenshots/vendor-bill/04-bill-ready.jpg) · [Saved unpaid row](../screenshots/vendor-bill/05-unpaid-row.jpg)

## 2. Find the bill in the report

Open **Reports → Individual reports** and search `unpaid bills`. Select **Unpaid bills by property**. Select the same sample property and vendor. Remove any vendor carried over from a previous run. Choose **As of → Custom date**, enter **11/30/2026**, and confirm the displayed cutoff before you click **Run report**.

In **Details**, check **MC-102**, the **11/25/2026** due date, and the **$75.00** outstanding total. The bill appeared in the **1–30 Days** aging column.

[Search results](../screenshots/vendor-bill/06-report-search.jpg) · [Selected filters](../screenshots/vendor-bill/07-report-ready.jpg) · [Populated result](../screenshots/vendor-bill/08-report-result.jpg)

## 3. Export a Portrait PDF

**Run the report first.** After the result appears, choose **Export → PDF - Portrait (.pdf)**. In **Export report**, make sure the preview includes the bill and the **Export** button is enabled. Select **Export** to download. Open page 1 and verify the cutoff, reference, due date, and $75.00 total again.

[Portrait option](../screenshots/vendor-bill/09-portrait-menu.jpg) · [Export preview, with the sanitized preview page](../screenshots/vendor-bill/10-export-preview.jpg) · [Generated PDF, page 1](../screenshots/vendor-bill/11-exported-pdf-page-1.png) · [Download the sanitized sample PDF](../samples/unpaid-bills-mc-102-sanitized.pdf)

## Practice: Same vendor, two properties

**Verified in the Buildium trial.** At the November 30, 2026 cutoff, the original property showed **$75.00** in **1–30 Days**, Cedar Court showed **$90.00** in **31–60 Days**, and the two-property **Summary** showed **$165.00**. The vendor stayed the same across all three runs.

### Set up the comparison

1. Keep **MC-102 ($75)** unpaid on the original sample property. Do not recreate it or change **MC-101 ($150)**, which was paid in [Lesson 6](06-paid-repair-bill-and-register.md).
2. In **Rentals → Properties → Add property**, create **Cedar Court [TRAINING]** using only dummy address and unit details and an existing sandbox operating account. The form starts with an address-based name; after entering the address, use the pencil next to the name to change it. On **Summary → Listing information → Edit**, set the description to `Training sample property for Buildium accounting practice`. The trial required a valid sample **Year built** to save this description. Leave the unit unlisted and do not add a real owner or bank account. If Cedar Court or CC-201 already exists, verify it rather than creating a duplicate.
3. In **Accounting → Bills → Record bill**, reuse the same sample vendor. Record **CC-201** for **$90.00**, dated **10/10/2026** and due **10/20/2026**. In **Item details**, use **Cedar Court [TRAINING] → Property level → Repairs**. Change the unit from **1** if Buildium selects it automatically. Enter the memo `[TRAINING] Door repair — aging and property-filter exercise`. Set the exact reference after choosing the vendor and recheck it before selecting **Save & View**. Verify **$90.00 Remaining** and do not pay the bill.

[Completed form](../screenshots/property-aging/bill-before.jpg) · [Saved bill](../screenshots/property-aging/bill-after.jpg)

### Change only the property filter

1. Open **Unpaid bills by property**. Select the sample vendor and set **As of → Custom date → 11/30/2026**. Choose the original sample property and **Run report**. In **Details**, find **MC-102** in **1–30 Days**.
2. Switch to **Cedar Court [TRAINING]** and **Run report** again. In **Details**, find **CC-201** in **31–60 Days**.
3. The property picker replaces a single property selection when you choose another one. To report on exactly these two, open **Properties or company → Manage groups... → Add group**. Name it `November Aging [TRAINING]`, choose **Add properties**, check only the original sample property and Cedar Court, and select **Add**. Check **Make my group private** and select **Add group**. Use an existing exact-match group if already present.
4. Select **< Go back**. The report reset the cutoff when returning from groups, so recheck the vendor and restore **11/30/2026**. Select **November Aging [TRAINING] (2 properties)** and **Run report**. Check both references in **Details**, then open **Summary** for the grand total.

| Property selection | Verified rows | Total |
| --- | --- | ---: |
| [Original sample property only](../screenshots/property-aging/original.jpg) | MC-102: $75 in **1–30 Days** (5 days past due) | $75.00 |
| [Cedar Court only](../screenshots/property-aging/cedar.jpg) | CC-201: $90 in **31–60 Days** (41 days past due) | $90.00 |
| [Both practice properties, Summary](../screenshots/property-aging/both-summary.jpg) | $75 in **1–30 Days** and $90 in **31–60 Days** | $165.00 |

If other seeded bills match in your own practice account, compare the training invoice rows rather than the grand total. If CC-201 appears on the first run, check the property selection. MC-101 belongs in **Paid bills** and did not appear in these runs.

Continue with the [offline rent receipt and deposit](05-offline-rent-payment-and-deposit.md), [manual check](06-paid-repair-bill-and-register.md), [November financial reports](07-november-financial-reports.md), or [owner packet preview](08-november-owner-packet.md). Keep the owner packet limited to the original property.
