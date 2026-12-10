# Store Tip Tracker

Standalone static employee tip calculator. No backend, dependencies, accounts, or build step.

## Publish
In Settings > Pages, choose Deploy from a branch, main, / (root), then Save. Expected URL: https://meyervherman.github.io/store-tip-tracker/.

## Operation
Add employee names using Manage employee roster. Select name, role, gross tips and work date, then submit each employee independently. Select the desired report date and Print Summary to print or save a landscape Letter PDF. Printing does not erase records.

## Rules
Budtender and Curbside: 5% Lead, 10% Support. Intake: 15% Lead at every amount; 10% Support at $40 or less, zero Support strictly above $40. Round each tip-out down to whole dollars; employee receives the remainder. Previous submissions are not recalculated. v2.1 reads the original local storage and merges records from the earlier dark-theme key once, preserving historical amounts. Review earlier Intake submissions manually.

## Data and limitations
Names and submissions are stored in localStorage on the designated browser profile, never sent to GitHub. Use one station and one open application tab to avoid competing writes. Use a normal browser profile, not private browsing. Clearing site data or changing browser/device can lose access to records. Print or save a PDF every day to an approved secure location. Anyone with access to the browser profile can access its records. Timestamps use the station clock; there is no authenticated submitter or server audit trail. Public website contains generic application code only. No correction interface is provided. Obtain employer approval before processing real employee financial information.

## Verification
Eight corrected arithmetic examples checked, including $39.99, $40.00 and $40.01. Live Apps Script browser storage, migration and printing require station testing.

## v3.0 hourly pools
Enter actual hours for each employee. Support and Leads have zero outgoing tip-outs; personal tips (if any) are retained separately. Each role pool is allocated across its own recipients by total hours, using largest remainder whole-dollar allocation; ties by alphabetical employee name. Old cents or pools without eligible recipients remain unallocated. Finalize only after all daily contributors and recipient hours are entered. Previous records retain original payouts; missing hours display Not recorded. Recipient duplicate entries for the same day and role are blocked. Browser and printing remain to be tested in Apps Script.

## v3.1 manager mock test (supersedes earlier rates)
Curbside contributes 15% Lead and 20% Support. Support contributes 15% Lead and 10% Support from original personal gross tips only. Leads contribute zero. Received pool shares are not tipped out again. Intake and Budtender unchanged. All outgoing payouts floor to dollars. This build uses separate mock-only local storage and marks reports not for payment. Prior live records remain untouched. Three managers should approve mock payout and eligibility rules before a live release. Seven calculation cases checked; live browser and print testing pending.
