# Lesson 5: Record an offline rent payment and deposit it

**Verified in the Buildium Sandbox.** This uses **TRAINING-05**, a separate practice unit on the same sample property as the unpaid bill **MC-102**. No real money moved, no receipt was printed or emailed, and MC-102 was not changed.

| Cross-check | Result |
| --- | ---: |
| Nov 1 Rent Income charge | $1,200.00 |
| Nov 5 offline Check receipt | $750.00 |
| Nov 6 bank-register deposit for that same receipt | $750.00 |
| Lease balance after the deposit | $450.00 |
| Nov 30 Delinquent tenants, 0–30 days | $450.00 |

## 1. Start at the lease ledger

Open **Rentals → Rent roll**, select **TRAINING-05**, then **Financials → Ledger**. Look for the Nov 1 rent charge before adding anything. This was an empty training lease, so one **$1,200.00** charge was posted to **Rent Income** dated **11/1/2026**. The starting balance matched the charge.

[Charge preview](../screenshots/tenant-payment/00-rent-charge-before-save.jpg) · [Starting ledger](../screenshots/tenant-payment/01-starting-ledger.jpg)

## 2. Record the offline receipt

Click **Receive payment**. Set **Date** to **11/5/2026**, **Amount** to **$750.00**, and **Payment method** to **Check**. Confirm under **Apply payment to balances** that the full $750.00 goes to **Rent Income**, with nothing assigned elsewhere. Leave **Print receipt** and **Email receipt** off. If the bottom of the form is below the viewport, scroll to **Save payment** and save once.

[Completed payment form before Save](../screenshots/tenant-payment/02-receipt-before-save.jpg)

## 3. Read the saved receipt and new balance

The first ledger view after saving showed a single **Manual check payment successful** row for **$750.00** and a **$450.00** balance. Open the row and verify **11/5/2026**, **Check**, and the $750.00 allocation to Rent Income. The ledger shows the amount in parentheses because the receipt reduces what the tenant owes.

[First ledger screen after Save](../screenshots/tenant-payment/03-receipt-after-save.jpg) · [Saved receipt detail](../screenshots/tenant-payment/04-saved-receipt-details.jpg)

## 4. Select the existing receipt for deposit

Open **Accounting → Banking**. Choose the bank account listed as the property's **Operating Account**. In this seeded sandbox, that account is named **Trust account**; don't infer the operating account from its name in another portfolio.

Choose **Record deposit**, set the date to **11/6/2026**, and under **Undeposited payments** select only the **11/5/2026** receipt for **TRAINING-05** with the matching memo. Several other sample receipts had the same amount, so the amount alone wasn't a safe match. Verify **one undeposited payment** and a **$750.00** total. Leave printing off and choose **Save** once.

[Exact receipt selected before Save](../screenshots/tenant-payment/05-deposit-before-save.jpg)

## 5. Verify the bank-register row

Under **Transactions**, find the single **11/6/2026** deposit for **$750.00**. Open that row and check the deposit contains the Nov 5 receipt. The deposit records money already received; it does not give the tenant a second credit. The lease still shows **$450.00**. Other seeded activity was hidden in the capture.

[First register screen after Save](../screenshots/tenant-payment/06-deposit-first-screen.jpg) · [Saved deposit detail](../screenshots/tenant-payment/07-deposit-details.jpg) · [Lease ledger after deposit](../screenshots/tenant-payment/11-ledger-after-deposit.jpg)

## 6. Confirm aging at month-end

Go to **Reports → Individual reports → Delinquent tenants**. Select the same property and **TRAINING-05**, set **As of → Custom date → 11/30/2026**, and select only **Active** tenants. Leave the phone and email fields unchecked and click **Run report**. The row showed **$450.00 Total** and **$450.00 in 0–30 days**, with zero in each older bucket.

The practice lease used a single manual charge, not a recurring rent schedule. That is why **Current rent** in the report is zero even though the Nov 1 ledger charge was $1,200.00.

[Aging report filters](../screenshots/tenant-payment/08-aging-before-run.jpg) · [Aging headings and $450 result](../screenshots/tenant-payment/09-aging-result.jpg)

[Prior lesson: MC-102 remains unpaid](04-unpaid-vendor-bill-and-pdf.md)
