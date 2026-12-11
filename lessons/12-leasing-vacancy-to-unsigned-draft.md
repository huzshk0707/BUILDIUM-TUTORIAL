# Lesson 12: Prepare a vacant unit for leasing, from prospect to unsigned lease review

**Goal:** Follow Cedar Court Unit 1 from the unlisted grid through an internal prospect, applicant and unsigned lease review. Recognize the controls that can publish, screen, email, sign or activate a lease.

**Starting records:** **Cedar Court [TRAINING]**, vacant Unit **1**, from [Lesson 11](11-rentals-property-unit-lease-tenant-owner.md). This walkthrough created one fictional **Cedar Leasing [TRAINING]** prospect and one staff-entered applicant of the same name. Check for those records before repeating any Save. The prospect and applicant were created separately; automatic conversion was not tested.

## 1. Prepare listing details without posting

1. Select **Leasing → Listings → Unlisted units**. Choose **Cedar Court [TRAINING]** in the property filter. Check for one **Vacant** row.
2. Select **List unit** on that row. You reach Unit 1’s **Listing details**. **Post listing** is a separate control; do not use it. **Rent (required)** and **Available (required)** belong to the posting panel. No channel or syndication setting needs to change.
3. Under **Unit details**, select **Edit** and retain the original training description. The verified addition was **Sample leasing walkthrough.** Select the **Save** inside that panel, not **Post listing**. Verify the text underneath Unit details. This saved unpublished unit details; the trial did not show a separate draft-listing status.

[Vacant row](../screenshots/leasing-vacancy-to-draft/02-unlisted-grid.png) · [Listing details and posting controls](../screenshots/leasing-vacancy-to-draft/03-listing-details.png) · [Unit details before Save](../screenshots/leasing-vacancy-to-draft/04-listing-edit.png) · [Saved unpublished details](../screenshots/leasing-vacancy-to-draft/05-listing-saved.png)

## 2. Record and associate a prospect

1. Open **Leasing → Prospects → Add prospect**. Enter first name **Cedar**, last name **Leasing [TRAINING]**, subject **[TRAINING] Cedar Court Unit 1** and a brief internal comment. The form required an email when no phone was entered. The fixture uses `cedar-leasing-training@example.invalid`, a deliberately non-deliverable address. Do not use real contact information.
2. Select **Save**. On the prospect profile, **Property requests** initially shows **No property selected** and the request status **New**. If the pre-selected property filter hides unassigned prospects, look up the existing prospect rather than creating another one.
3. Open the request’s **More options → View details**. In **More details → Listing summary**, select **Add**, then choose **Cedar Court [TRAINING]** and **Unit 1**. Buildium warns that the property can't be changed for this request after Save. Double-check both selections, then save once. The request heading changes to **Cedar Court [TRAINING] - 1**. Leave **Invite to apply**, scheduling and contact actions untouched.

[Prospect form](../screenshots/leasing-vacancy-to-draft/06-prospect-form.png) · [Training prospect before Save](../screenshots/leasing-vacancy-to-draft/07-prospect-before-save.png) · [New unassigned request](../screenshots/leasing-vacancy-to-draft/08-prospect-saved.png) · [Unit association before Save](../screenshots/leasing-vacancy-to-draft/09-link-request.png) · [Request linked to Unit 1](../screenshots/leasing-vacancy-to-draft/10-request-saved.png)

## 3. Create and review a staff-only applicant

1. From **Search Buildium**, search **Cedar Court** and open the **Cedar Court [TRAINING] - 1** unit result. In **Rental applications**, click **Create applicant**.
2. Enter first name **Cedar**, last name **Leasing [TRAINING]**, and leave email and phone empty. **Email link to online rental application** was unchecked and disabled. Click **Create applicant**. Verify the applicant header is tied to Cedar Court Unit 1 and the status is **Undecided**.
3. Open **Application**. The page says no rental application is associated. This is an applicant record, not a completed application. **Manually enter application details** opens an acknowledgement that automated screening may be ordered when the name and email are provided. Close it without acknowledging or submitting. Leave all application, fee, screening and move-in checklist items unchanged.
4. For this fictional exercise only, use the status picker to change **Undecided → Approved**. Verify the label. This tests the training status transition and makes the record available in the approved-applicant picker. It is not screening, application review, or a real approval.

