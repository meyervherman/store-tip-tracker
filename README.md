# Store Tip Tracker

Standalone static employee tip calculator. No backend, dependencies, accounts, or build step.

## Publish
In Settings > Pages, choose Deploy from a branch, main, / (root), then Save. Expected URL: https://meyervherman.github.io/store-tip-tracker/.

## Operation
Add employee names using Manage employee roster. Select name, role, gross tips and work date, then submit each employee independently. Select the desired report date and Print Summary to print or save a landscape Letter PDF. Printing does not erase records.

## Rules
Budtender and Curbside: 5% Lead, 10% Support. Intake below $40: same. Intake at or above $40: 15% Lead, zero Support. Lead and Support payouts are rounded down to whole dollars. Employee keeps gross minus these payouts, including any original coins. All calculations use integer cents.

## Data and limitations
Names and submissions are stored in localStorage on the designated browser profile, never sent to GitHub. Use one station and one open application tab to avoid competing writes. Use a normal browser profile, not private browsing. Clearing site data or changing browser/device can lose access to records. Print or save a PDF every day to an approved secure location. Anyone with access to the browser profile can access its records. Timestamps use the station clock; there is no authenticated submitter or server audit trail. Public website contains generic application code only. No correction interface is provided. Obtain employer approval before processing real employee financial information.

## Verification
The original cent-rounded examples are superseded by the whole-dollar rounding policy. Browser interaction and printing require live deployment testing.
