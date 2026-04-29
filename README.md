# 🎧 SamjhoAI — AI for 1092 Helpline

> \*\*AI for Bharat Hackathon 2026 · PAN IIT Bangalore × Government of Karnataka\*\*  
> Theme 12: AI for 1092 Helpline

\---

## What is SamjhoAI?

**SamjhoAI** (समझो = "Understand") is a real-time AI co-pilot for the Karnataka 1092 citizen helpline. It empowers agents to correctly understand citizens calling in Kannada, Hindi, English, Hinglish, and regional dialects — before responding.

The system listens to the citizen, analyzes emotional state, surfaces a plain-language understanding of the issue, generates a verification question in the citizen's language, and auto-drafts a ticket — all in real time, without replacing the human agent.

\---

## The Problem

The 1092 helpline fails citizens not because agents don't care, but because:

* Language mismatch: agents may not speak the caller's language or dialect
* No confirmation loop: nobody checks if the agent understood correctly before acting
* Manual tickets: 3–5 min per call wasted on typing notes
* Emotional blindness: distressed callers are not identified or handled differently

\---

## Demo

**Open `index.html` in Chrome or Edge — no installation required.**

1. Click any scenario pill (Hindi · Ration Card, Kannada · Road Repair, etc.)
2. Watch the AI Co-Pilot panel update in real time
3. Add your Anthropic API key for live Claude AI analysis

### Screenshots

```
┌─────────────────────────────────────┬──────────────────────────┐
│  1092 HELPLINE — LIVE CALL          │  🤖 AI CO-PILOT          │
│                                     │                          │
│  👤 Ramesh Kumar · Bellary · HI     │  😰 DISTRESSED  85%      │
│                                     │  ──────────────────      │
│  "Mera ration card band kar         │  🧠 Understood Issue:    │
│   diya hai. Mere paas khaana        │  Ration card blocked     │
│   nahi hai. Please help karo."      │  राशन कार्ड बंद          │
│                                     │                          │
│  मेरा राशन कार्ड बंद कर दिया है    │  ✅ Verification:        │
│  "My ration card has been           │  क्या मैं सही समझा?     │
│   blocked. I don't have food."      │  \[Use this] \[Rephrase]   │
│                                     │                          │
│  🎧 Agent: \[typing...]              │  🎫 Auto-Ticket:         │
│                                     │  Dept: Food \& Civil      │
│  \[🎤] \[\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_] \[Send ↵]  │  Priority: 🔴 HIGH       │
└─────────────────────────────────────┴──────────────────────────┘
```

\---

## Features

|Feature|Description|
|-|-|
|🌐 Multilingual|Kannada, Hindi, English, Hinglish, Telugu, Tamil|
|😰 Sentiment Detection|Real-time emotional state (Calm / Confused / Distressed)|
|🧠 Intent Extraction|AI understands issue, department, and priority|
|✅ Verification Loop|AI generates confirmation question in citizen's language|
|🎫 Auto-Ticket|Ticket pre-filled with department, priority, action items|
|💬 Suggested Response|AI-drafted reply in citizen's language|
|📋 Call Log|History of all calls with sentiment and resolution status|
|🔒 Privacy-First|All PII masked before any API call|

\---

## Technical Stack

```
Voice Input    →  Web Speech API (demo) / IndicASR (production)
AI Core        →  Claude claude-sonnet-4-20250514 (Anthropic API)
Frontend       →  React 18 + vanilla CSS (single HTML file)
Backend (prod) →  Node.js / FastAPI
Database       →  PostgreSQL
```

\---

## Getting Started

### Option A — Demo (Instant, No Setup)

```bash
# Just open in Chrome:
open index.html
```

### Option B — With Live AI

1. Get an API key from [console.anthropic.com](https://console.anthropic.com)
2. Open `index.html` in Chrome
3. Enter your API key in the yellow banner at the top
4. Load any scenario and type messages in any language

### Option C — Production Setup (Coming Round 2)

```bash
npm install
cp .env.example .env
# Add ANTHROPIC\_API\_KEY to .env
npm start
```

\---

## Architecture

```
Citizen Voice
     │
     ▼
\[IndicASR / Web Speech API]
     │ transcript
     ▼
\[PII Masking Layer]  ← strips phone, AADHAAR, names
     │ clean transcript
     ▼
\[Claude API — Structured Prompt]
     │ JSON: {sentiment, issue, verification\_q, department, priority, ...}
     ▼
\[React Co-Pilot UI]  ← shows to agent in real-time
     │ agent approves
     ▼
\[Ticket API / 1092 Backend]  ← creates verified ticket
```

\---

## Privacy \& Compliance

* ✅ No raw PII is sent to any hosted LLM API
* ✅ All names, phone numbers, and ID numbers are masked before transmission
* ✅ Every ticket requires explicit agent approval — no automated actions
* ✅ All AI suggestions are logged with agent feedback for audit
* ✅ No modification to existing 1092 telephony infrastructure

\---

## Files

```
samjhoai/
├── index.html                    # Complete working demo (open this)
├── SamjhoAI\_Idea\_Submission.html # Idea document (print to PDF)
├── README.md                     # This file
└── (Round 2: backend/, api/, db/)
```

\---

## Team

|Name|Role|
|-|-|
|\[Shanti Priya]|\[Role]|
|\[Kumar Gaurav]|\[Role]|
|\[Team Member 3]|\[Role]|

\---

## Hackathon

* **Event:** AI for Bharat — PAN IIT Bangalore × Government of Karnataka
* **Theme:** Theme 12: AI for 1092 Helpline
* **Submission:** April 29, 2026

\---

> \*"Understand first. Respond better. Serve every citizen."\*

