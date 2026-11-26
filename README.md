# TUTORO AI 🤖

### A bilingual WhatsApp sales & booking agent for tuition centres

> 🚧 **Status: In progress.** The core agent, booking flow, admin dashboard and evaluation harness work end to end. Some modules are prototypes and are listed honestly under [Known limitations](#-known-limitations) and the [Roadmap](#-roadmap).

**TUTORO AI** handles a tuition centre's inbound WhatsApp enquiries: it answers questions about fees and subjects, qualifies the lead, registers the student, books a free trial class, and hands over to a human when a conversation needs one. It replies in the language the customer writes in (English, Bahasa Malaysia, or Manglish mixes).

It was built for a real Malaysian use case: small tuition centres run almost entirely on WhatsApp, and staff spend their day re-answering the same questions and copying details into spreadsheets.

---

## 🎥 Demo

> **▶ Demo video:** `ADD-YOUR-VIDEO-LINK-HERE`

The live demo page (`/demo`, enabled with `DEMO_MODE=1`) is a WhatsApp-style chat that runs the **same agent pipeline** as the WhatsApp webhook, without Twilio's message limits. A typical run: ask about fees in English → ask about Science in Malay (not offered) → register a student → book a trial → watch the seat appear on the admin timetable → cancel and watch it free up.

<!-- Add 3 screenshots here: chat, student profile, timetable -->

---

## ✨ What works today

| Area | Status |
|---|---|
| Bilingual conversation (English / Malay / Manglish), replies in the customer's language | ✅ |
| RAG over the centre's FAQ (FAISS + FastEmbed), plus core facts pinned in the prompt | ✅ |
| Step-by-step registration (name → parent or student → child → form → email/address → subjects), saved progressively | ✅ |
| Returning-customer recognition by WhatsApp number | ✅ |
| Trial booking from a **database timetable**, with seat capacity | ✅ |
| Cancel booking → seat released; double-cancel is refused | ✅ |
| Reschedule: books the new class first, releases the old seat only after | ✅ |
| Optional **Google Calendar** conflict check and event creation (skipped when not configured) | ✅ |
| Sibling registration and waitlist tools | ✅ |
| Human handoff: pauses the bot for that chat and tells the customer a person will reply | ✅ |
| Guardrails: refuses invented discounts, unlisted subjects and prompt-injection attempts | ✅ |
| Admin dashboard: classes, weekly timetable, student directory + profiles, analytics | ✅ |
| Twilio webhook signature validation | ✅ |
| Evaluation harness (73 cases) with a measured before/after | ✅ |
| Admin WhatsApp notifications, 24h reminders | 🧪 Prototype code, not wired in yet |
| Multi-tenant (multiple centres), payments, voice notes | 🗺️ Planned |

---

## 🏗️ Architecture

```mermaid
flowchart TD
    A[Customer on WhatsApp] --> B[Twilio]
    B --> C["FastAPI<br/>/webhook/whatsapp"]
    D["Demo page<br/>/demo"] --> E
    C --> E[Load chat history from Redis]
    E --> F["LangChain tool-calling agent<br/>Groq · gpt-oss-120b"]
    F --> G[query_knowledge_base<br/>FAISS + FastEmbed]
    F --> H[(PostgreSQL<br/>leads · bookings · timetable)]
    F --> I[Google Calendar<br/>optional]
    F --> J[request_human_handoff<br/>pauses bot in Redis]
    F --> K[Reply saved to Redis and sent back]
    L[Admin dashboard<br/>Jinja2 + Tailwind] --> H
```

**One turn:** the webhook receives a message → loads the last messages for that phone number from Redis → the agent decides which tools to call → replies → the reply is stored and sent back. Every tool receives the customer's **real WhatsApp ID from the server**, not the model's copy of it (see [What the evaluation found](#-what-the-evaluation-found)).

### Agent tools

| Tool | Purpose |
|---|---|
| `query_knowledge_base` | RAG lookup over the FAQ (fees, subjects, hours, policies) |
| `get_lead_info` | Check whether this number is a returning customer |
| `save_lead` | Save or update registration details as they are collected |
| `check_available_classes` | List real classes with free seats from the timetable |
| `book_trial` | Book a class: row lock, capacity check, duplicate check, optional Calendar event |
| `check_my_booking` | Look up the customer's active bookings |
| `cancel_my_booking` | Cancel a booking and release its seat |
| `reschedule_booking` | Book the new class first, then release the old seat |
| `add_sibling` | Register another child under the same parent |
| `join_waitlist` | Add the customer to a waitlist when no seat fits |
| `request_human_handoff` | Pause the bot and escalate to staff |

### Data model (PostgreSQL)

| Table | Key columns |
|---|---|
| `leads` | phone (unique), parent name, email, address, language, child name, form/year, subjects, stage |
| `bookings` | lead_id, phone, appointment_start/end, subjects, status (`confirmed`/`cancelled`), google_event_id, notes |
| `class_schedules` | form_year, subject, day_of_week, start/end time, max_capacity, current_enrolled |
| `students` | lead_id, name, form_year, subjects (siblings) |
| `waitlist` | phone, parent/student name, subjects, preferred_day |
| `admin_users` | username, hashed password (bcrypt) |

Redis holds per-phone chat history (`chat_history:<phone>`), the handoff pause flag, and password-reset tokens.

---

## 📊 Admin dashboard

Log in at `/login` (username `admin`).

| Page | What it does |
|---|---|
| `/dashboard` | Totals; add, edit and delete recurring classes |
| `/timetable` | Weekly Monday–Sunday grid with live seat bars (green / amber / full) |
| `/students` | Searchable student directory; click a row to open a profile |
| `/students/<id>` | Parent and student details, siblings, bookings with trial dates, waitlist, and a **Cancel & free seat** button |
| `/analytics` | Unique leads, converted leads, conversion rate, confirmed vs cancelled bookings, seat occupancy, popular subjects |

Conversion is **unique leads with at least one confirmed booking ÷ unique leads**.

---

## 🧪 Evaluation

`tests/eval/` contains a 73-case bilingual evaluation that runs the **real agent** (real prompt, model, tool schemas and retriever) with Postgres, Redis and Twilio replaced by in-memory fakes that record every tool call, so nothing real is booked.

**Case mix:** fees, discounts (anti-hallucination), subjects (including ones that are *not* offered), schedule, general info, Manglish, typo-heavy input, language matching, tool use, documented gaps, human handoff, adversarial prompts, out-of-scope questions and edge cases.

**Scoring:** an LLM judge for factual correctness and behaviour, Ragas for faithfulness and context precision, and deterministic checks for tool calls and for whether tools received the real WhatsApp ID.

| Metric | Baseline | After fixes |
|---|---|---|
| Behaviour pass rate | 61% (22/36) | **83%** (30/36) |
| Tool calls carrying the correct WhatsApp ID | **0%** (0/7) | **84%** (36/43) |
| Factual correctness | 67% (24/36) | 69% (25/36) |
| Context precision (Ragas) | 0.81 | 1.00 |
| Faithfulness (Ragas) | 0.53 | 0.50 |

**How to read this honestly**
- These are **single-run, LLM-judged** numbers on a small set, so treat them as directional.
- The first judge only saw a narrow reference answer and marked correct replies down when they added *true* facts (the registration fee, the free trial). Factual correctness is therefore understated. The harness now gives the judge the full FAQ as source of truth, but the full set has not been re-run since.
- Faithfulness only sees text the agent retrieved, and after the fixes more answers come from facts pinned in the prompt, so that number is a grounding score rather than a hallucination rate.
- The tool-call metric originally required a knowledge-base call on every factual question, which over-penalised answers served from the prompt. The harness now scores **action tools only**; a re-run is pending.
- The baseline runs are kept in `tests/eval/results_baseline/`.

**Run it** (use a separate virtualenv; Ragas conflicts with the pinned LangChain versions):

```bash
pip install ragas==0.2.15 datasets==3.6.0 pyarrow==17.0.0 "pandas<2.3" tabulate
python tests/eval/run_eval.py collect --limit 20   # resumable; repeat until done
python tests/eval/run_eval.py score
```

### 🔎 What the evaluation found

The eval surfaced real defects that unit tests would not have, all since fixed:

| Finding | Fix |
|---|---|
| The agent could not see the customer's WhatsApp number (it was passed as an input the prompt never used), so it asked customers for their phone and logged handoffs for `N/A` | The server now injects the real ID and every tool uses it, ignoring the model's copy |
| The model sometimes passed the number without the `whatsapp:` prefix, creating **duplicate leads** and making the bot re-ask questions | One canonical phone resolved in the tool layer |
| 8 of 72 replies were empty or cut off: a reasoning model was spending the whole `max_tokens` budget on hidden reasoning | Raised the token budget; safe fallback message |
| Invented policies (no registration fee, "closed on public holidays") when it skipped retrieval | Core facts pinned in the prompt plus a "say you don't know" rule |
| The schedule tool shared an async engine across threads and failed with an event-loop error | Fresh engine per tool call |
| Cancelling a booking never released its seat | Seat accounting inside the booking service, tested for double-cancel and full classes |

---

## 🛠️ Tech stack

| Layer | Technology |
|---|---|
| API | FastAPI, Uvicorn |
| Agent | LangChain tool-calling agent |
| LLM | Groq: `openai/gpt-oss-120b` |
| RAG | FAISS, FastEmbed (`BAAI/bge-small-en-v1.5`) |
| Database | PostgreSQL (async SQLAlchemy + asyncpg), e.g. Neon |
| Cache / state | Redis, e.g. Upstash |
| Messaging | Twilio WhatsApp API |
| Scheduling | Google Calendar API (optional) |
| Admin UI | Jinja2 + Tailwind (CDN) |
| Auth | bcrypt (passlib), session cookie stored in Redis |
| Observability | Sentry (optional) |
| Evaluation | Ragas + custom LLM-judge harness |
| Language | Python 3.12 |

---

## 📂 Project structure

```
tutoro-ai/
├── app/
│   ├── main.py                  # FastAPI app, admin pages and admin API
│   ├── config.py                # Settings from environment / .env
│   ├── agents/sales_agent.py    # System prompt, agent tools, executor
│   ├── routers/
│   │   ├── webhook.py           # Twilio WhatsApp webhook (signature validated)
│   │   └── demo.py              # /demo chat page (DEMO_MODE=1 only)
│   ├── tools/
│   │   ├── knowledge_base.py    # FAISS + FastEmbed retrieval
│   │   ├── booking_service.py   # Booking, cancel, reschedule, seat accounting
│   │   ├── schedule_tool.py     # Class availability from the timetable
│   │   ├── calendar_tool.py     # Google Calendar helpers (optional)
│   │   ├── handoff.py           # Human handoff
│   │   ├── analytics.py         # Dashboard metrics
│   │   ├── notifications.py     # Admin WhatsApp alerts (prototype)
│   │   ├── reminders.py         # Reminder logic (prototype)
│   │   └── email_auth.py        # Password-reset email
│   ├── models/                  # SQLAlchemy models
│   ├── db/                      # Engine, Redis client, CRUD helpers
│   └── templates/               # Admin dashboard pages
├── knowledge_base/
│   ├── docs/                    # FAQ in English and Malay
│   └── index/                   # Pre-built FAISS index
├── tests/
│   ├── eval/                    # 73-case evaluation harness + baseline results
│   └── ...                      # Early smoke and integration scripts
├── seed_demo.py                 # Seeds a demo timetable
├── requirements.txt
└── .env.example
```

---

## 🚀 Getting started

**Prerequisites:** Python 3.12, a PostgreSQL database, a Redis instance, a Groq API key. Twilio and Google Calendar are optional for local use.

```bash
git clone https://github.com/Shaarwesh/TutoroAI.git
cd TutoroAI

python -m venv venv
# Windows:  venv\Scripts\activate
# macOS/Linux:  source venv/bin/activate

python -m pip install -r requirements.txt
cp .env.example .env        # then fill in your values
```

### Configure

Fill in `.env` (see the table below). For Neon, end the connection string with `?ssl=require`. On the **first run**, `ADMIN_INITIAL_PASSWORD` must be set to at least 12 characters; it creates the `admin` user.

### Seed a timetable and start the app

```bash
python seed_demo.py                                   # 14 demo classes (safe to re-run)
DEMO_MODE=1 python -m uvicorn app.main:app --port 8000
```

On Windows PowerShell set the flag first: `$env:DEMO_MODE="1"`.

Then open:
- **http://localhost:8000/demo** for the chat demo
- **http://localhost:8000/login** for the admin dashboard

The FAISS index is committed. To rebuild it after editing the FAQ: `python -m app.tools.knowledge_base`.

### Connect real WhatsApp (optional)

```bash
ngrok http 8000
# Twilio console → WhatsApp sandbox → "When a message comes in":
# https://<your-ngrok>.ngrok-free.app/webhook/whatsapp
```

### Environment variables

| Variable | Purpose |
|---|---|
| `GROQ_API_KEY` | LLM access |
| `DATABASE_URL` | PostgreSQL connection (`postgresql://…`; converted to asyncpg automatically) |
| `REDIS_URL` | Redis connection (`rediss://…` for TLS providers) |
| `ADMIN_INITIAL_PASSWORD` | First admin password (≥ 12 chars, used only when no admin exists) |
| `DEMO_MODE` | `1` enables the `/demo` page |
| `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_WHATSAPP_NUMBER` | WhatsApp messaging (optional locally) |
| `GOOGLE_CALENDAR_ID`, `GOOGLE_SERVICE_ACCOUNT_FILE` | Calendar events. **Leave the ID empty to skip Calendar.** |
| `ADMIN_RECOVERY_EMAIL`, `SMTP_EMAIL`, `SMTP_PASSWORD` | Password-reset email |
| `ADMIN_WHATSAPP_NUMBER` | Admin alerts (prototype) |
| `SECRET_KEY`, `APP_ENV`, `PORT`, `SENTRY_DSN` | App settings |

Secrets live in `.env` and `app/credentials/`, both git-ignored. Never commit them.

---

## ⚠️ Known limitations

- **Admin alerts and reminders are not wired in.** The notification and reminder modules exist but nothing calls them yet.
- **Bookings link to classes through a note** (`Class ID: n`) rather than a foreign key. Seat accounting is tested for this, but a `class_id` column with a migration is the cleaner design.
- **"Upcoming trials" analytics** are not available yet; bookings do store a real trial date, but there is no calendar-style drill-down.
- **Retrieval is English-tuned.** The embedding model is English-only, so Malay and Manglish retrieval relies on pinned prompt facts and is a known weak spot.
- **Evaluation is small and single-run**, and the latest rule changes have not been re-scored (see the evaluation notes).
- **LLM behaviour is non-deterministic.** The same message can occasionally get different replies, and a tool failure can lead the model to guess a reason. Human handoff exists for sensitive cases.
- **Free-tier limits:** Groq's daily token cap and Twilio sandbox message caps constrain long demos. Hence the `/demo` page.
- No CI pipeline or Docker image yet.

---

## 🔮 Roadmap

- [ ] `class_id` foreign key on bookings, with a migration
- [ ] Wire up admin WhatsApp notifications and 24-hour reminders
- [ ] Reschedule and delete-student actions in the admin dashboard
- [ ] Multilingual embeddings; re-run the full evaluation with the stricter judge
- [ ] Multi-tenant mode (several centres or salons, isolated knowledge bases)
- [ ] Payment links (DuitNow / Billplz) after booking
- [ ] Voice-note transcription
- [ ] CI, Dockerfile and a hosted demo

---

## 📄 License

Developed for educational and portfolio purposes. Source code and materials should not be redistributed, commercially used, or reproduced without permission.

---

*Built by [Shaarweshwary Saravanan (Shaw)](https://github.com/Shaarwesh)*
