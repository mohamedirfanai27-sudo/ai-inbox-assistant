# AI Inbox Assistant

An AI automation demo I built in n8n to practise handling incoming emails. It reads an email, creates a short summary, classifies the request, saves it to Google Sheets and sends an alert if the email is marked as high priority.

## How it works

1. Receives a sample email or detects a new email through Gmail.
2. Sends the email details to Gemini for analysis.
3. Returns structured JSON with a summary, category and priority.
4. Saves the sender, subject and AI results to Google Sheets.
5. Checks the priority using an IF node.
6. Sends a Gmail alert for HIGH priority emails.

## Tools I used

- n8n for workflow automation
- Google Gemini 3.5 Flash-Lite for email analysis
- Structured Output Parser for JSON validation
- Gmail for incoming emails and alerts
- Google Sheets for recording results
- OAuth 2.0 for connecting Google services

## Workflow files

- `ai-inbox-assistant-manual.json` — Manual Trigger version for testing with sample data.
- `ai-inbox-assistant-live.json` — Gmail Trigger version for automatic execution.

Both versions are included because I started with manual testing before moving to an automatic workflow.

## My test results

| Test | Result |
|---|---|
| Urgent server outage email | Classified as IT_SUPPORT and HIGH. Alert received. |
| Routine product catalogue request | Classified as NORMAL. No alert sent. |
| Google Sheets logging | Email details and AI results recorded. |
| Live Gmail trigger | New test email started the workflow automatically, added a row
