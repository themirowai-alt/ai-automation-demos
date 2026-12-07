# AI Automation Demos — n8n + LLM

Production-style n8n workflows that put an LLM inside real business processes. Each demo ships with the importable workflow JSON and a small front-end to try it.

![Lead qualification](docs/01-lead-qualification-result.png)

## 1 · AI Lead Qualification → CRM

**Problem:** inbound leads wait hours for a reply and all get the same treatment.

**Flow:** `Webhook` → `LLM scores the lead 1–10 (need, budget, urgency, fit)` → `Parse` → `Log in CRM (Google Sheets)` → `Hot lead? → Telegram alert to sales` / `else → personalised nurture email` → `Respond`

- Structured JSON output with a reason, next action and reply draft
- Guardrails in the prompt: the model may only reference what the lead wrote, never invent stats or promises
- Runs on DeepSeek via OpenRouter: under $0.001 per lead

![Workflow](docs/01-lead-qualification-workflow.jpg)

## 2 · Client Onboarding Automation for Agencies

**Problem:** every new client means an hour of copy-paste and forgotten steps.

**Flow:** `Contract signed / payment webhook` → `LLM builds the onboarding plan from the sales-call notes` → `Drive folders` + `Notion project page` + `Welcome email` → `Respond`

Generates the welcome email, the kickoff agenda, a checklist with owner and due day, the folder structure and the risks flagged from the notes.

![Onboarding](docs/02-client-onboarding-result.png)

## Run it

1. Start n8n (`npx n8n start` or Docker) and import `*/workflow.json`.
2. Create a **Header Auth** credential: `Authorization: Bearer <your OpenRouter key>`, and select it in the AI node.
3. Publish the workflow, then serve the forms: `python3 -m http.server 8765` and open `http://localhost:8765/01-lead-qualification/form.html`.

Google Sheets, Telegram, Gmail, Drive and Notion nodes ship disabled. Connect your accounts and enable them.

---

Built by **Adrián Félix**: AI automation developer. Need something like this for your business? [Hire me on Upwork](https://www.upwork.com/freelancers/~01b519533304ccfdce)
