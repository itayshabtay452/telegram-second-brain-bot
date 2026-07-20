# Second Brain Inbox Bot 🧠

An end-to-end **n8n automation** that turns a Telegram bot into an AI-powered personal capture inbox: send it anything — text, a voice note, or a screenshot — and it gets classified by GPT, routed, and filed into the right tab of a Google Sheet, with a confirmation back in Telegram.

Built as a hands-on project to work with real webhooks, multiple REST APIs, structured LLM output, and a human-in-the-loop pattern — all orchestrated in n8n.

## What it does

```mermaid
flowchart TD
    A[Telegram message] -->|Webhook push, not polling| B{Media type?}
    B -->|Photo| C[Fetch file from Telegram] --> D[Log to Screenshots tab<br/>file ID + caption] --> E[📸 Confirmation in Telegram]
    B -->|Voice| F[Download voice file] --> G[Transcribe with Whisper] --> H[Normalize to text]
    B -->|Text| H
    H --> I[GPT-4o-mini classification<br/>Structured Output: category + clean_text + confidence]
    I --> J{Confidence >= 0.7?}
    J -->|Yes| K[Apply AI choice]
    J -->|No| L[Human-in-the-loop:<br/>send category form in Telegram, wait for answer]
    L --> M[Apply manual choice]
    K --> N{Switch on category}
    M --> N
    N -->|task / idea / expense / read_later / reminder_event| O[Append row to matching<br/>Google Sheets tab]
    O --> P[✅ Confirmation in Telegram<br/>category + clean text]
```

**The five categories:** `task` · `idea` · `expense` · `read_later` · `reminder_event` — each mapped to its own tab in a "Second Brain Inbox" spreadsheet.

## The workflow in n8n

![n8n workflow canvas](docs/workflow-canvas.png)

## Key design decisions

- **Webhook, not polling.** Telegram pushes each message to n8n the moment it arrives — no wasted API calls, no delay. Since Telegram requires a public HTTPS endpoint, the local n8n instance is exposed with **ngrok**.
- **Structured Output (JSON Schema).** The OpenAI node is constrained to a strict schema — `{category (enum), clean_text, confidence (0–1)}` — so the classification is machine-parseable every time. No regex-parsing of free text.
- **Human-in-the-loop below 0.7 confidence.** When the model isn't sure, the workflow doesn't guess silently: it sends a dropdown form back to Telegram (`sendAndWait`) and files the item only after I pick the category. Automation where it's safe, human judgment where it isn't.
- **Service Account for Google Sheets.** Server-to-server auth instead of a personal OAuth flow — the right pattern for an unattended automation.
- **Media-type routing.** `IF` nodes check `{{ !!$json.message.voice }}` / `{{ !!$json.message.photo }}` (double-bang to force a strict boolean — a lesson learned: `exists`-style checks can return truthy on missing fields).

## Stack

| Layer | Tool |
|---|---|
| Orchestration | n8n (local, Node.js) |
| Trigger & chat | Telegram Bot API (webhook trigger, file download, sendMessage, sendAndWait form) |
| AI | OpenAI API — GPT-4o-mini with Structured Outputs, Whisper for voice transcription |
| Storage | Google Sheets API (Service Account) |
| Tunneling | ngrok (public HTTPS for the local webhook) |

## Setup

1. **n8n** — `npx n8n` (or a persistent install). Import [`workflow/second-brain-inbox-bot.json`](workflow/second-brain-inbox-bot.json).
2. **Telegram bot** — create one with [@BotFather](https://t.me/BotFather), add the token as an n8n Telegram credential.
3. **OpenAI** — add an API key as an n8n OpenAI credential.
4. **Google Sheets** — create a spreadsheet with tabs `Tasks`, `Ideas`, `Expenses`, `ReadLater`, `Reminders`, `Screenshots`; create a GCP Service Account, share the sheet with its email, add the JSON key as an n8n credential; replace `YOUR_SPREADSHEET_ID` in the workflow.
5. **ngrok** — `ngrok http 5678`, then set `WEBHOOK_URL=https://<your-tunnel>.ngrok.app` before starting n8n so Telegram can reach the webhook.

## Debugging war story

The webhook initially refused to work — Telegram reported `bad webhook` after an HTTP 405. Instead of guessing inside n8n, I isolated the problem **outside the tool**: called the Telegram API directly (`getMe`, `getWebhookInfo`) to verify the token and inspect what Telegram actually saw. That revealed the real cause — n8n's built-in tunnel never came up, so it fell back to an unreachable `localhost` URL, which Telegram rejects (it requires public HTTPS). Switching to ngrok and setting `WEBHOOK_URL` explicitly fixed it.

> Takeaway: when an automation tool wraps an API and something breaks, reproduce the failure outside the tool first.

## Status & roadmap

This runs as a **development environment** (local n8n + ngrok, on-demand). Next steps:

- [ ] Error handling branch (failed API calls → alert message in Telegram)
- [ ] Daily summary message (what was captured today, per category)
- [ ] Persistent hosting with a fixed domain instead of ngrok
- [ ] OCR/vision on screenshots instead of storing file references only

---

*Built by [Itay Shabtay](https://linkedin.com/in/itay-shabtay-aa5816348) — B.Sc. Computer Science.*
