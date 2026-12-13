# Buildium sandbox dataset · December 13, 2026

[Download the sanitized ZIP](post-workflows-2026-12-13-sandbox.zip). This is the **post-workflow** staff-trial snapshot for offline training, supplemented with the later **Settings → Export data** review. It is not a complete backup or a pre-test baseline.

- **52 data CSVs, 3,810 rows.** Includes 15 properties, 46 verified property/unit pairs, 24 leases, 9 draft leases, 7 owners and 10 ownership links. The 46 unit records now match the account-level Rentals workbook by property and unit, not just by count.
- Includes financial report results and **2,458 visible General ledger lines**, as well as lifecycle, tasks and maintenance fixtures. The supplement adds 40 payment coupon fixtures, 2 directory category records, and 1 current announcement.
- The ZIP also contains `manifest.csv`, `data-dictionary.csv`, and `validation.md`. Read them before treating blanks or counts as facts. A blank is not zero. Applicants showed 10 in the UI and 11 in the export; all 11 distinct export rows were retained.

## Use in the offline sandbox

1. Unzip the archive. The files are under `post-workflows-2026-12-13/`.
2. Load lookup tables first (properties, units, owners, tenants, accounts, vendors, staff aliases, and report runs), then leases, operational tables, the relationship tables, and report rows. Treat the fictional IDs as strings and preserve them as supplied. Existing IDs were retained where reconciled; the supplement assigns new fictional IDs to newly represented records.
3. Use a separate seed namespace or a disposable **Practice** database. No live endpoint, owner communication, payment, bank file, or Buildium write is part of this package.
4. Keep cash and accrual rows separate by `report_run_id`. Do not sum the report tables with the General ledger or treat repeated report views as new events. The lifecycle queues are independent observations; an Accepted status is not an executed lease.

Coverage is partial. The unit workbook does not provide occupancy, and the automated export does not cover draft or renewal workflow states, detailed ledger allocations, or all operations and settings views. Management income and Positive Pay were inspected but not generated. No original workbooks, source identifiers, contact details, raw exports or re-identification keys are included.

**SHA-256:** `0cda5a5dfd82cc4a729a12396a52252c8a6b90c87feac18080c97b2059cb52f3`
