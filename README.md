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
2. Select or paste the contents of `Spending Tracker.json`.
3. Re-attach credentials in n8n for:
   - **Telegram** (Trigger + Send Confirmation)
   - **OpenAI**
   - **Google Sheets**
4. Update the **Google Sheets** node with your spreadsheet and sheet name if different.

## Requirements

- n8n instance (self-hosted or n8n cloud).
- Telegram Bot (BotFather) and bot token in n8n Telegram credentials.
- OpenAI API key in n8n OpenAI credentials.
- Google account and OAuth2 credentials in n8n for Google Sheets.
- A Google Sheet with columns: Date, Amount, Category, Description, SpentBy (or adjust the “Log to Google Sheets” node to match your sheet).

## Sensitive information

Before sharing or publishing this repo, be aware:

| Item | Location | Note |
|------|----------|------|
| **Credential references** | `credentials` in nodes | n8n credential IDs (e.g. `telegramApi.id`, `openAiApi.id`, `googleSheetsOAuth2Api.id`). These are not the actual secrets but point to credentials in your n8n instance. Replace or re-select after import. |
| **Google Sheet ID** | “Log to Google Sheets” node, `documentId` | Direct link to your spreadsheet. If the sheet is private, only people with access can open it; if public or shared, consider using a separate sheet for this repo or redacting the ID. |
| **Pin data** | Removed from committed file | Sample execution data (e.g. Telegram user id, username, first name) has been removed from the JSON to avoid leaking personal data. |

Recommendation: keep this repo private or use a template copy without your real Sheet ID and credential references if you publish it.

## File

- `Spending Tracker.json` – workflow definition (pin data removed; re-add credentials and Sheet in n8n after import).

## License

Use and modify as you like.
