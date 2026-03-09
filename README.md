# Spending Tracker (n8n)

An [n8n](https://n8n.io) workflow that tracks expenses from Telegram messages and logs them to Google Sheets, with structured extraction via OpenAI.

## Overview

- **Trigger**: Telegram message (expense message received).
- **Processing**: LLM (OpenAI) extracts amount, currency, category, description, username, and date from natural language.
- **Storage**: Rows are appended to a Google Sheet.
- **Response**: A confirmation is sent back to the user on Telegram.

## Flow

1. **Expense Message Received** (Telegram Trigger) – listens for new messages.
2. **Extract Expense Details** (LangChain Agent) – parses the message with a structured output (amount, currency, category, description, username, date). Default currency is rupees; default date is today.
3. **Prepare for Google Sheets** (Set node) – maps the extracted fields plus Chat ID and “Spent By” for the sheet.
4. **Log to Google Sheets** – appends a row (Date, Amount, Category, Description, SpentBy).
5. **Send Confirmation** (Telegram) – sends a success message back to the chat.

Supporting nodes: **OpenAI Chat Model** (e.g. gpt-4o-mini), **Simple Memory** (buffer window), **Structured Output Parser**.

## Import in n8n

1. Open n8n and go to **Workflows** → **Import from File** (or paste JSON).
2. Select or paste the contents of `saven-n8n.json`.
3. **Replace placeholders** – the workflow uses placeholders instead of real IDs. In n8n, open each node that shows a credential or resource error and:
   - **Telegram** (Expense Message Received, Send Confirmation): select or create your Telegram credentials.
   - **OpenAI** (OpenAI Chat Model): select or create your OpenAI API credentials.
   - **Google Sheets** (Log to Google Sheets): select your Google account and choose your spreadsheet (or paste your Sheet document ID in the node).
4. Save and activate the workflow. n8n will assign new webhook IDs when you activate the Telegram trigger.

## Requirements

- n8n instance (self-hosted or n8n cloud).
- Telegram Bot (BotFather) and bot token in n8n Telegram credentials.
- OpenAI API key in n8n OpenAI credentials.
- Google account and OAuth2 credentials in n8n for Google Sheets.
- A Google Sheet with columns: Date, Amount, Category, Description, SpentBy (or adjust the “Log to Google Sheets” node to match your sheet).

## Placeholders (sensitive info redacted)

The workflow JSON uses placeholders so it can be shared safely. After import, set your own values in n8n:

| Placeholder | Where | What to do |
|-------------|--------|------------|
| `YOUR_TELEGRAM_CREDENTIAL_ID` | Telegram trigger & Send Confirmation | In n8n, select your Telegram credentials (n8n ignores this ID on import and lets you re-pick). |
| `YOUR_OPENAI_CREDENTIAL_ID` | OpenAI Chat Model | Select your OpenAI credentials in n8n. |
| `YOUR_GOOGLE_SHEETS_CREDENTIAL_ID` | Log to Google Sheets | Select your Google Sheets OAuth2 credentials in n8n. |
| `YOUR_GOOGLE_SHEET_DOCUMENT_ID` | Log to Google Sheets node | In the node, pick your spreadsheet from the list or paste your Sheet ID from the spreadsheet URL. |
| `YOUR_TELEGRAM_TRIGGER_WEBHOOK_ID` / `YOUR_TELEGRAM_SEND_WEBHOOK_ID` | Telegram nodes | n8n assigns new webhook IDs when you save/activate; no need to edit. |
| `WORKFLOW_ID_PLACEHOLDER`, `WORKFLOW_VERSION_ID_PLACEHOLDER`, `N8N_INSTANCE_ID_PLACEHOLDER` | Root `id`, `versionId`, `meta.instanceId` | Optional; n8n will replace these when you save the workflow. |

Pin data (sample Telegram user/message) has been removed from the file.

## File

- `saven-n8n.json` – workflow definition with placeholders; re-select credentials and Sheet in n8n after import.

## License

Use and modify as you like.
