# Buildium staff trial coverage map

Scope: the signed-in **staff trial** on December 9, 2026. This is the first app-wide navigation inventory, not an assertion that every page control has been exercised. The table separates menu presence from tested arrival and from completed workflows. Existing lesson links take precedence over duplicate walkthroughs.

- **Verified in trial:** the stated navigation or behavior was observed. It does not verify adjacent actions listed as visible.
- **Visible only:** a label or control appeared; its downstream result was not verified.
- **Blocked in trial:** a specific trial prompt prevented inspection.
- **Already covered in Lesson X:** use the existing evidence for that workflow.
- **Still to explore:** deeper controls, outcomes or roles still need a dedicated workflow pass.

| Area | Exact navigation path | Tab or control | What it does | Lesson or screenshot | Status |
| --- | --- | --- | --- | --- | --- |
| Staff shell | Dashboard | Sidebar in observed order | Dashboard → Rentals → Leasing → Accounting → Maintenance → Tasks → Communication → Calendars → Files → Reports → Analytics Hub → Add-on services → Shortcuts. | [Dashboard](../screenshots/dashboard-property-navigation/01-dashboard.png) | Verified in trial |
| Staff shell | Sidebar footer | Trial countdown; BUY NOW; Help & Support; Settings; Account | Shows trial time remaining; support, administration and profile menus expand. Purchase button not used. | [Dashboard](../screenshots/dashboard-property-navigation/01-dashboard.png) | Visible only |
| Dashboard | Dashboard | Tasks card title | Opened All tasks. Other card links still need independent click-through. | [Lesson 10](../lessons/10-dashboard-search-and-property-navigation.md) | Verified in trial |
| Dashboard | Dashboard | Outstanding Balances - Rentals; Renters Insurance; Overdue Tasks; Expiring Leases; Expiring Renters Insurance; Rental Listings; Rental Applications; Recent Activity; Bank Feed | Observed dashboard cards, counts and/or View all links; exact downstream behavior not certified for these cards. | [Dashboard](../screenshots/dashboard-property-navigation/01-dashboard.png) | Visible only |
| Dashboard | Dashboard | Customize dashboard | Customization entry visible. No shared dashboard preferences changed. | [Dashboard](../screenshots/dashboard-property-navigation/01-dashboard.png) | Visible only |
| Staff shell | Top bar → Search Buildium | Search...; All categories; Clear; results | Opens an overlay. Cedar Court matches an owner, a property and a vacant unit. An unmatched search shows No matching results found. | [Search](../screenshots/dashboard-property-navigation/02-search.png) | Verified in trial |
| Staff shell | Top bar → Search Buildium | Tenant/lease query | Sandbox Training Five and TRAINING-05 both surfaced the Lesson 5 tenant and the property/unit result. A separate direct lease jump was not verified. | [Lesson 10](../lessons/10-dashboard-search-and-property-navigation.md) | Verified in trial |
| Staff shell | Top bar → Activity Feed | Activity Feed; Filter | Observed the flyout and empty activity copy; filter behavior was not tested. | [Dashboard](../screenshots/dashboard-property-navigation/01-dashboard.png) | Visible only |
| Staff shell | Top bar | Message bubble; notification bell | Controls visible. Badge and panel behaviors still need distinct verification. | [Dashboard](../screenshots/dashboard-property-navigation/01-dashboard.png) | Visible only |
| Staff shell | Bottom right | Drafts; Compose email | Visible communication controls; no new email drafted or sent in this module. | [Dashboard](../screenshots/dashboard-property-navigation/01-dashboard.png) | Visible only |
| Reports | Reports → Individual reports | Individual reports | Report catalog and title search; Lesson 7 validates the selected financial reports. | [Lesson 3](../lessons/03-priority-report-click-through.md) | Already covered in Lesson 3 |
| Reports | Reports → Batched reports | Batched reports | Generate, preview and controlled packet sharing. | [Lesson 8](../lessons/08-november-owner-packet.md) | Already covered in Lesson 8 |
| Reports | Reports → Report settings | Report settings | Link visible from Reports; configuration options and saving untested. | — | Visible only |
| Analytics | Analytics Hub | Upgrade to unlock data and insights! | Arrived at the Analytics Hub upgrade screen; underlying analytics not available in this trial. | — | Blocked in trial |
| Add-ons | Add-on services | Upgrade account; Upgrade to Buildium Growth or Premium | Catalog page opened; no paid add-on started. | — | Verified in trial |
| Rentals | Rentals → Properties | Properties | Opened property grid, its filter list, and a single-property result. | [Filtered list](../screenshots/dashboard-property-navigation/07-property-list.png) | Verified in trial |
| Rentals | Rentals → Rent roll | Rent roll | Working lease list and property/unit links; distinct from the reports catalog. | [Lesson 1](../lessons/01-navigation-and-rent-roll.md) | Already covered in Lesson 1 |
| Rentals | Rentals → Tenants | Tenants (Tenants) | Arrival opened. Saw Add lease; Add filter option; Add filter option; First name Last name Unit number Phone Email Resident Center status. No submission tested. | — | Verified in trial |
| Rentals | Rentals → Rental owners | Rental owners | Owner record and one-property association; owner report sharing is a separate action. | [Lesson 8](../lessons/08-november-owner-packet.md) | Already covered in Lesson 8 |
| Rentals | Rentals → Outstanding balances | Outstanding balances (Outstanding lease balances) | Arrival opened. Saw Add filter option; Add filter option. No submission tested. | — | Verified in trial |
| Leasing | Leasing → Listings | Listings | Opened Listings. Listing lifecycle and publish/syndication remain untested. | — | Verified in trial |
| Leasing | Leasing → Pipeline | Pipeline (Prospect management) | Arrival opened. No submission tested. | — | Verified in trial |
| Leasing | Leasing → Prospects | Prospects | Opened Prospect management. Prospect actions require a later exercise. | — | Verified in trial |
| Leasing | Leasing → Applicants | Applicants | Opened Applicants. Review, screening and decisions not performed. | — | Verified in trial |
| Leasing | Leasing → Draft leases | Draft leases | Opened Draft leases. No new lease saved in this module. | — | Verified in trial |
| Leasing | Leasing → Lease renewals | Lease renewals | Opened Lease management with Renewals and Leasing tabs; saw Not started and Renewal offers. No offer created. | — | Verified in trial |
| Leasing | Leasing → Leasing | Leasing | Lease-management entry; separate from the top-level Leasing menu. | — | Visible only |
| Accounting | Accounting → Financials | Financials | Financial workspace entry. | — | Visible only |
| Accounting | Accounting → General ledger | General ledger | General ledger workspace entry. | — | Visible only |
| Accounting | Accounting → Banking | Banking | Transactions, bank account setup and completed reconciliation; see Lesson 2 for register navigation. | [Lesson 9](../lessons/09-manual-bank-reconciliation.md) | Already covered in Lesson 9 |
| Accounting | Accounting → Bills | Bills | Record Bill and Unpaid bills. Lesson 6 covers Paid bills. | [Lesson 4](../lessons/04-unpaid-vendor-bill-and-pdf.md) | Already covered in Lesson 4 |
| Accounting | Accounting → Recurring transactions | Recurring transactions | Recurring accounting transaction entry. | — | Visible only |
| Accounting | Accounting → EFT approvals | EFT approvals | Electronic-transfer approval entry; do not submit. | — | Visible only |
| Accounting | Accounting → Budgets | Budgets | Budget workspace entry. | — | Visible only |
| Accounting | Accounting → Chart of accounts | Chart of accounts | Account list entry. | — | Visible only |
| Accounting | Accounting → Company financials | Company financials | Company-level financial workspace entry. | — | Visible only |
| Accounting | Accounting → 1099 tax filings | 1099 tax filings | Tax filing entry; no filing initiated. | — | Visible only |
| Maintenance | Maintenance → Vendors | Vendors | Opened Vendors with Add vendor and a grid including name, phone, email, insurance, expiry and website. No vendor edited. | — | Verified in trial |
| Maintenance | Maintenance → Work orders | Work orders | Opened Work orders with Add work order and filter. Grid: work order, property, updated, age, due, status, assigned to, priority, vendor, vendor status, bill total, bill status. | — | Verified in trial |
| Maintenance | Maintenance → Property inspections | Property inspections | Opened the inspection information landing page. Saw Perform inspections anywhere, Manage and share reports, and Customize inspections. Actual inspection workflow not verified. | — | Verified in trial |
| Maintenance | Maintenance → Inventory and assets | Inventory and assets | Opened the Inventory and assets surface. Settings and record changes not tested. | — | Verified in trial |
| Tasks | Tasks → Incoming requests | Incoming requests | Incoming request view entry. | — | Visible only |
| Tasks | Tasks → My tasks | My tasks | Task list entry with the signed-in-user view. | — | Visible only |
| Tasks | Tasks → All tasks | All tasks (All tasks) | Arrival opened. Saw Add task; Add recurring task; Add filter option; Add filter option. No submission tested. | — | Verified in trial |
| Tasks | Tasks → Recurring tasks | Recurring tasks (Recurring tasks) | Arrival opened. Saw Add recurring task; Add filter option; Add filter option; Task Next date Priority Category Assignees. No submission tested. | — | Verified in trial |
| Tasks | Tasks → All projects | All projects (All projects) | Arrival opened. Saw Create project; Add filter option; Add filter option; Project Property Status Task completion Due Age Project lead Budget Actions. No submission tested. | — | Verified in trial |
| Communication | Communication → Emails | Emails (Emails) | Arrival opened. Saw Add template; Add filter option; Add filter option. No submission tested. | — | Verified in trial |
| Communication | Communication → Text messages | Text messages (Text messages) | Arrival opened. No submission tested. | — | Verified in trial |
| Communication | Communication → Mailings | Mailings (Mailings) | Arrival opened. Saw Create a mailing. No submission tested. | — | Verified in trial |
| Communication | Communication → Announcements | Announcements (Announcements) | Arrival opened. Saw Add filter option; Add filter option. No submission tested. | — | Verified in trial |
| Communication | Communication → Mailing and email templates | Mailing and email templates (Mailing and email templates) | Arrival opened. Saw Add template; Recipient type Template. No submission tested. | — | Verified in trial |
| Communication | Communication → Automated email settings | Automated email settings (Automated email settings) | Arrival opened. Saw Recipient Type Email Action; Applicants New cosigner user included on a lease Email to notify a cosigner they have been added to an eSignatures document and need to sign in to their newly created Applicant Center account View; Association owners Task updated on property Automated email sent to a board member each time there is an update to a task in the association View; Rental owners Task updated on property Automated email sent to a rental owner each time there is an update to a task on a property they own View. No submission tested. | — | Verified in trial |
| Communication | Communication → Resident Center settings | Resident Center settings (Resident Center) | Arrival opened. Saw Home. No submission tested. | — | Verified in trial |
| Communication | Communication → Public site | Public site (Public website settings) | Arrival opened. No submission tested. | — | Verified in trial |
| Calendars | Calendars → Community calendar | Community calendar (Community calendar) | Arrival opened. Saw Create event; December 2026. No submission tested. | — | Verified in trial |
| Files | Files → All files | All files (Files) | Arrival opened. Saw Add filter option; Add filter option. No submission tested. | — | Verified in trial |
| Files | Files → eSignature documents | eSignature documents (eSignature Documents) | Arrival opened. Saw Add draft lease; Document name Type of document eSignature status Last changed Action. No submission tested. | — | Verified in trial |
| Shortcuts | Shortcuts → Add lease | Add lease (Add lease) | Direct entry form opened. Saw Approved Applicants, Tenants and cosigners; Add approved applicant, tenant or cosigner; Add recurring charge; Add one-time charge. No submission tested. | [Lesson 10](../lessons/10-dashboard-search-and-property-navigation.md) | Verified in trial |
| Shortcuts | Shortcuts → Receive tenant payment | Receive tenant payment | Menu item exposed; verify arrival and downstream controls in its workflow. | [Shortcuts](../screenshots/dashboard-property-navigation/08-shortcuts.png) | Visible only |
| Shortcuts | Shortcuts → Record owner contribution | Record owner contribution | Owner contribution entry; no request or payment sent. | [Shortcuts](../screenshots/dashboard-property-navigation/08-shortcuts.png) | Visible only |
| Shortcuts | Shortcuts → Owner draw by check | Owner draw by check | Owner draw entry; no payment created. | [Shortcuts](../screenshots/dashboard-property-navigation/08-shortcuts.png) | Visible only |
| Shortcuts | Shortcuts → Record check | Record check | Menu item exposed; verify arrival and downstream controls in its workflow. | [Shortcuts](../screenshots/dashboard-property-navigation/08-shortcuts.png) | Visible only |
| Shortcuts | Shortcuts → Record deposit | Record deposit | Menu item exposed; verify arrival and downstream controls in its workflow. | [Shortcuts](../screenshots/dashboard-property-navigation/08-shortcuts.png) | Visible only |
| Shortcuts | Shortcuts → Print checks | Print checks | Print workflow entry; no printing. | [Shortcuts](../screenshots/dashboard-property-navigation/08-shortcuts.png) | Visible only |
| Shortcuts | Shortcuts → Collect management fees | Collect management fees | Fee collection entry; no money moved. | [Shortcuts](../screenshots/dashboard-property-navigation/08-shortcuts.png) | Visible only |
| Shortcuts | Shortcuts → Pay out management income accounts | Pay out management income accounts | Management income payout entry; do not submit. | [Shortcuts](../screenshots/dashboard-property-navigation/08-shortcuts.png) | Visible only |
| Shortcuts | Shortcuts → Record bill | Record bill | Menu item exposed; verify arrival and downstream controls in its workflow. | [Shortcuts](../screenshots/dashboard-property-navigation/08-shortcuts.png) | Visible only |
| Shortcuts | Shortcuts → Pay bills by check | Pay bills by check | Bill payment entry; no payment triggered. | [Shortcuts](../screenshots/dashboard-property-navigation/08-shortcuts.png) | Visible only |
| Shortcuts | Shortcuts → Add to do | Add to do (Add to do) | Direct entry form opened. Saw Sharing; Create task; Create task and schedule event; Add another task. No submission tested. | [Lesson 10](../lessons/10-dashboard-search-and-property-navigation.md) | Verified in trial |
| Shortcuts | Shortcuts → Add resident request | Add resident request (Add resident request) | Direct entry form opened. Saw Sharing; Create task; Create task and schedule event; Add another task. No submission tested. | [Lesson 10](../lessons/10-dashboard-search-and-property-navigation.md) | Verified in trial |
| Shortcuts | Shortcuts → Add rental owner request | Add rental owner request (Add rental owner request) | Direct entry form opened. Saw Contribution amount; Add line; Sharing; Rental owner reminders. No submission tested. | [Lesson 10](../lessons/10-dashboard-search-and-property-navigation.md) | Verified in trial |
| Shortcuts | Shortcuts → Add contact request | Add contact request (Add contact request) | Direct entry form opened. Saw Sharing; Create task; Create task and schedule event; Add another task. No submission tested. | [Lesson 10](../lessons/10-dashboard-search-and-property-navigation.md) | Verified in trial |
| Shortcuts | Shortcuts → Add work order | Add work order (Add work order) | Direct entry form opened. Saw Add files; Qty Account Description Price Total; Add row; Create work order. No submission tested. | [Lesson 10](../lessons/10-dashboard-search-and-property-navigation.md) | Verified in trial |
| Shortcuts | Shortcuts → Income statement | Income statement | Menu item exposed; verify arrival and downstream controls in its workflow. | [Shortcuts](../screenshots/dashboard-property-navigation/08-shortcuts.png) | Visible only |
| Shortcuts | Shortcuts → Income statement detailed | Income statement detailed | Menu item exposed; verify arrival and downstream controls in its workflow. | [Shortcuts](../screenshots/dashboard-property-navigation/08-shortcuts.png) | Visible only |
| Shortcuts | Shortcuts → Rental owner statement | Rental owner statement | Menu item exposed; verify arrival and downstream controls in its workflow. | [Shortcuts](../screenshots/dashboard-property-navigation/08-shortcuts.png) | Visible only |
| Help & Support | Help & Support → Buildium Help Center | Buildium Help Center | Help Center link; configured to open in a new tab. | — | Visible only |
| Help & Support | Help & Support → Buildium Help Hub New | Buildium Help Hub New | Help Hub entry marked New. | — | Visible only |
| Help & Support | Help & Support → Buildium Academy | Buildium Academy | Training resource entry. | — | Visible only |
| Help & Support | Help & Support → Suggest a feature | Suggest a feature | Feedback entry; nothing submitted. | — | Visible only |
| Help & Support | Help & Support → Submit a support ticket | Submit a support ticket | Support form link; no ticket sent. | — | Visible only |
| Help & Support | Help & Support → Check system status | Check system status | Status site link; configured to open in a new tab. | — | Visible only |
| Settings | Settings → Application settings | Application settings (Application settings) | Arrival opened. Saw Business rules; System preferences. No submission tested. | — | Verified in trial |
| Settings | Settings → Custom fields | Custom fields | Menu item exposed; verify arrival and downstream controls in its workflow. | — | Visible only |
| Settings | Settings → Workflows | Workflows | Menu item exposed; verify arrival and downstream controls in its workflow. | — | Visible only |
| Settings | Settings → Users | Users | Menu item exposed; verify arrival and downstream controls in its workflow. | — | Visible only |
| Settings | Settings → User roles | User roles (User roles) | Arrival opened. No submission tested. | — | Verified in trial |
| Settings | Settings → Account and billing | Account and billing | Subscription management entry; no changes made. | — | Visible only |
| Settings | Settings → Add-on services | Add-on services | Menu item exposed; verify arrival and downstream controls in its workflow. | — | Visible only |
| Settings | Settings → Import data | Import data | Import entry; no upload or import. | — | Visible only |
| Settings | Settings → Export data | Export data | Export entry; no account data exported. | — | Visible only |
| BP Account | BP Account → My settings | My settings | Personal settings entry; no changes made. | — | Visible only |
| BP Account | BP Account → Sign out | Sign out | Ends staff session; intentionally not used. | — | Visible only |
| Property | Rentals → Properties → Cedar Court [TRAINING] → Summary | Summary | Property details, listing information, resident settings, renters insurance, notes, files and banking panels. | [Property](../screenshots/dashboard-property-navigation/03-property.png) | Verified in trial |
| Property | Rentals → Properties → Cedar Court [TRAINING] → Financials | Financials | Navigated to the income statement route; later validate additional subtabs and filters. | [Lesson 7](../lessons/07-november-financial-reports.md) | Visible only |
| Property | Rentals → Properties → Cedar Court [TRAINING] → Units (1) → Unit list | Units (1) → Unit list | One row with Unit, Address, Tenants, Most recent event. Add unit and bulk charge/credit entries are visible but not used. | [Unit list](../screenshots/dashboard-property-navigation/04-unit-list.png) | Verified in trial |
| Property | Rentals → Properties → Cedar Court [TRAINING] → Units (1) → Meter readings; Unit settings | Units (1) → Meter readings; Unit settings | Subtabs present; content and saving not yet tested. | [Unit list](../screenshots/dashboard-property-navigation/04-unit-list.png) | Visible only |
| Property | Rentals → Properties → Cedar Court [TRAINING] → Units (1) → Unit list → row … | Units (1) → Unit list → row … | Opens View unit and Unit settings in an anchored popover. | [Unit row menu](../screenshots/dashboard-property-navigation/05-unit-actions.png) | Verified in trial |
| Property | Rentals → Properties → Cedar Court [TRAINING] → Units (1) → Unit list → 1 | Units (1) → Unit list → 1 | Opens a vacant unit with no leases and visible Edit, Delete unit, List unit for rent, Add lease and Create applicant entry points. | [Unit 1](../screenshots/dashboard-property-navigation/06-unit.png) | Verified in trial |
| Property | Rentals → Properties → Cedar Court [TRAINING] → Tasks | Tasks | Tab and navigation route visible; settled list and related task actions not verified. | [Property](../screenshots/dashboard-property-navigation/03-property.png) | Visible only |
| Property | Rentals → Properties → Cedar Court [TRAINING] → Event history | Event history | Opened event list; empty message and Add filter option observed. | [Property](../screenshots/dashboard-property-navigation/03-property.png) | Verified in trial |
| Property | Rentals → Properties → Cedar Court [TRAINING] → Notes | Notes | Opened empty property Notes with Add note. No note created. | [Property](../screenshots/dashboard-property-navigation/03-property.png) | Verified in trial |
| Property | Rentals → Properties → Cedar Court [TRAINING] → Files | Files | Opened empty property Files with Upload file. No file uploaded. | [Property](../screenshots/dashboard-property-navigation/03-property.png) | Verified in trial |
| Property | Rentals → Properties → Cedar Court [TRAINING] → Vendors | Vendors | Opened Preferred Vendors with Manage preferred vendors. No assignment changed. | [Property](../screenshots/dashboard-property-navigation/03-property.png) | Verified in trial |
| Property | Rentals → Properties → Cedar Court [TRAINING] → Inventory and assets | Inventory and assets | Opened Items empty state; Inventory storage and Add item visible. | [Property](../screenshots/dashboard-property-navigation/03-property.png) | Verified in trial |
| Rentals | Rentals → Properties | Add filter option; property selector; Show bank accounts; Export; row … | Opened Add filter option (Status, Location, Preferred vendor, Type). Selecting Cedar Court yielded 1 match. Export, the account toggle and row actions were not executed. | [Filtered list](../screenshots/dashboard-property-navigation/07-property-list.png) | Verified in trial |
| Rentals | Rentals → Properties / Rent roll / Tenants / Rental owners | Remaining details and lists | Add and edit property/unit; open a training lease, tenant and owner; pagination, sorting, selection and filter persistence. | — | Still to explore |
| Leasing | Leasing → Listings / Pipeline / Prospects / Applicants / Draft leases | Vacancy to draft lease | Capture draft listing, prospect, applicant review and draft lease. Stop before posting, screening or signature requests. | — | Still to explore |
| Leases | Leasing → Lease renewals / Leasing | Renewal, transfer, move-in and move-out | Use separate disposable lease data; capture status changes and review gates. | — | Still to explore |
| Maintenance | Tasks → Incoming requests; Maintenance → Work orders / Vendors | Request-to-work-order closeout | Create a dummy request, assign a sample vendor without notification and verify closeout. Then cover inspections and inventory separately. | — | Still to explore |
| Tasks | Tasks and Calendars | Task → project → calendar | Capture assignment, due date, recurring/closed states and dependent record. | — | Still to explore |
| Communication | Communication | Draft and recipient review | Cover recipient/property filters, attachments, preview and send or publish boundary. | — | Still to explore |
| Files | Files → All files / eSignature documents | Attach, categorize, preview, download and share | Use one harmless training file. Do not initiate signatures. | — | Still to explore |
| Roles and settings | Settings; Resident Center settings; Reports; Analytics Hub | Role comparisons and configuration | Use controlled accounts only. Map exact permissions, non-accounting reports and individual settings without boundary changes. | — | Still to explore |
