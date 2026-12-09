# Lesson 8: Generate and review the November owner packet

**Verified in the Buildium Sandbox:** generated, previewed, downloaded, and inspected. **Not shared.** The only recipient offered was the seeded owner, whose mailbox and portal access were not verified as controlled test destinations.

[Download the sanitized six-page Buildium export](../samples/november-owner-packet-sanitized.pdf) · [Dummy MC-101 invoice](../samples/MC-101-TRAINING-INVOICE.pdf)

## 1. Check the owner statement before putting it in a batch

From **Reports → Individual reports → Rental owner statement**, choose the original practice property. Set **Last Month** only after confirming **11/1/2026–11/30/2026**. The trial otherwise defaulted to a statement period ending Nov 14. Under **Include**, select **Transaction details**. Keep transaction display set to **Date** and run the report.

[Standalone statement filters](../screenshots/owner-packet/01-statement-filters.jpg) · [Statement page from the generated packet](../screenshots/owner-packet/15-sanitized-statement-page.png)

## 2. Keep one property in the batch

Open **Reports → Batched reports → Create → New**. The **Rental owners** view showed that this demo owner had three properties. To avoid producing a full-portfolio packet, choose **Rental properties** and select only the original practice property. The **Share** stage can still present the owner for that property.

Under **Select reports**, add **Rental owner statement**, followed by **Income statement detailed**. Under **Adjust filters**, set **both** reports to Nov 1–30. Keep **Transaction details** on in the owner statement and use **Cash** in the detailed income statement. The statement already lists the unpaid bill when the corresponding Include option is on. The P&L is separate, so the income statement nested in the owner statement can be omitted.

[Batch list](../screenshots/owner-packet/03-batched-report-list.jpg) · [One property selected](../screenshots/owner-packet/05-single-property-selection.jpg) · [Two reports](../screenshots/owner-packet/06-two-selected-reports.jpg) · [Both date filters](../screenshots/owner-packet/07-november-report-filters.jpg)

## 3. Attach the dummy invoice and generate

In **Add attachments**, use **Upload files** to add the dummy **MC-101** PDF. Assign it to the same property and place it **At the end of a batch**. In **Review batches**, confirm exactly one property and three items, in this order: owner statement, detailed P&L, invoice. Choose **Consolidated PDFs**, then select **Generate**.

[Invoice assigned](../screenshots/owner-packet/08-invoice-attached.jpg) · [Three items before generation](../screenshots/owner-packet/09-review-three-documents.jpg) · [Consolidated PDF option](../screenshots/owner-packet/10-consolidated-pdf-before-generate.jpg) · [Generating state](../screenshots/owner-packet/11-generated-batch.jpg)

## 4. Verify the file before sharing

When the batch is **Ready**, click **Preview** and **Download batch**. The ZIP contained exactly one PDF with six pages:

| Pages | What to check |
| --- | --- |
| 1–4 | Rental Owner Statement for only the original property, Nov 1–30. Ending cash is **$8,745.95**. Available for payment is **$6,020.95** after $2,250.00 of tenant deposits, $400.00 reserve, and **MC-102's $75.00**. |
| 5 | Income Statement Detailed on **Cash** basis for Nov 1–30. Find the **$750.00 rent receipt** and the **$150.00 MC-101 check**. The full property cash-basis net income is **$2,095.95**, including seeded transactions. |
| 6 | The dummy **MC-101** repair invoice, **$150.00**, marked **TRAINING SAMPLE / NOT PAYABLE**. |

The single-property packet does not include Cedar Court or **CC-201**. Check actual property lines instead of relying on an aggregate column titled **All properties**. On this export, that aggregate contains only the entity selected for the batch.

[Ready batch](../screenshots/owner-packet/12-ready-unshared.jpg) · [Sanitized sample PDF](../samples/november-owner-packet-sanitized.pdf)

## 5. Review the delivery gate

**Preview → Share** opens **Select recipients**. Check that the property and reports match. The trial says sharing emails the owner and makes the file available in the **Rental Owner Portal**. Only proceed with a known, authorized test recipient. The seeded recipient was left unchecked, no email was sent, and portal visibility was **not** tested. For an authorized test, verify the shared status and the same filename in **Owner Portal → Documents** after sending.

[Recipient review before any send](../screenshots/owner-packet/14-share-review-not-sent.jpg)


## 6. Verify delivery with a separate Cedar Court packet

The original six-page packet remains a preview example and was **not shared**. This separate test used only **Cedar Court [TRAINING]** and **Packet Test Owner [TRAINING]**.

1. In **Rentals → Rental owners → Add owner**, create the test owner with an authorized inbox you can open. Check only Cedar Court, then confirm **Properties (1)** on the new owner. On **Summary → Rental owner website → Send welcome email**, verify the test address and the **Rental Owner** role, then save. Use no tax ID or real owner information.
2. In **Reports → Batched reports → Create → New → Rental properties**, select only Cedar Court. Add only **Rental owner statement** and set **Nov 1–30, 2026**. Skip attachments. Review one property and one report, choose **Consolidated PDFs**, and generate. In **Preview**, verify `Cedar Court [TRAINING].pdf`.
3. Click **Share**. Select only the row for **Packet Test Owner [TRAINING] / Cedar Court [TRAINING] / Rental owner statement**. Select **Next**, retain the filename, and click **Share batched reports** once. Nothing was sent to the seeded owner.
4. In the batch list, verify the **Shared** indicator. This test recorded **Dec 9, 2026 at 2:25 p.m.** in Buildium’s display. The approved inbox received both the owner-account invitation and the **View new shared reports!** notification. The notification directs the owner to the portal; the manager-side owner **Files** tab showed `Cedar Court [TRAINING].pdf` under **Shared Reports**.
5. **Owner-side check remains unverified.** The manager-side **Sign in as user** control was disabled for this test owner. The matching PDF in the manager Files tab and the received email are evidence of sharing, not proof of what the owner can open. To complete the test, activate the test owner's account, sign in as that owner, open **Documents**, and verify and open the matching file. Keep the address, activation link, and credentials out of the public tutorial.

[Selected test recipient](../screenshots/owner-delivery/recipient.jpg) · [Shared indicator in batch list](../screenshots/owner-delivery/shared.jpg) · [Matching PDF in manager-side owner Files](../screenshots/owner-delivery/owner-files.jpg)

References: [Buildium's batch report availability](https://help.buildium.com/hc/s/article/Reports-available-for-batched-reporting) and [Rental Owner Statement](https://help.buildium.com/hc/s/article/Rental-owner-statement-1557494407490).
