# AI Sales Outreach Tool

A single-file HTML app that generates personalized sales emails and SMS messages for leads using AI. No backend, no install — open the file in a browser and go.

## What it does

- **Upload leads** as a PDF or image, or **scrape leads** live from Google Places by keyword and location
- **Enrich leads** with email addresses via Hunter.io
- **Generate personalized emails and SMS** for each lead using OpenAI (GPT-4o) or Google Gemini
- **Send emails** directly via Gmail or Outlook OAuth (no SMTP credentials needed)
- **Send SMS** via your own Twilio number through a serverless proxy you deploy in 5 minutes
- **Multi-session** — maintain separate lead campaigns in the sidebar, all persisted across refresh

---

## Quick start

1. Open `lead-emailer.html` in any modern browser (Chrome, Edge, Firefox, Safari)
2. Click **Settings** and follow the Getting Started checklist inside
3. At minimum, paste an AI API key — everything else is optional

---

## API keys and credentials

All credentials are stored in your browser's `localStorage`. Nothing is sent to any server except the API you are calling directly.

### Required

| Credential | Where to get it | Used for |
|---|---|---|
| **AI API key** | [platform.openai.com](https://platform.openai.com/api-keys) or [aistudio.google.com](https://aistudio.google.com/app/apikey) | Generating emails and SMS |

### Optional — Lead generation

| Credential | Where to get it | Used for |
|---|---|---|
| **Google Maps API key** | [Google Cloud Console → Credentials](https://console.cloud.google.com/apis/credentials) | Searching businesses via Google Places |
| **Hunter.io API key** | [hunter.io/api-keys](https://hunter.io/api-keys) | Finding email addresses for discovered businesses |

> When creating the Google Maps key, enable **Places API (New)** specifically. The legacy "Places API" will not work.

### Optional — Email sending

| Credential | Where to get it | Used for |
|---|---|---|
| **Gmail OAuth Client ID** | [Google Cloud Console → OAuth 2.0](https://console.cloud.google.com/apis/credentials) (Web app type) | Sending via Gmail |
| **Outlook OAuth Client ID** | [Azure App Registrations](https://portal.azure.com/#view/Microsoft_AAD_RegisteredApps) (SPA type) | Sending via Outlook / Microsoft 365 |

### Optional — SMS sending

SMS requires a one-time Twilio Function deployment (~5 minutes):

1. Sign up at [twilio.com](https://twilio.com) — free trial gives ~$15 credit (~1,900 SMS)
2. Buy a phone number in the Twilio Console (~$1/month)
3. Go to **Console → Functions & Assets → Services** → Create Service
4. Add a Function with path `/send-sms` and paste the code from the Settings modal
5. Add environment variable `FROM_NUMBER` = your Twilio number (e.g. `+12025551234`)
6. Click **Deploy All**, copy the Function URL, paste it into Settings

> SMS sends from your Twilio number, not your personal phone number.

---

## How it works

```
User browser
  │
  ├─ AI generation ──────────► OpenAI / Gemini API
  │
  ├─ Lead discovery ─────────► Google Places API (New)
  │                └─────────► Hunter.io (email enrichment, optional)
  │
  ├─ Email send ─────────────► Gmail API  (OAuth via Google GSI)
  │                └─────────► Outlook Graph API (OAuth via MSAL)
  │
  ├─ SMS send ───────────────► Twilio Function (user-deployed proxy)
  │                               └──────────► Twilio REST API
  │
  └─ State persistence ──────► localStorage (browser)
```

The app is intentionally single-file with no build step. All state lives in `localStorage` under the key `lg_app_state`. Sessions survive refresh unless you clear site data or upload files large enough to hit the ~5 MB quota (the app handles quota errors gracefully by dropping binary data while keeping extracted text and generated emails).

---

## Supported AI providers

| Provider | Model | Notes |
|---|---|---|
| OpenAI | GPT-4o | Supports image leads (screenshots) |
| Google Gemini | gemini-1.5-pro | Supports image and PDF leads natively |
| Anthropic | — | Blocked — Anthropic's API does not allow direct browser requests (CORS). A server-side proxy would be required. |

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| "Google Identity Services not loaded" | Hard-refresh (Ctrl/Cmd+Shift+R) with internet connected |
| Gmail popup blocked or never appears | Allow popups for this page in browser settings |
| "Could not parse AI output" | Regenerate, or check API key quota. Switch provider if it persists |
| "Google Places error" on Find Leads | Enable **Places API (New)** in Google Cloud Console — not the legacy Places API |
| SMS fails with HTTP 403/401 | Redeploy the Twilio Function and confirm `FROM_NUMBER` env var is set |
| Sessions lost after refresh | localStorage was cleared or quota exceeded by large file uploads |

---

## Security notes

- All API keys are stored in **unencrypted browser localStorage**. Do not use this tool on a shared or public computer.
- The app makes direct API calls from your browser — your keys are visible in the browser's network tab.
- The Twilio Function is deployed under your own Twilio account. Your Twilio credentials never touch this file.
- All user-generated content rendered in the UI is HTML-escaped to prevent XSS.
