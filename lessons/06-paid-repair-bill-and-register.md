# Lesson 6: Record a $150 repair bill and its manual check

**Verified in the Buildium Sandbox.** The same sample property and vendor were used for both bills. **MC-101** was marked paid by a sandbox manual check dated **11/12/2026**, and **MC-102** stayed unpaid. No check was printed or mailed and no real money moved.

## 1. Record MC-101

In **Accounting → Bills**, check both **Unpaid bills** and **Paid bills** for reference **MC-101** before entering anything. Use **Record bill** if it doesn't exist. Enter bill date **11/8/2026**, due date **11/15/2026**, and memo **[TRAINING] Kitchen sink repair — MC-101**. Choose the same sample vendor and property as MC-102, select **Property level**, use the **Repairs** account, and enter **$150.00**. Confirm markup is off.

After saving, confirm the reference in the **Ref No.** column, not just the memo. Buildium's reference field can take a moment to save its edited value, and the demo initially retained a different reference. The same bill was corrected and verified before payment; it was not entered twice.

[Review before saving the reference](../screenshots/paid-bill/01-bill-before-save.jpg) · [Saved bill](../screenshots/paid-bill/02-bill-after-save.jpg) · [Both bills unpaid before the check](../screenshots/paid-bill/03-both-unpaid.jpg)

## 2. Select exactly one bill for a manual check

From **Unpaid bills**, choose **Pay bills → by check**. Select the row for **MC-101** only. Keep **MC-102** unchecked. The trial assigns the property's operating account, named **Trust account** here. Verify it rather than assuming an account from its name. Enter **11/12/2026** as the pay date and confirm **Total payment: $150.00**.

Click **Prepare payment**. Verify one vendor, one check, the date, amount, bank account, and invoice reference in the memo. The trial formatted the check memo with the reference before the bill memo. For future captures, expand the check card if you need to set its memo explicitly. Leave **Queue check(s) for printing** unchecked, then use **Confirm payment** for the sandbox bookkeeping entry only.

[Only MC-101 selected](../screenshots/paid-bill/04-select-only-mc101.jpg) · [Check review before confirming](../screenshots/paid-bill/05-check-before-confirm.jpg)

## 3. Verify the paid and unpaid sides

- **First screen after confirming:** Buildium returned to **Unpaid bills**. Only **MC-102**, **$75.00**, remained in the filtered list.
- **Paid bills:** Find **MC-101** by reference. The row showed **11/12/2026**, **Paid**, and **$150.00**.
- **Accounting → Banking → operating account → Transactions:** Find the **11/12/2026** register row with **MC-101** and **$150.00** in the **Payment** column. Its register balance includes unrelated seeded activity.
- **Reports → Unpaid bills by property:** With the same property, vendor, and cutoff **11/30/2026**, only **MC-102** appeared. Its **$75.00** stayed in the **1–30 Days** column. MC-101 was absent because the check was dated before the cutoff.

[Unpaid bills immediately after confirming](../screenshots/paid-bill/06-first-screen-after-confirm.jpg) · [MC-101 in Paid bills](../screenshots/paid-bill/07-mc101-paid.jpg) · [$150 payment in the register](../screenshots/paid-bill/08-bank-register.jpg) · [November payables result](../screenshots/paid-bill/09-november-unpaid-report.jpg)

The two repair bills contribute **$150** to November cash-basis repairs and **$225** to November accrual-basis repairs. Those are the training entries, not the seeded property's full expense totals.
