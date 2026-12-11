# Lesson 17: Draft an email and review its recipients

**Practice result:** One staff-trial draft was saved automatically and reopened. No email was sent or scheduled. The only addressee selection was **Juniper Workshop [TRAINING]**. Buildium showed **To: 1 Property**, not one person. No individual Juniper recipient was available for this exercise, and **Send** stayed disabled.

## 1. Open the email composer

1. In the left sidebar, open **Communication → Emails**. The Emails screen includes **Threads**, **Sent**, **Scheduled**, and **Drafts**.
2. Select **Compose email**. Review **From** and enter `[TRAINING] COMM-017 | Juniper supply checklist` in **Subject**.
3. Write: “Training exercise only. Review the fictional supply checklist for Juniper Workshop, Unit 2. No action is needed.” **Full Screen** makes it easier to review the draft.

![Communication menu](../screenshots/communication/01-communication-menu.png)
![Emails workspace with unrelated messages masked](../screenshots/communication/02-emails-drafts.png)
![Training subject and message in the composer](../screenshots/communication/03-compose.png)

## 2. Review the audience

1. Click **To**. The **Recipient list** initially shows **Individual**, which asks for a recipient category. For this exercise choose **Property** instead.
2. Search for `Juniper`, check only **Juniper Workshop [TRAINING]**, then click **Save** in the recipient picker. This saves the selection into the draft. It does not send anything.
3. The **To** line shows a property chip. There was no individual recipient shown for Juniper, so none was added. Leave alternate addresses and Bcc off. Do not substitute a real contact or another property.

![Individual mode asks for a category](../screenshots/communication/04-recipient-modes.png)
![Only Juniper checked](../screenshots/communication/06-juniper-selected.png)

## 3. Attach the practice file

1. Open the attachment menu beside **Send** and select **Attach file from Buildium**.
2. The first search for the filename produced **0 results** under the initial **Account** association. In **Associated with**, change the filter to **Rental** and search `TRAINING-FILES-014`.
3. Verify the row is **TRAINING-FILES-014.txt** at **Rental (Juniper Workshop [TRAINING])**. Check the row and click **Upload files** inside the picker. This attaches the existing training file to the draft; it does not email the file.
4. Review the property chip, subject, message body, and attachment together in the composer. No separate message preview was shown in this flow. **Send** is a separate control and was not clicked.

![Attachment sources beside the Send control](../screenshots/communication/08-send-options.png)
![Empty file search with the initial association](../screenshots/communication/09-attachment-picker.png)
![File found after selecting Rental](../screenshots/communication/10-rental-file-search.png)
![Composer review with property, message, attachment and disabled Send](../screenshots/communication/11-juniper-draft-with-attachment.png)

## 4. Verify the draft after reloading

1. Wait for **Draft saved**. This composer saved automatically; there was no separate **Save draft** button.
2. Close the composer. Open **Drafts**, reload the page, then open the row with the exact training subject. The row shows **To: 1 Property**.
3. Check that the subject, Juniper selection, message and `TRAINING-FILES-014.txt` all reopen. **Send** remained disabled. Leave the draft unsent.

![Draft saved status in composer](../screenshots/communication/13-autosaved-composer.png)
![Training draft found in Drafts after reload](../screenshots/communication/14-draft-list-after-reload.png)
![Reopened unsent draft with its attachment](../screenshots/communication/15-reopened-draft.png)

**Check for understanding:** Does “1 Property” mean one person will receive the email? No. It counts the property selection, not the people on its distribution list. Verify the actual audience before sending any live message.
