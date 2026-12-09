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

## Still to verify

- **Tenant ledger and bank:** $1,200 charge, $750 offline payment, $450 receivable and the $750 deposit.
- **Paid expense and reporting:** separate $150 repair, then Income Statement Detailed, Balance Sheet and the property expense view.
- **Owner packet:** build and preview the test packet; verify test-only sharing separately.
