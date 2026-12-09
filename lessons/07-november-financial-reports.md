# Lesson 7: Check the November close in seven reports

**Verified in the Buildium Sandbox.** These reports use the original sample property. For period reports use **Nov 1–30, 2026**; for balance and aging reports use **As of Nov 30, 2026**. No new transactions were posted for this lesson.

## Start with the four practice entries

| What to trace | Cash-basis effect | Accrual-basis effect |
| --- | ---: | ---: |
| TRAINING-05 November rent | $750 received | $1,200 charged |
| MC-101 repair | $150 paid | $150 billed |
| MC-102 repair | $0 paid | $75 billed |
| **Training profit contribution** | **$600** | **$975** |

The $750 bank deposit records the receipt already entered. Do not count it as a second income item. The training entries also leave **$450 receivable**, **$75 payable**, and **$600 more cash**. They do not describe every transaction on the sample property.

## 1. Income Statement Detailed: compare the same dates on Cash and Accrual

Open **Reports → Individual reports → Income statement detailed**. Select the sample property and **Last Month**, checking that **From** and **To** show Nov 1 and Nov 30. For **Cash**, use the detail rows to find the Nov 5 **$750 receipt** and Nov 12 **$150 check**. The whole property showed **$2,950.00 rent income**, **$854.05 total expense** and **$2,095.95 net income**.

Switch to **Accrual** without changing the property or dates and select **Run report** again. The rent detail shows the Nov 1 **$1,200 charge**, not the receipt. Repairs lists the Nov 8 **$150 MC-101** and Nov 18 **$75 MC-102** even though only one bill was paid. The whole property showed **$3,450.00 rent income**, **$3,490.00 total income** (including $40.00 of seeded late fees), **$225.00 expenses** and **$3,265.00 net income**. Treat the difference between the all-property totals as a mix of training and other activity, not as an isolated exercise result.

[Cash filters](../screenshots/november-close/01-cash-filters.jpg) · [Cash transaction detail](../screenshots/november-close/03-cash-detail.jpg) · [Accrual filters](../screenshots/november-close/04-accrual-filters.jpg) · [Accrual transaction detail](../screenshots/november-close/06-accrual-detail.jpg)

## 2. Balance Sheet: check the point-in-time balances

Open **Balance sheet → As of → Custom date → 11/30/2026** and choose **Accrual**. This property's report showed **$14,140.00 Accounts Receivable**, including TRAINING-05's $450.00; **$75.00 Accounts Payable**, traced to MC-102; and cash accounts of **$6,495.95 operating** (named **Trust account** in this sandbox) plus **$2,250.00 security deposit cash**. The sheet balanced: **$22,885.95 assets = $2,325.00 liabilities + $20,560.95 equity**.

[Balance Sheet filters](../screenshots/november-close/07-balance-sheet-filters.jpg) · [Balance Sheet details and tie-out](../screenshots/november-close/09-balance-sheet-detail.jpg)

## 3. Cash Flow Statement: reconcile beginning to ending cash

Open the standalone **Cash flow statement**. Use the same property, all units including Property Level, Nov 1–30, **Month** and **Cash**. The statement showed **$6,650.00 beginning cash + $2,095.95 net increase = $8,745.95 ending cash**. Ending cash agrees with the two bank accounts on the Balance Sheet. It is not the `$600` training contribution. The [earlier read-only run](03-priority-report-click-through.md#2-standalone-cash-flow-statement-find-the-ending-cash) showed $8,145.95 ending cash; the rerun was **$600.00 higher**, matching the recorded receipt less the check.

[November Cash Flow result](../screenshots/november-close/13-cash-flow-november.jpg)

## 4. Rent Roll: confirm the open lease balance

Run **Reports → Rent roll** for **TRAINING-05**, as of **11/30/2026**, with **Outstanding** selected. In Details, scroll right to **Balance Due**. The unit showed **$450.00**. The **Rent** field is zero because the training lease used a manual charge rather than a recurring rent schedule.

[Rent Roll filters](../screenshots/november-close/14-rent-roll-filters.jpg) · [Balance Due](../screenshots/november-close/16-rent-roll-balance-due.jpg)

## 5–6. Receivables and payables aging: tie the summaries to the records

- **Delinquent tenants:** Same property and unit, **Active**, cutoff Nov 30. The **$450.00** lease balance was entirely in **0–30 days**. [Verified receivables result](../screenshots/tenant-payment/09-aging-result.jpg)
- **Unpaid bills by property:** Same property and vendor, cutoff Nov 30. **MC-102** was the only result, **$75.00 in 1–30 Days**. **MC-101** was excluded because the manual check was dated Nov 12. [Verified payables result](../screenshots/paid-bill/09-november-unpaid-report.jpg)

## 7. Property expense detail: include Property Level

Open **Income statement by unit**. Select the sample property, choose **Property Level** in **Unit**, choose **Repairs** in **Accounts**, and run the same November period. The actual **Accrual Repairs subtotal was $225.00**, matching the two bills. The actual **Cash subtotal was $754.05**, which included the **$150.00 training check** and **$604.05 of pre-existing repair checks**. Use the detailed P&L to identify the transactions behind the totals. Filtering to TRAINING-05 alone would omit both shared repairs.

[Repairs filters](../screenshots/november-close/10-repairs-filters.jpg) · [Accrual subtotal](../screenshots/november-close/11-repairs-accrual-result.jpg) · [Cash subtotal](../screenshots/november-close/12-repairs-cash-result.jpg)
