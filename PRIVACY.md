# Privacy policy: n8n Support Bot

Last updated: 12 December 2026

n8n Support Bot is a private app run by Tetiana Borzenkova. It connects her own n8n automation server to her own Google account. Nobody else is invited to sign in.

## What Google data the app uses

- **Gmail:** reads new incoming emails, including invoice attachments, and sends approved replies and error alerts.
- **Google Sheets:** reads and updates the spreadsheets the workflows use, such as logs, invoice lists, FAQs and deadline trackers.

Google may show wider permissions on the sign-in screen than the workflows use.

## Why

To sort support requests, record invoices, track deadlines and answer questions from a FAQ sheet.

## Where the data goes

The workflows send only the content a step needs to these services:

- **Anthropic (Claude) and OpenAI:** email text, invoice content and FAQ answers, to extract details or draft replies
- **Slack:** alerts, deadline summaries, and support emails with reply drafts for approval
- **Telegram:** chatbot replies, which can include answers from the FAQ sheet

Each service handles this data under its own privacy policy. The data is not sold or used for advertising.

## Storage

Results are kept in the owner's Google Sheets. The n8n server also keeps a history of workflow runs, which can include email content, and the Google access tokens, which n8n stores encrypted.

## Removing access

Access can be removed at any time at [myaccount.google.com/permissions](https://myaccount.google.com/permissions). To ask for your data to be deleted, for example if you emailed the owner, reply to that email thread.

## Contact

[github.com/Terrainka](https://github.com/Terrainka)
