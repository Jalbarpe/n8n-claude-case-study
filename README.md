# Case Study — n8n + Claude API Lead Orchestration System

> Production automation that orchestrates Meta Lead Ads into a multi-channel outreach pipeline (WhatsApp, Email, Voice) with LLM-powered classification and conversational agents.
>
> *Client anonymized per NDA. Stack, architecture, patterns and results are accurate as shipped.*

---

## Overview

A US-based client needed to scale lead response across Meta Lead Ads, WhatsApp, email and voice — without hiring more SDRs. I designed and shipped a production system built on **n8n as the orchestration layer**, with **Claude API powering classification and conversation**, and backend integrations across Twilio, SendGrid, Meta Graph API and Google Workspace.

- **Timeline:** ~3 weeks from kickoff to production
- **Status:** Live, running 24/7
- **Scale:** 8,700+ leads in CRM, 15 active workflows, hundreds of messages/day

---

## Stack

| Layer | Technology |
|---|---|
| Orchestration | n8n Cloud — 15 active workflows |
| LLM | Anthropic Claude (Haiku for classification, Sonnet for conversation) |
| Messaging | Twilio (WhatsApp Cloud API, Voice, SMS A2P 10DLC) |
| Email | SendGrid with Gmail/Yahoo 2024 deliverability compliance |
| Lead capture | Meta Graph API (Lead Ads webhooks) |
| CRM / state | Google Sheets + Apps Script dashboard |
| Scripting | JavaScript (n8n Code nodes), Google Apps Script |

---

## Architecture

```
Meta Lead Ads webhook
        │
        ▼
 n8n main workflow (41 nodes)
        │
        ├─► Claude Haiku — classify {language, interest, buyer_type, reason}
        ├─► Round-robin advisor assignment (schedule-aware, sticky by email)
        ├─► Google Sheets upsert (matching column: email)
        ├─► SendGrid welcome email (templated, multi-language)
        ├─► Twilio WhatsApp welcome (approved UTILITY template)
        └─► SendGrid advisor notification

 Parallel workflows:
        ├─► WhatsApp conversational bot (Claude Sonnet, 4-layer prompt defense)
        ├─► Follow-up sequences (48h, 5d) with rate-limited batching
        ├─► Inbound email monitoring
        ├─► Voice call events (incoming, outgoing, voicemail, missed)
        ├─► SendGrid bounce handler
        └─► Error catch-all + daily metrics sync
```

---

## Technical highlights

### 1. n8n as orchestration, not logic

LLM calls sit behind HTTP Request nodes with `httpHeaderAuth` credentials — no hardcoded API keys. State lives in `$getWorkflowStaticData('global')`. Side effects are isolated with `onError: continueRegularOutput` so one bad lead never tanks the batch.

### 2. Defensive prompt engineering (4-layer design)

The conversational WhatsApp bot had a subtle failure mode: Claude was reproducing inline tags like `[FIRST_MESSAGE]` from the prompt scaffolding. Fixed with a 4-layer defense:

1. **Deterministic turns 1–2** — welcome and brand philosophy are hardcoded per detected language (EN/ES/FR), not LLM-generated. Turn counter lives in workflow static data keyed by phone number.
2. **Clean system prompt** — removed scaffolding tags entirely.
3. **Input sanitization** — `stripTags()` runs over history read from Sheets before building the messages array.
4. **Output sanitization** — Claude's response is cleaned before hitting Twilio.

### 3. Webhook reliability — fixing a duplicate-execution bug

Meta Lead Ads webhook was triggering **double executions** in production. Root cause: `responseMode: "responseNode"` with a Respond node placed after a 25–34s pipeline. Meta's webhook timeout is ~20s → retry fires → workflow runs twice.

**Fix:** switched to `responseMode: "onReceived"` with immediate HTTP 200 response, then let the rest of the workflow run async. Duplicates dropped to zero.

### 4. Rate-limit strategy for Google Sheets

With 8,700+ rows in the CRM sheet, burst reads saturated the Sheets API. All read nodes got `retryOnFail: true, maxTries: 7, waitBetweenTries: 10000` — up to 70s of exponential-style retries per node. Zero failed runs since deployment.

### 5. Email deliverability — Gmail/Yahoo 2024 compliance

Migrated all sends from Gmail OAuth → SendGrid. Then hit spam filters hard until:

- **Anti-spam pattern:** `fromEmail` = sender with reputation history, `replyToEmail` = new address without history.
- **List-Unsubscribe headers** added to every send (`<mailto:unsubscribe@...>` + `List-Unsubscribe-Post: List-Unsubscribe=One-Click`).
- **SPF + DKIM + DMARC** configured at DNS level.
- Result: sender reputation climbed from **84% → 94%**, deliverability stabilized at **~92%**.

### 6. Round-robin with schedule-aware fallback

Advisor assignment logic, in priority order:

1. Available AND in schedule
2. In schedule only
3. Available only
4. Any advisor

A subtle bug: `disp === 'si'` didn't match `'Sí'` with accent (`'sí'.toLowerCase() === 'si'` is `false`). Fixed by normalizing both cases. Small bug, big impact — every Sunday's leads were landing on a single advisor.

### 7. Observability from day one

- Every node tagged with SendGrid `category` for analytics
- Error catch-all workflow for any failure across the system
- Apps Script web-app dashboard showing real-time metrics: deliverability, error labels in plain language (`63049 → "Template paused by Meta"`), top bounces, WhatsApp delivery/read rates, advisor load

---

## Results (production, steady state)

| Metric | Value |
|---|---|
| Email deliverability (7d) | **91.93%** |
| Email open rate (7d) | 13.45% |
| SendGrid sender reputation | **94%** |
| Spam reports (total) | 1 |
| WhatsApp delivery (UTILITY template) | 86% (excluding unreachable numbers) |
| Webhook duplicate executions | 0 (down from ~30%) |
| Active workflows | 15 |
| CRM scale | 8,700+ leads |

---

## What I'd apply to a similar engagement

- **Start with observability.** A dashboard showing deliverability, error labels, and throughput is worth building on day one — it's how you earn trust with the client.
- **n8n is the glue, not the brain.** Keep LLM logic behind clean HTTP nodes with header auth. Keep secrets out of the workflow JSON.
- **Prompt-engineer defensively.** Deterministic paths where turns are predictable, sanitization on both sides, strict separation between system context and user content.
- **Isolate side effects.** `onError: continueRegularOutput` on Twilio/SendGrid nodes, so one bad record never tanks a batch of 200.
- **Compliance matters for deliverability.** Gmail/Yahoo 2024 rules are non-negotiable — List-Unsubscribe, SPF/DKIM/DMARC, sender reputation management.

---

## About me

Kefren Jonathan Albarracín Peña — AI automation engineer based in Colombia. I build production systems that combine n8n, Claude/OpenAI APIs, and Node.js backends for clients in real estate, retail, health and finance.

- GitHub: [github.com/Jalbarpe](https://github.com/Jalbarpe)
- Available for engagements through Upwork.
