# Lesson 14: Create a rental property and unit, then verify a property file

**Completed in the staff trial.** This fills the creation and file-handling gaps from [Lesson 11](11-rentals-property-unit-lease-tenant-owner.md). Use the fictional **Juniper Workshop [TRAINING]** example, not an existing tenant's property. The exercise creates one property with two vacant units and stores one training file without sharing it.

## 1. Create the property and first unit

1. Open **Rentals → Properties → Add property**. The green **Add property** control is above the directory.
2. Under **Property type**, choose **Multi-Family** from the **Residential** group. This path exposes the initial **Enter units** section. The form starts with one unit.
3. Fill **Street address**, **City**, **State**, **Zip**, and **Country**. The trial example uses the fictional street line **1400 Training Sample Way**, **Louisville**, **KY**, **40202**, **United States**. Extra address lines are blank. The form uses the street line as its initial property name as you enter the address. Click the pencil next to that name, enter **Juniper Workshop [TRAINING]**, and confirm the name.
4. Scroll down. No rental owner was added. **Operating account** is required; use an existing, approved **trial** bookkeeping account only. The exercise selected the existing **Trust account** record under Operating account. No bank was connected, no account was added or changed, and no funds moved. Leave **Deposit trust account**, **Property reserve**, and optional **Manager** unchanged.
5. Under **Enter units**, keep the default **Unit number 1**. Verify the unit address includes **- 1**. Leave rooms, photos, and **Add lease** untouched. Click **Create property** once. Buildium opens the new property's **Summary**; verify the name and **Units (1)**. Do not click Create again if the result is still loading.

Screens: [Rentals menu](../screenshots/add-property-unit/01-rentals-menu.png) · [Properties](../screenshots/add-property-unit/02-properties.png) · [Blank form](../screenshots/add-property-unit/03-property-default.png) · [Property types](../screenshots/add-property-unit/04-property-type.png) · [Address](../screenshots/add-property-unit/05-property-address.png) · [Operating account picker](../screenshots/add-property-unit/06-operating-account-options.png) · [Name and address](../screenshots/add-property-unit/07-property-name-address.png) · [Completed account section](../screenshots/add-property-unit/08-property-ready.png) · [Lower form and Create property button](../screenshots/add-property-unit/08b-property-lower-form.png) · [Saved Summary](../screenshots/add-property-unit/09-property-saved.png).

The lower form screenshot is from a separate, unsaved walkthrough of the same form. It was canceled in the trial and did not add another property.

## 2. Add a second unit and check both rows

1. On the new property, open **Units (1) → Unit list → Add unit**. Check that the heading names **Juniper Workshop [TRAINING]** before entering data.
2. Set **Unit number (required)** to **2**. The form inherited the property address; the visible unit address updated from the base address to **1400 Training Sample Way - 2**. Leave market rent, size, rooms, description, and amenities unchanged.
3. Scroll to **Create unit**. Use it rather than **Add another unit**. Buildium opens Unit 2's details and displays it as **Vacant**. No lease or listing was added.
4. Go back to **Units (2) → Unit list**. Verify **1** and **2** each have their own row under the same property and neither shows a tenant.

Screens: [One unit and Add unit](../screenshots/add-property-unit/10-unit-entry.png) · [Blank unit form](../screenshots/add-property-unit/11-unit-default.png) · [Unit 2 and inherited address](../screenshots/add-property-unit/12-unit-filled-top.png) · [Create unit review](../screenshots/add-property-unit/13-unit-ready.png) · [Saved vacant unit](../screenshots/add-property-unit/14-unit-saved.png) · [Both saved units](../screenshots/add-property-unit/15-units-readback.png).

[Property and unit walkthrough (MP4)](../screenshots/add-property-unit/walkthrough.mp4) · Edited sequence of trial screenshots, not a continuous screen recording.

## 3. Upload one file from the property

1. Open the **Files** tab on the **property** (not the Files section inside Unit 2). Confirm you see the property name and **Upload file**. The new property's file list starts empty.
2. Open **Upload file → Browse** and select [TRAINING-FILES-014.txt](../samples/TRAINING-FILES-014.txt). The dialog also offers drag and drop. Wait for the row to show the exact file title and **Uncategorized**. Enter the description: `[TRAINING] Verify this file from the property and All files.`
3. Click **Save**, not **Save and share**. Wait for the dialog to close and the row to appear. Verify the title, description and category; **Sharing** is blank. Do not send, publish, or set external access for this exercise.

Screens: [Empty Property Files](../screenshots/property-files/16-property-files-entry.png) · [Upload dialog](../screenshots/property-files/17-upload-default.png) · [File selected](../screenshots/property-files/18-upload-ready.png) · [Ready to save without sharing](../screenshots/property-files/19-upload-ready-description.png) · [Saved property file](../screenshots/property-files/20-property-file-saved.png).

## 4. Find the same row in All files and verify the download

1. Open **Files → All files** in the sidebar. The landing page is titled **Files**. Set **Location → Rental**. In the trial, that filter left one match. Confirm the title and description match the property file, the location says **Juniper Workshop [TRAINING] / Rental**, and **Sharing** is still blank.
2. Open the row's **…** menu and choose **Download**. Do not choose **Email** or **Delete**. Open the downloaded file and confirm that it includes **Reference: FILES-014**.
3. For handoff verification, the downloaded file was **124 bytes** and matched the original byte for byte. Both SHA-256 hashes were `78cced8ce7b45674bc6f70326404b09db450665849dd937b2100960e1ba14df2`. Reloading All files still showed the same rental row.

Screens: [Files menu](../screenshots/property-files/21-files-menu.png) · [Matching All files row](../screenshots/property-files/22-all-files-result.png) · [Download action](../screenshots/property-files/23-file-actions.png) · [Row after reload](../screenshots/property-files/24-download-readback.png).

[Property file walkthrough (MP4)](../screenshots/property-files/walkthrough.mp4) · Edited sequence of trial screenshots, not a continuous screen recording.

## Staff workflow checklist

Chrome in the Buildium staff trial, default 100% zoom. Screens are full app viewports (1,348 × 926 or 1,363 × 936 pixels); the clips preserve the app layout and add step captions. The account hostname, staff identity and banking identifiers are hidden.

| Role | Starting record | Click path | Expected and observed result | Evidence | Remaining gap |
| --- | --- | --- | --- | --- | --- |
| Staff | Rentals directory; no Juniper property | Rentals → Properties → Add property → Create property | Saved Multi-Family property opens on Summary with Unit 1. | [Property sequence, 01–09](../screenshots/add-property-unit/) | Alternate property types and required-field error variants not exercised. |
| Staff | Juniper Workshop, one unit | Units (1) → Unit list → Add unit → Create unit | Opens vacant Unit 2; revisiting the unit list shows 1 and 2. | [Unit sequence, 10–15](../screenshots/add-property-unit/) | Bulk unit creation and listing publication not exercised. |
| Staff | Juniper Workshop, no property files | Property Files → Upload file → Browse → Save | One property file saved; no sharing indicator. | [Upload sequence, 16–20](../screenshots/property-files/) | File sharing, category editing and access permissions not exercised. |
| Staff | Saved synthetic file | Files → All files → Location: Rental → row … → Download | Matching row survives reload; downloaded bytes equal the uploaded sample. | [Readback sequence, 21–24](../screenshots/property-files/) | No email, sharing, deletion or external recipient test. |

Further reading: [Add a rental property](https://help.buildium.com/hc/s/article/How-do-I-add-a-rental-property-1557495011111) · [Search and manage files](https://help.buildium.com/hc/s/article/File-management-improvements).
