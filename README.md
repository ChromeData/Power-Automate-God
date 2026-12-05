# Microsoft Power Automate God

Production Power Automate cloud flows I designed, built and support for a nonprofit. They cover the three areas that ate the most staff time: donor receipts and gift reporting, contractor paperwork and payments, and alumni services. Together they replace hours of downloading, renaming, filing, retyping and follow-up each week.

## Highlights

- **Idempotent by design.** Logs and dedupe checks before every write, so reruns never double-send or double-copy.
- **Human-in-the-loop.** Anything external stops at a draft, a test inbox or a one-click batch approval.
- **Rules live in scripts, not spaghetti.** Complex decisions sit in tested TypeScript spreadsheet scripts. The flows fetch, file and send.
- **Maintainable.** Parameterized settings, self-documenting step names, lookup tables instead of hard-coded branches, single-alert error handling.
- **Safe testing.** Test modes run against live data without reaching real recipients, and test runs report their progress as GitHub issues.

## Automations

| # | Automation | Summary | Runs |
|---|---|---|---|
| 01 | [Daily donation receipts](automations/01-daily-donation-receipts.md) | Generates receipt PDFs and ready-to-send email drafts for new gifts | Daily |
| 02 | [Signed forms → master database](automations/02-signed-forms-to-master-database.md) | Syncs completed e-signature forms and attachments | Every 15 min |
| 03 | [CRM contracts → master database](automations/03-crm-contracts-to-master-database.md) | Syncs new contracts with their current PDF | Hourly |
| 04 | [Contractor pay engine](automations/04-contractor-pay-engine.md) | Reconciles contractor paperwork and files documents | Every 15 min |
| 05 | [Weekly giving digest](automations/05-weekly-giving-digest.md) | Builds the weekly gifts report with readable names and emails the link | Weekly |
| 06 | [Contractor packet sync](automations/06-contractor-packet-sync.md) | Files signed contractor packets by role and adds a payment row from the W-9 | Every 5 min |
| 07 | [W-9 and ACH intake](automations/07-w9-ach-intake.md) | Files vendor W-9 and ACH forms from the form inbox, skipping duplicates | On each email |
| 08 | [Contractor discrepancy check](automations/08-contractor-discrepancy-check.md) | Compares e-signature records with the tracking sheet and emails new mismatches | Every 15 min |
| 09 | [Alumni perks fulfillment](automations/09-alumni-perks-fulfillment.md) | Verifies alumni, sends their partner perk codes and tracks stock | On each request |
| 10 | [Alumni help desk triage](automations/10-alumni-help-desk-triage.md) | Sorts help desk tickets, applies safe profile fixes and batches replies for one-click approval | Every 15 min |

## Security note

Flow exports, screenshots, product names and real data are intentionally withheld. They expose internal IDs, system connections and the organization's tech stack. The write-ups cover the architecture and logic only.