[Blank applicant form](../screenshots/leasing-vacancy-to-draft/11-applicant-form.png) · [Contact fields empty, no email link](../screenshots/leasing-vacancy-to-draft/12-applicant-before-save.png) · [Applicant Summary and checklist](../screenshots/leasing-vacancy-to-draft/13-applicant-saved.png) · [No submitted application](../screenshots/leasing-vacancy-to-draft/14-application-tab.png) · [Automated-screening warning](../screenshots/leasing-vacancy-to-draft/15-manual-application-gate.png) · [Approved status on the dummy record](../screenshots/leasing-vacancy-to-draft/17-applicant-approved.png)

## 4. Assemble the unsigned form and stop at Save

1. Open **Shortcuts → Add lease**. The form starts at **Signed** in the trial. Select **Unsigned** first and verify the heading changes to **Add draft lease**.
2. Select **Cedar Court [TRAINING]**, **Fixed**, start **1/1/2027** and end **12/31/2027**. Leave money and payment-related fields unchanged.
3. Select **Add approved applicant, tenant or cosigner → Choose existing tenant or applicant**, search **Cedar Leasing**, and check the row showing **Approved applicant** and **Cedar Court [TRAINING] - 1**. Verify **1 selected**, then click **Add tenant** in this picker. The approved applicant card now appears on the form; this picker action did not save or activate a lease.
4. Stop at the **Move-in charges** notice: Buildium says saving a draft can send a separate **Applicant Center** welcome email. **Resident Center Welcome Email: off** is not the same setting. Neither **Save** nor **Save and prepare eSignature** was clicked. Saving an applicant-linked draft and checking its row in the Draft leases list require a separately approved controlled email test.

[Default Signed state](../screenshots/leasing-vacancy-to-draft/18-draft-form.png) · [Approved applicant selection](../screenshots/leasing-vacancy-to-draft/19-approved-picker.png) · [Unsigned form, attached applicant, and warning](../screenshots/leasing-vacancy-to-draft/20-draft-review.png) · [Bottom controls: stop here](../screenshots/leasing-vacancy-to-draft/21-last-step.png)

| Starting screen → action | Observed result |
| --- | --- |
| Unlisted units → List unit → Unit details → Save | Inline details updated; **Post listing** remained separate. |
| Prospects → Add prospect → Save | Prospect detail opened with one new, unassigned property request. |
| Request details → Listing summary → Add → Save | Request heading changed from **No property selected** to **Cedar Court [TRAINING] - 1**. |
| Unit → Create applicant | Separate applicant record opened with **Undecided** and its own Application and Screening tabs. |
| Application → Manually enter application details | Acknowledgement dialog opened; no application was submitted. |
| Add lease → Unsigned → Add approved applicant… | Lease heading changed and the applicant card was attached to an unsaved form. |

## Follow-up: Save and reopen evidence

**Status: pending approval.** The existing approved applicant is **Cedar Leasing [TRAINING]**, **Cedar Court [TRAINING]**, **Unit 1**. The reviewed lease is **Unsigned**, **Fixed**, **January 1 through December 31, 2027**. Leave the form unsaved. Do not use the earlier prospect's non-deliverable address for this test. Turning off the Resident Center welcome email does not authorize the separate Applicant Center email.

After explicit approval for the possible Applicant Center welcome email to a verified controlled test address:

1. Verify the same approved applicant, property, unit, dates, and **Unsigned** selection. Use **Save** once, not **Save and prepare eSignature**.
2. Open **Leasing → Draft leases**. Find the saved row, reload, and reopen that same row without saving again.
3. Capture the list row and the reopened applicant, property, unit, lease dates, and exact displayed status. Keep the lease unsigned and do not send a signature request or activate it.

Do not claim the row or its displayed status was verified while the gate is pending. Hold data export for the collection pass after the remaining capture review.

**Finish check:** Fiza can find the unit on **Unlisted units**, show the linked prospect request and the separate Approved training applicant, and explain why the lease review stops before Save. No listing was posted or syndicated, no screening or application email was triggered by an explicit send action, and no lease was saved, signed or activated.
