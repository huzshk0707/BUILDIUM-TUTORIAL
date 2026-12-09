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

**Sandbox only.** The answer key below is expected, not a verified trial result. The original MC-102 walkthrough and its PDF above are verified. The Cedar Court entry and comparison screenshots are pending.

### Set up the comparison

1. Keep **MC-102 ($75)** unpaid on the original sample property. Do not recreate it or change **MC-101 ($150)**, which was paid in [Lesson 6](06-paid-repair-bill-and-register.md).
2. Create **Cedar Court [TRAINING]** with the description `Training sample property for Buildium accounting practice`. Use dummy address details only. If Cedar Court or CC-201 already exists, verify it rather than creating a duplicate.
3. Reuse the same sample vendor. Record **CC-201** for **$90.00**, dated **10/10/2026** and due **10/20/2026**. Select **Cedar Court [TRAINING] → Property level → Repairs**. Enter the memo `[TRAINING] Door repair — aging and property-filter exercise`. Save once and leave the bill unpaid.

### Change only the property filter

Open **Unpaid bills by property**. Keep the vendor fixed and the **As of** date at **11/30/2026**. Run the report three times. In **Details**, use the invoice reference to verify each row before checking the aging column.

| Property selection | Expected training rows | Expected training total |
| --- | --- | ---: |
| Original sample property only | MC-102: $75 in **1–30 Days** (5 days past due) | $75 |
| Cedar Court only | CC-201: $90 in **31–60 Days** (41 days past due) | $90 |
| Both practice properties | MC-102 in **1–30 Days** and CC-201 in **31–60 Days** | $165 |

If other seeded bills match, compare the two training rows rather than the report grand total. If CC-201 appears on the first run, check whether the property filter includes Cedar Court. MC-101 belongs in **Paid bills** and should not appear in any of these runs.

Continue with the [offline rent receipt and deposit](05-offline-rent-payment-and-deposit.md), [manual check](06-paid-repair-bill-and-register.md), [November financial reports](07-november-financial-reports.md), or [owner packet preview](08-november-owner-packet.md). Keep the owner packet limited to the original property.
