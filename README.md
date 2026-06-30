# Customer Onboarding Automation — n8n Workflow

![n8n](https://img.shields.io/badge/n8n-workflow-orange?logo=n8n)
![Groq AI](https://img.shields.io/badge/Groq-llama--3.3--70b-blue)
![Google Drive](https://img.shields.io/badge/Google-Drive-yellow?logo=googledrive)
![Gmail](https://img.shields.io/badge/Gmail-integration-red?logo=gmail)
![Google Sheets](https://img.shields.io/badge/Google-Sheets-green?logo=googlesheets)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

> Fully automated B2B SaaS client onboarding — from form submission to AI-personalized welcome in seconds, not hours.

---

## The Problem

Onboarding a new B2B client typically requires a customer success manager to:
- Manually create a Google Drive folder and share it
- Send a generic welcome email
- Copy client data into a CRM spreadsheet
- Write a personalized follow-up email

This process takes 20–40 minutes per client, is inconsistent, and doesn't scale.

## The Solution

One form submission triggers this entire workflow automatically. New clients receive a professional, personalized experience within **30 seconds** of signing up — while your team focuses on high-value work.

---

## Architecture

```
New Client Form Submission
          │
          ▼
   [Webhook Trigger]
          │
          ▼
[Google Drive: Create Folder]
          │
    ┌─────┴─────┐
    ▼           ▼
[Gmail:      [Sheets:
 Welcome      Add to CRM]
 Email]
    │
    ▼
[Groq AI: Generate
 Personalized Message]
          │
          ▼
[Gmail: Send Personalized
 Onboarding Email]
          │
          ▼
 [Respond to Webhook]
```

### Nodes

| Node | Purpose |
|------|---------|
| **Webhook** | Receives `POST` with `name`, `company`, `email`, `plan` |
| **Google Drive** | Creates dedicated client folder in `Client Folders/` |
| **Gmail (1)** | Sends immediate HTML welcome email with next steps |
| **Google Sheets** | Appends client row to CRM tab with folder link |
| **HTTP / Groq AI** | Calls `llama-3.3-70b-versatile` for personalized message |
| **Gmail (2)** | Sends AI-crafted personalized onboarding plan |
| **Respond to Webhook** | Returns JSON confirmation with folder URL |

---

## Demo Payload

```json
POST /webhook/onboard-client
Content-Type: application/json

{
  "name": "Sarah Chen",
  "company": "NexaFlow Solutions",
  "email": "sarah@nexaflow.io",
  "plan": "Growth"
}
```

**What happens:**
1. Google Drive folder `NexaFlow Solutions - Onboarding` is created
2. Sarah receives a branded HTML welcome email with next-step checklist
3. CRM sheet gets a new row with all client details + folder link
4. Groq AI writes a Growth-plan-specific personalized onboarding message
5. Sarah receives the personalized email mentioning her specific plan benefits
6. Webhook returns `{ "success": true, "folder": "https://..." }`

---

## Setup Guide

### Prerequisites

- n8n instance (self-hosted or cloud)
- Google account with Drive, Gmail, and Sheets access
- Groq API key ([get one free](https://console.groq.com))

### Step 1 — Import the workflow

1. Open n8n → **Workflows** → **Import from File**
2. Upload `workflow.json`

### Step 2 — Configure credentials

| Credential | Where to Create |
|-----------|----------------|
| Google Drive OAuth2 | n8n → Settings → Credentials → New |
| Gmail OAuth2 | n8n → Settings → Credentials → New |
| Google Sheets OAuth2 | n8n → Settings → Credentials → New |
| Groq API (HTTP Header Auth) | Header: `Authorization`, Value: `Bearer gsk_...` |

### Step 3 — Configure nodes

1. **Google Drive node** — set `folderIdOrPath` to your parent folder (e.g., `Client Folders`)
2. **Google Sheets node** — replace `YOUR_GOOGLE_SHEET_ID` with your CRM sheet ID
3. **Groq node** — ensure the credential is attached to the HTTP Request node
4. **Gmail nodes** — set `fromEmail` to your sender address

### Step 4 — Set up Google Sheets

Create a sheet named **CRM** with these columns:

| Name | Company | Email | Plan | Status | Drive Folder | Created At |

### Step 5 — Activate & test

1. Click **Activate** to enable the webhook
2. Copy the webhook URL (shown in the Webhook node)
3. Send a test `POST` request:

```bash
curl -X POST https://your-n8n.domain/webhook/onboard-client \
  -H "Content-Type: application/json" \
  -d '{"name":"Test User","company":"ACME Corp","email":"test@acme.com","plan":"Starter"}'
```

---

## Customization Ideas

- **Add Slack notification** — alert your team channel when a new client onboards
- **Create HubSpot/Notion contact** — replace or supplement the Sheets CRM node
- **Plan-based branching** — use an IF node to send different emails based on plan tier
- **Calendar invite** — auto-schedule the kickoff call with Google Calendar node
- **Stripe webhook** — trigger on successful payment instead of form submission

---

## Tech Stack

- **n8n** — workflow automation engine
- **Groq API** (`llama-3.3-70b-versatile`) — AI message generation
- **Google Drive** — client workspace organization
- **Gmail** — transactional email delivery
- **Google Sheets** — lightweight CRM and audit log

---

## Results

| Metric | Before | After |
|--------|--------|-------|
| Time per onboarding | 20–40 min | < 30 sec |
| Consistency | Variable | 100% |
| Personalization | Manual | AI-generated |
| CRM data entry errors | Common | Zero |

---

## Author

Built by **Dilovar Sam** — AI automation specialist.

[GitHub](https://github.com/dsam-ai) · [Portfolio](https://github.com/dsam-ai?tab=repositories)

---

## License

MIT — free to use, modify, and deploy in your own projects.
