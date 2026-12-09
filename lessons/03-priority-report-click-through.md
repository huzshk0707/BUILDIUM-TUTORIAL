# Buildium reports: Rent Roll, Cash Flow and Unpaid Bills

**Verified in the trial:** report discovery, controls, and the observed outputs below. These are full app views with identifying text covered, with a few close-ups for controls. Screens show the existing demo records; they do not show transactions posted for the practice exercise.

## 1. Rent Roll: find the report and see what’s owed

1. Open **Reports → Individual reports**. Search `rent roll` and choose **Rent roll**. This is the dated report; **Rentals → Rent roll** is the working lease list.
2. On the report, verify **Properties or company**, **As of**, and lease filters. The observed form started with **Outstanding** selected and **Zero** and **Credit** unselected. Include the latter two only if you need those leases in the output.
3. Select **Run report**. The output appears below the form. Open **Details** for individual leases; open **Summary** for totals and property/bedroom groupings.
4. Return to **Details**. Scroll the report table horizontally. **Balance Due** is at the right, after **Prepayments**; it is not the same as rent, charges or deposits held.

[Catalog](../screenshots/priority/19-full-report-catalog.jpg) · [Search result](../screenshots/priority/20-full-rent-roll-search.jpg) · [Full form with Run report](../screenshots/priority/21-full-rent-roll-form.jpg) · [Details and sample row](../screenshots/priority/22-full-rent-roll-details.jpg) · [Summary](../screenshots/priority/23-full-rent-roll-summary.jpg) · [Details scrolled right](../screenshots/priority/24-full-rent-roll-balance-due.jpg) · [Balance Due close-up](../screenshots/priority/38-balance-due-close.jpg) · [Working Rent Roll list](../screenshots/priority/28-full-working-rent-roll.jpg)

## 2. Standalone Cash Flow Statement: find the ending cash

1. Search `cash flow`. The trial listed **Cash flow statement** and **Cash flow statement consolidated**. Open the standalone report.
2. Under **Properties or company**, select the sample property. Check **Unit**; include **Property Level** as well as the units when reviewing the whole property.
3. Set **Date range** to **Last Month** if the displayed dates show the intended month. For this capture it showed **Nov 1–30, 2026**. Choose **Month** under **Interval** and check the **Accounting basis**. The trial offered **Cash** and **Accrual**; this run used Cash.
4. Click **Run report**. Below the form, find **Net increase (decrease) in cash**, **Cash as of period start**, and **Cash as of period end**. In this independent demo run, $6,650.00 + $1,495.95 = **$8,145.95**. Do not use those numbers as the answer key for the lease exercise.

[Search results](../screenshots/priority/29-full-cash-search.jpg) · [Initial filter layout](../screenshots/priority/03-cash-flow-default.jpg) · [Property picker](../screenshots/priority/31-full-cash-property.jpg) · [Date range](../screenshots/priority/32-full-cash-date.jpg) · [Interval choices](../screenshots/priority/06-cash-interval.jpg) · [Unit choices](../screenshots/priority/07-cash-unit.jpg) · [Ready to run](../screenshots/priority/33-full-cash-ready.jpg) · [Result and ending cash](../screenshots/priority/34-full-cash-result.jpg)

## 3. Unpaid Bills by Property: check what was owed at a cutoff

1. Search `unpaid bills` from the report catalog. Select **Unpaid bills by property**, not the **Bills** management list or the vendor-grouped report.
2. Select the property and a test **Vendor**. Use **As of → Custom date** and verify **Nov 30, 2026** after entering it. Filters can persist or reset between reports; read them before running.
3. Review **Include**. The trial showed **Inactive properties**, **Only include properties where bills exceed ending cash balance**, **Ending cash balance**, and **Available cash balance**. Optional **Add filters** exposed **Aged amounts** and **Total amount**.
4. Select **Run report**. The trial returned no results for this property and vendor at the November cutoff. This proves the route and empty state, not that the property has no unpaid bills across every vendor or date.
5. For PDF, use **Export → PDF - Portrait (.pdf)** or **PDF - Landscape (.pdf)**. This trial opened an **Export report** preview rather than a separate report-format field on the form. For the empty selection, **Export** stayed disabled, so no PDF was generated.

[Search results](../screenshots/priority/35-full-unpaid-search.jpg) · [Vendor picker](../screenshots/priority/12-unpaid-vendor.jpg) · [Cutoff choices](../screenshots/priority/14-unpaid-as-of.jpg) · [Include choices](../screenshots/priority/13-unpaid-include.jpg) · [Add filters](../screenshots/priority/15-unpaid-add-filters.jpg) · [Full result and filters](../screenshots/priority/37-full-unpaid-result.jpg) · [PDF format menu](../screenshots/priority/18-unpaid-pdf-menu.jpg) · [Export preview with no matching bills](../screenshots/priority/18b-unpaid-export-preview.jpg)

## Banking context

[Full Accounting menu](../screenshots/priority/25-full-accounting-menu.jpg) · [Transactions with one existing sample register row](../screenshots/priority/26-full-banking-transactions.jpg) · [Reconciliations with a completed history row](../screenshots/priority/27-full-reconciliation-history.jpg)

## Next: one practice month

Use **$1,200 rent, a $750 offline payment, and $450 still owed** for the same fictional lease. The non-rent parts of the exercise can use separate example repair bills: $150 paid and $75 unpaid. If there are no opening balances, other transactions, fees, or owner draws and the $750 is recorded and deposited:

| Check at November 30 | Expected |
| --- | ---: |
| Tenant balance or accounts receivable | $450 |
| Accounts payable | $75 |
| Ending bank cash / cash-basis net income | $600 |
| Accrual-basis net income | $975 |
| Balance sheet | $1,050 assets = $75 liabilities + $975 equity |

Those are the exercise’s expected totals, not observed entries in the trial. The lease posting, vendor bills, populated payables export, and owner packet need their own verification.
