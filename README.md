<div align="center">

<img src="frontend/public/logo.png" alt="Consult Scribe" width="120" />

# ⚕️ Consult Scribe

### AI medical scribe for faster consultations

*Turn a doctor–patient conversation into a clinic-ready note — in seconds.*

**Doctors talk. Consult Scribe listens, understands, and drafts a structured clinical note with a ranked differential diagnosis — while the doctor stays in full control of every word.**

<br/>

[![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](#)
[![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)](#)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](#)
[![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)](#)
[![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)](#)
[![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white)](#)

[![Vercel](https://img.shields.io/badge/Live_Demo-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://consult-scribe-web.vercel.app)
[![Render](https://img.shields.io/badge/API_on_Render-46E3B7?style=for-the-badge&logo=render&logoColor=white)](#)
[![GitHub](https://img.shields.io/badge/Source-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/nisha-karithikeyan/CONSULT-SCRIBE---AI-medical-scribe-for-faster-consultations)

### 👉 **[LAUNCH THE LIVE APP](https://consult-scribe-web.vercel.app)** 👈

<br/>

*AI drafts it. The doctor approves it. **Nothing** reaches the patient unreviewed.*

</div>

---

## 📸 See it in action

<div align="center">

### The dashboard — your clinic at a glance
<img src="docs/screenshots/01-dashboard.png" alt="Consult Scribe dashboard" width="100%" />

<br/><br/>

### Clinical consultation review — the AI draft, ready for the doctor's sign-off
<img src="docs/screenshots/03-consultation.png" alt="Clinical consultation review with AI-generated draft" width="100%" />

<br/><br/>

<table>
<tr>
<td width="60%" valign="top">

**Patients, all on file**

Every patient and their full visit history, searchable in a keystroke.

<img src="docs/screenshots/02-patients.png" alt="Patients list" width="100%" />

</td>
<td width="40%" valign="top">

**Beautiful on mobile, too**

Fully responsive — capture a consultation from the ward, right on your phone.

<img src="docs/screenshots/05-mobile-dashboard.png" alt="Mobile dashboard" width="100%" />

</td>
</tr>
</table>

</div>

---

## ✨ Why Consult Scribe?

Every minute a clinician spends typing notes is a minute stolen from the patient in front of them. Consult Scribe gives that minute back.

It sits quietly in the room, captures the consultation as it happens, folds in **live vitals straight from hardware sensors**, and produces a **beautifully structured clinical note** — summary, symptoms, action items, follow-up questions, and a **ranked differential diagnosis with confidence scores** — before the doctor has even reached for the keyboard.

Then it gets out of the way. Every field is editable. Nothing is final until the doctor says so. One click later it's a polished A4 PDF or an email in the patient's inbox.

> **From spoken words to a signed-off clinical report — without breaking eye contact.**

---

## 🚀 What makes it shine

| 🎙️ **Capture, your way** | ⚡ **Intelligence that assists** | 🩺 **The doctor is always in command** |
|---|---|---|
| Type it or speak it — live speech recognition in **English *and* Tamil**, straight from the browser. | A ranked **differential diagnosis** with rationale and confidence, plus an instant structured summary. | Every sentence the AI writes is a *draft*. Edit, rewrite, or discard — approval is a deliberate act. |
| **Live vitals** flow in from a real **ESP32 device** — SpO₂, pulse, IR temperature — or by hand. | Works **online or fully offline** — LLM when configured, a self-contained heuristic when not. | Full **patient history** across every visit, so context is never lost between consultations. |

---

## 🧭 The flow

```
   ┌─────────────┐     ┌──────────────────┐     ┌─────────────────┐
   │  Add patient │ ──▶ │ Capture consult   │ ──▶ │  AI drafts note  │
   └─────────────┘     │  • transcript     │     │  • summary       │
                        │  • live vitals    │     │  • symptoms      │
                        │    (ESP32 feed)   │     │  • action items  │
                        └──────────────────┘     │  • differential  │
                                                   └────────┬─────────┘
   ┌─────────────┐     ┌──────────────────┐     ┌──────────▼─────────┐
   │ Email patient│ ◀── │  Export A4 PDF    │ ◀── │ Doctor reviews &   │
   └─────────────┘     └──────────────────┘     │ approves ✔         │
                                                   └────────────────────┘
```

---

## 🧩 Feature breakdown

| Capability | What you get |
|---|---|
| **Live capture** | Typed transcript or Chrome speech recognition — English + Tamil |
| **Vitals ingestion** | Manual entry **or** ESP32 hardware feed (SpO₂, pulse, IR temperature) over the air |
| **AI draft** | Summary, symptoms, action items, and smart follow-up questions |
| **Differential diagnosis** | Ranked conditions, each with a confidence score and clinical rationale |
| **Human-in-the-loop** | Every field editable; nothing finalizes without explicit doctor approval |
| **Patient history** | Many visits per patient, each with its own doctor, vitals, and report |
| **One-click export** | Clean, print-ready A4 PDF generated in the browser |
| **Patient delivery** | Approved report emailed to the patient via Gmail SMTP |
| **Secure access** | Google OAuth **+** email / password with JWT sessions and hashed credentials |
| **Resilient by design** | Falls back to an offline keyword + vitals heuristic when no AI service is reachable |

---

## 🏗️ Architecture & stack

| Layer | Technology | Role |
|---|---|---|
| **Frontend** | React + Vite + TypeScript | Dashboard, live capture, review workspace, PDF export, email |
| **Backend** | Node.js + Express | REST API, transcript & vitals ingestion, AI drafting, mail delivery |
| **Firmware** | ESP32 (C++/Arduino) | Streams patient vitals to `POST /api/consultations/:id/vitals` |
| **Data** | [lowdb](https://github.com/typicode/lowdb) | Lightweight local JSON store (`backend/data/db.json`, git-ignored) |
| **AI** | Groq / OpenAI LLM, or local Ollama `qwen3` | Drafting engine — with a fully offline heuristic fallback |
| **Deploy** | Render (API + static web) & Vercel (live demo) | Zero-fuss cloud deployment |

<details>
<summary><b>📦 Data model</b></summary>

```
patients        (id, name, age, sex, historyNotes, createdAt)

consultations   (id, patientId, doctorName, status, startedAt, endedAt,
                 transcript, vitals,
                 aiDraft: { summary, symptoms, actionItems,
                            suggestedQuestions, differential },
                 finalReport)
```

`consultations` is the hub — one patient, many visits, each with its own doctor, vitals, and report.
</details>

<details>
<summary><b>🗂️ Repository layout</b></summary>

```
CONSULT_SCRIBE/
├── backend/            # Express API
│   ├── server.js
│   └── src/
│       ├── db.js
│       ├── lib/        # analyze · auth · mailer · providers · stt
│       └── routes/     # auth · patients · consultations
├── frontend/           # React + Vite app
│   ├── public/         # logo, illustrations, splash video
│   └── src/
│       ├── components/  # UI building blocks (+ ui/ primitives)
│       ├── pages/       # Dashboard, Consultation, Patients, Settings, …
│       ├── demo/        # scripted demo walkthrough
│       └── api.ts       # typed API client
├── firmware/           # ESP32 patient-mic / vitals sketch
├── docs/               # architecture, changelog, fix log
├── render.yaml         # Render deployment (API + web)
└── vercel.json         # Vercel deployment (frontend)
```
</details>

---

## ⚡ Quick start

```bash
npm run install:all   # install backend + frontend dependencies
npm run dev           # launch API (:8787) and web app (:5173) together
```

Then open **http://localhost:5173** and you're in. Windows users can simply double-click **`START.bat`** at the repo root.

> **Heads-up:** the frontend build requires the platform-native Rollup/esbuild binaries. If you copied `node_modules` between machines or operating systems, run a fresh `npm run install:all` rather than reusing the folder.

<details>
<summary><b>🔐 Environment variables</b></summary>

**`backend/.env`**

| Variable | Purpose |
|---|---|
| `GOOGLE_CLIENT_ID` | Verify Google sign-in |
| `JWT_SECRET` | Sign app login sessions |
| `GROQ_API_KEY` / `OPENAI_API_KEY` | Enable LLM drafting (else offline heuristic) |
| `GROQ_MODEL` | Override the default model |
| `SMTP_HOST` / `SMTP_PORT` / `SMTP_SECURE` / `EMAIL_USER` / `EMAIL_PASSWORD` / `EMAIL_FROM` | Gmail SMTP delivery — use a Google **App Password**, never the account password |

**`frontend/.env`** *(at the `frontend/` root — Vite does not read `.env` from `src/`)*

| Variable | Purpose |
|---|---|
| `VITE_API_URL` | Backend API base URL (leave unset in dev to use the Vite proxy) |
| `VITE_GOOGLE_CLIENT_ID` | Google OAuth client ID |

Never commit `.env`, secrets, or `backend/data/db.json` (git-ignored patient data).
</details>

<details>
<summary><b>☁️ Deployment</b></summary>

- **`render.yaml`** — two services: `consult-scribe-api` (Node, health check `/api/health`) and `consult-scribe-web` (static build of `frontend/`).
- **`vercel.json`** — frontend deploy, powering the live demo.
</details>

<details>
<summary><b>📚 More documentation</b></summary>

- [`docs/PROJECT_PLAN.md`](./docs/PROJECT_PLAN.md) — full architecture and roadmap
- [`docs/CHANGELOG.md`](./docs/CHANGELOG.md) — release history
- [`docs/FIXES_2026-09-03.md`](./docs/FIXES_2026-09-03.md) — fix log
</details>

---

## 🛡️ Responsible by design

Consult Scribe is a **clinician's assistant, not a replacement for clinical judgment.** The AI only ever produces a *draft*: the treating doctor reviews, edits, and explicitly approves every report before it is exported or sent. Patient data stays in a local, git-ignored store, and secrets never leave your environment.

---

<div align="center">

**Built with care for <b>PEC Techathon 4.0 — Healthcare &amp; Social: AI Medical Scribe</b>**

⭐ *If this project sparks an idea, give it a star and share it.* ⭐

</div>
