# Lesson 9: Reconcile a bank statement manually

**Verified and completed in the Buildium trial:** The December 2–8, 2026 statement ended at **$1,600.00**. Buildium matched the statement to **$1,600.00** cleared, with **no difference**, and carried **check 9002 ($50.00)** as outstanding. The register correctly showed **$1,550.00**.

[Open the mock bank statement](../samples/lesson-09-mock-bank-statement.pdf). Before looking at the screenshots, use the statement and the register to decide which entries cleared.

## 1. Set up and review the practice register

Use **Accounting → Banking → Add bank account** to create an unlinked checking register called **Reconciliation Practice [TRAINING]**. Leave routing and account numbers blank. Do not connect a bank feed, enable ePay, print or mail checks, or use the accounts from earlier lessons. If the practice account or any of these entries already exists, verify it rather than duplicating it.

On **Transactions → Record other transaction → Deposit**, record a **December 1** company-level **$1,000.00** entry offset to **Opening Balance Equity**, with the memo `[TRAINING] Opening balance`. On this new account, the first reconciliation starts at **$0.00**. Reconcile the **December 1** baseline first: statement deposits **$1,000.00**, ending balance **$1,000.00**, only the opening entry selected. Finish when the cleared and statement balances match. This is a documented opening entry, not a plug for the December 8 reconciliation.

Record the following company-level entries in the same practice account. The deposit uses **Record other transaction → Deposit** with **Other Income** as the training offset. The checks use **Record check**, a sample vendor, **Repairs**, and only **Save**. These are bookkeeping entries; no checks are issued.

| Date | Reference | Register entry | Memo |
| --- | --- | ---: | --- |
| Dec 3 | Deposit | +$750.00 | `[TRAINING] Statement deposit` |
| Dec 4 | Check 9001 | −$150.00 | `[TRAINING] Cleared check` |
| Dec 7 | Check 9002 | −$50.00 | `[TRAINING] Outstanding check` |

On **Transactions**, use **All** for property/company scope; **Properties only** hides these company-level entries. Verify all four rows and the **$1,550.00** final balance before reconciling.

[1. Starting register](../screenshots/manual-reconciliation/01-register.jpg)

## 2. Enter the mock statement

Open **Accounting → Banking → Reconciliation Practice [TRAINING] → Reconciliations → Reconcile manually**. Enter the statement ending date **12/8/2026**, checks and withdrawals **$150.00**, deposits and additions **$750.00**, and ending balance **$1,600.00**. Verify that the opening **$1,000.00** carries forward from the completed December 1 baseline. Select **Start**.

[2. Statement setup](../screenshots/manual-reconciliation/02-statement.jpg)

## 3. Match only what the statement shows

Select the **Dec 3 $750 deposit** and **check 9001 for $150**. Leave **check 9002 for $50** unchecked; it does not appear on the mock statement. The cleared ending balance is **$1,600.00**, the same as the statement. The trial replaces the difference panel with **You did it!** when the difference reaches zero. Confirm the unchecked row before selecting **Finish**.

[3. Two cleared items and one unchecked check](../screenshots/manual-reconciliation/03-cleared.jpg)

## 4. Verify the completed result

Open **Completed reconciliations → 12/8/2026**. Verify **$1,600.00 ending balance**, **$50.00 uncleared checks**, **$0.00 uncleared deposits**, and **$1,550.00 book balance**. Check **Uncleared transactions** for **9002**. Do not undo the completed reconciliation to practice again.

[4. Completed reconciliation and outstanding check](../screenshots/manual-reconciliation/04-completed.jpg)

**Explain it back:** The bank has not posted check 9002, but Buildium already recorded it. The bank statement is right at **$1,600.00** and the register is right at **$1,550.00**: **$1,600.00 − $50.00 = $1,550.00**. Clearing that check just to make the book and bank balances equal would be incorrect.
