# Build 01: Invoice autopilot + payment reminders

Mark a job as **Done** in Google Sheets. Within the hour, the client gets a PDF invoice by email.
If they don't pay by the due date, they get a friendly reminder: up to three, one per week.

**Video walkthrough:** [n8n Tutorial: Automate Invoices + Payment Reminders (No Code)](https://www.youtube.com/watch?v=JRtD4iUEm6c)
· Chapters and formulas: [theunbusybusiness.com/builds/automate-invoices-payment-reminders](https://theunbusybusiness.com/builds/automate-invoices-payment-reminders/)

## Files
| File | What it is |
|---|---|
| [`invoice-autopilot.json`](invoice-autopilot.json) | Workflow 1, every hour: Done → invoice from template → PDF → Gmail → status Invoiced |
| [`payment-reminders.json`](payment-reminders.json) | Workflow 2, every morning at 9: overdue invoices get a reminder (max. 3, one per week) |
| [`jobs-sheet.csv`](jobs-sheet.csv) | Sample data for the **Jobs** tab (made-up company, example.com addresses) |
| [`invoice-template.docx`](invoice-template.docx) | Invoice template with `[[placeholders]]` |

## Setup in 5 steps
1. **Sheet:** new Google Sheet, rename the tab to **Jobs**, then *File → Import* `jobs-sheet.csv` into it.
   Untick "Convert text to numbers, dates and formulas" so dates stay as text (yyyy-MM-dd).
2. **Template:** upload `invoice-template.docx` to Google Drive and open it with Google Docs (*File → Save as Google Docs*).
3. **Import** both workflows into n8n and connect Google Sheets, Google Drive, Google Docs and Gmail.
4. **Pick your files** in the nodes: the sheet in *Get finished jobs*, *Mark as invoiced*, *Get open invoices* and *Log reminder*; the template in *Copy invoice template*.
5. **Test** with your own email address in `client_email`, set one job to Done and run workflow 1 once. Then activate both.

## Columns in the Jobs sheet
`job_id, job_date, client_name, client_email, client_address, service, quantity, unit, unit_price, status, invoice_no, invoice_date, due_date, amount_due, invoice_link, reminders_sent, last_reminder`

Status flow: **Done** → **Invoiced** (workflow 1) → **Paid** (you, when the money arrives).

## Limits
- One invoice per job, no tax lines. In many countries invoices need more details (tax ID, VAT): add a column, a `[[placeholder]]` in the template and a replace action in *Fill in invoice*.
- If the last step (writing back to the sheet) fails after an email went out, the next run sends it again. Check failed executions in n8n.
- This does not replace bookkeeping. It makes sure invoices go out and reminders follow.

Built for n8n 2.49 (Google Sheets node v4.7, Gmail v2.1, Google Docs v2, Google Drive v3, Filter v2.2, Edit Fields v3.4).
