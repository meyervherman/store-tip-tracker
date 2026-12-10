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
