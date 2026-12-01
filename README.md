# Approve Slack expense receipts and post invoices to Xero with Textract and OpenAI

Automate expense receipt approvals by extracting data from Slack images using AWS Textract and OpenAI, then create approved invoices in Xero and log results in Google Sheets.

**Import this workflow:** [workflow.json](workflow.json)  
**Built by [Intuz](https://www.intuz.com/n8n-workflow-automation-templates/)**, n8n Creator. Need it customized? [Talk to us](https://www.intuz.com/get-started/).

![Approve Slack expense receipts and post invoices to Xero with Textract and OpenAI workflow in the n8n editor](workflow-canvas.png)

## Quick overview

This workflow captures expense receipt images shared in Slack, extracts key fields with AWS Textract, categorizes the spend with OpenAI, requests manager approval in Slack, then creates an authorised ACCPAY invoice in Xero with the receipt attached and logs the outcome to Google Sheets.

## How it works

1. Triggers when a file is shared in Slack and downloads the shared file.
2. Filters events to receipt image uploads and sends the image to AWS Textract AnalyzeExpense to extract vendor, total, date, and currency.
3. Uses OpenAI to assign a single expense category from a fixed list and normalizes the extracted fields while checking Textract confidence thresholds.
4. If the extraction is low confidence, sends a Slack message asking the uploader to resend a clearer photo.
5. If the extraction is confident, posts a Slack approval request that pauses until a manager approves or rejects.
6. On approval, maps the category to a Xero account code, creates an authorised Xero ACCPAY invoice (routing via one of two Xero API requests), reattaches the original receipt image as an invoice attachment, and appends an “approved” entry to Google Sheets.
7. On rejection, notifies the original Slack user and appends a “rejected” entry to Google Sheets.

## Setup

1. Connect Slack OAuth credentials with permission to receive file_share events, download files, send messages, and use interactive approvals, then set the trigger and approval channel/user to match where receipts and approvals happen.
2. Add AWS credentials with permission for Textract AnalyzeExpense and ensure the Slack-downloaded file is provided as binary data to Textract.
3. Add an OpenAI API credential for the chat categorization request.
4. Connect Xero via OAuth2, confirm the Xero Tenant ID header is set for your organisation, and adjust the invoice details (e.g., due date policy, tax type, and Contact naming) if needed.
5. Connect Google Sheets credentials and update the spreadsheet and sheet (tab) used for the ExpenseAudit lookup/log so it matches your document structure, then adjust the category-to-account-code mapping if your chart of accounts differs.

## Requirements

- Slack bot (files + messaging) and an approval channel
- AWS IAM with Textract AnalyzeExpense
- OpenAI API credential
- Xero OAuth connected to org INTUZ (tenant already configured)
- Google Sheet n8n poc → tab ExpenseAudit
- Workflow published (draft ≠ live)

## FAQ

**What triggers this workflow?**  
The workflow triggers when a file is shared in Slack.

**How does the workflow handle low confidence expense extraction?**  
If the extraction confidence is low, the workflow sends a Slack message asking the uploader to resend a clearer photo.

**What happens after a manager approves an expense?**  
On approval, the workflow creates an authorised ACCPAY invoice in Xero with the receipt attached and logs the approval in Google Sheets.

## Related n8n templates from Intuz

- [Send tiered overdue invoice reminders with Xero, Gmail, Slack, and Google Sheets](https://github.com/Intuz-production/Automate-Overdue-Payments)
- [Answer finance questions from Xero via WhatsApp, Telegram, Slack, and OpenAI](https://github.com/Intuz-production/Xero-Automation)
- [Create and approve Xero invoices from Pipedrive Closed Won deals with Slack](https://github.com/Intuz-production/Automate-Xero-Invoicing)

[See all of Intuz's free n8n templates](https://www.intuz.com/n8n-workflow-automation-templates/)

## About Intuz

<p align="center">
  <img alt="Intuz: your automation partner, one workflow at a time" src="https://github.com/user-attachments/assets/210f97fc-0fce-404a-b647-7dfe1302cd37" />
</p>

Intuz is a USA-based AI & workflow automation company with 16+ years of experience building custom AI-enabled workflow automations for SMBs and Enterprises, specializing in agentic AI, LLM integrations, and CRM/ERP sync across Healthcare, FinTech, eCommerce, Manufacturing, and Real Estate.

- [Free n8n workflow templates from Intuz](https://www.intuz.com/n8n-workflow-automation-templates/)
- [Intuz on n8n.io](https://n8n.io/creators/intuz/)
- [Workflow automation services](https://www.intuz.com/workflow-automation-services/)
- [AI consulting company](https://www.intuz.com/ai-transformation-services/)
- [Try n8n Cloud](https://n8n.partnerlinks.io/intuz)
- Email: [getstarted@intuz.com](mailto:getstarted@intuz.com)
- LinkedIn: [linkedin.com/company/intuz](https://www.linkedin.com/company/intuz/)

## Need a custom workflow?

[Talk to Intuz about a custom n8n or AI workflow](https://www.intuz.com/get-started/)
