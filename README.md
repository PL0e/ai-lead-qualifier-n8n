# AI Lead Qualifier (n8n + Gemini)

Every new lead is scored by AI in seconds, saved to a Google Sheets CRM, and answered with a personalized reply draft. Hot leads trigger an instant alert, so no good lead waits until tomorrow.

```mermaid
flowchart LR
  A[Lead form] --> B[Business profile + prompt]
  B --> C[Gemini: score 0-100<br/>hot / warm / cold<br/>+ first reply]
  C --> D[Google Sheets CRM]
  C --> E[Gmail draft reply]
  E --> F{Hot lead?}
  F -- yes --> G[Email alert to owner]
```

## What it does
| Step | Detail |
|---|---|
| Capture | Hosted n8n form: name, email, company, website, budget, timeline, message |
| Qualify | Gemini scores fit × intent × budget × urgency (0-100) and tags the lead hot, warm or cold, using **your** ideal-client definition |
| Enrich | Likely service needed, one-line summary, red flags, questions still missing |
| Respond | Personalized first reply saved as a **Gmail draft** (a human approves before anything is sent) |
| Alert | Hot leads email the owner immediately with the summary |
| Log | Every lead lands in Google Sheets with score, tier and status `New` |

If the AI call fails, the lead is still saved with status `AI error - check manually`, so no lead is lost.

## Example
Input: *"We're a 3-location dental clinic, need a new website with online booking before March. Budget around $5k."*

| score | tier | service | missing_info |
|---|---|---|---|
| 88 | hot | Website design + online booking | Which booking system do you use now? · Do you have brand assets? |

## Setup (about 10 minutes)
1. In n8n: **Import from file** → `workflow.json`.
2. **Business profile + prompt** node: edit `BUSINESS` (services, ideal client, your name).
3. **Gemini: score lead**: create a *Header Auth* credential. Name `x-goog-api-key`, Value = your [Gemini API key](https://aistudio.google.com/apikey).
4. **Save to CRM**: connect Google Sheets and paste your sheet URL. Create a tab `Leads` with these headers:
   `submitted_at, name, email, company, website, budget, timeline, message, score, tier, service, summary, red_flags, missing_info, reply_subject, reply_body, status`
5. **Gmail** nodes: connect Gmail (OAuth2). In *Gmail: alert me*, replace `you@example.com`.
6. Activate the workflow and share the form's Production URL (or embed it on a website).

## Tech
n8n · Gemini API (JSON mode) · Google Sheets · Gmail · JavaScript (Code nodes)

## Ideas to extend
Website and LinkedIn enrichment, round-robin assignment to sales reps, auto-booking a call with Calendly for hot leads, Slack or WhatsApp alerts.

---
Built by Glendell Dia, AI automation & web specialist. [Hire me / contact](https://github.com/PL0e)
