# Finio

[Project walkthrough and demo video](https://ammarhannun.github.io/projects/finio.html#demo) · [Portfolio](https://ammarhannun.github.io/)

**An AI personal-finance app.** Upload a bank statement (CSV or PDF) and Finio turns it into a clear picture of your money: LLM-categorised spending, what you *usually* earn and spend, recurring bills, unusual charges, forecasts, and a coach that answers questions about your real numbers and can fix its own mistakes when you tell it to.

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-locked-009688?logo=fastapi&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Auth%20%2B%20pgvector-3ECF8E?logo=supabase&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-optional-412991?logo=openai&logoColor=white)
![Tests](https://img.shields.io/badge/tests-launch%20regressions-2f8f4e)

> ⚠️ **General information only, not financial advice.**

---

## Features

- **Statement parsing** — CSV and text-based PDF statements, normalised across bank export formats, with merchant-name cleaning (`ENGIE ENERGY AU` → `ENGIE`).
- **Categorisation with review** — when AI is enabled, an LLM classifies merchants, with keyword rules and Naive Bayes as offline fallbacks. Uncertain cases are shown to the user. A held-out evaluation of 15 merchants found **86.7% accuracy with the model and 20% offline** (`python -m eval.run_eval`); this small test is not a guarantee for every bank or merchant.
- **Quick questions** — when Finio cannot confidently classify a merchant or transfer, it asks up to **6 short questions**, ranked by money at stake. Corrections can be reused on future uploads.
- **"What I usually spend"** — Day / Week / Month show your real averages over your whole history (complete calendar months only), not a partial latest slice. "All" shows true all-time totals.
- **Spending over time** — a month-by-month chart of what you spent versus kept, plus your top merchants.
- **Recurring bill detection** — statistical (interval regularity + amount stability), not keyword guessing.
- **Unusual-charge detection** — compares charges with a merchant's history where available, otherwise with the category. It works only on uploaded transactions, not live bank activity.
- **Forecasts** — rough next-month spending and goal projections from uploaded history. A cash runway appears only when a same-day statement balance is available; historical net savings are not an account balance.
- **Spend Check** — a rough purchase scenario using an optional current balance entered by the user or a same-day statement balance. Without one it says it cannot assess; it does not approve purchases.
- **AI coach, everywhere** — a floating assistant on every page that you can split-screen with the app. It uses **tool-calling** over your real transactions for exact figures, answers concept questions from a **RAG** knowledge base, keeps **multiple named conversations**, and can **propose transaction fixes you apply with one click**.
- **Account isolation and control** — per-user Supabase access rules, financial-data export/deletion, explicit replacement confirmation. Parsed data is hosted in the operator's Supabase project; AI-enabled features send relevant context to OpenAI. See `frontend/privacy.html`.
- **Safe uploads** — authenticated, preview-before-save, 10 MB / 20,000 rows / 200 PDF pages, atomic database commit, saved goals and budget preferences retained.
- **Public sample** — `frontend/demo.html` works without an account or AI request.

## Tech stack

| Layer | Tech |
|---|---|
| Backend | Python, **FastAPI** |
| ML / data | **scikit-learn** (Naive Bayes, TF-IDF), **pandas**, NumPy |
| AI | **OpenAI** (`gpt-4o-mini` categoriser + coach, `text-embedding-3-small`) — optional, with fallbacks throughout |
| Retrieval | TF-IDF by default; **embeddings + Supabase pgvector** when configured |
| Data / auth | **Supabase** (Postgres, Auth, pgvector, RLS) |
| Frontend | Dependency-free **HTML / CSS / JS** + Chart.js |
| Quality | 140+ Python checks, launch regressions, isolated PostgreSQL/RLS tests, frontend checks and an **AI evaluation harness** |

## AI / ML highlights

- **Layered categoriser, model first** — the LLM decides every merchant, given its amount, frequency and raw bank description, because a keyword list cannot tell that `CALTEX WOOLWORTHS FUEL` is fuel rather than groceries. Keyword rules and Naive Bayes catch what it is unsure about and carry the whole job offline. An unconfident answer never sets a category — it becomes a quiz question. Your corrections outrank all three and are fed back as training examples, so it personalises to you.
- **Human-in-the-loop by design** — the model reports a confidence per merchant; low-confidence cases become the quiz instead of silent wrong guesses.
- **RAG with graceful degradation** — semantic search (embeddings → pgvector) when configured, automatically falling back to TF-IDF, so retrieval always works.
- **Tool-using coach** — the LLM calls typed tools (`category_total`, `filter_transactions`, `spend_check`, `lookup_concept`, `propose_reclassification`) to compute on real data rather than hallucinate figures. Write actions are always confirmed by the user.
- **Measured, not assumed** — see the evaluation harness below.
- **Runs with no API key at all** — rule-based coach, TF-IDF retrieval, template insights.

## Evaluation

```bash
python -m eval.run_eval              # all suites
FINIO_DISABLE_LLM=1 python -m eval.run_eval --no-coach # offline, no API calls
```

| Suite | Metric | Baseline |
|---|---|---|
| Categoriser | accuracy / macro F1 on 71 labelled merchants | **98.6% / 0.883** |
| Categoriser | accuracy on 15 **held-out** merchants no keyword rule matches | **86.7%** (offline: 20%) |
| Retrieval | hit-rate@2 / MRR over 15 probes | **100% / 1.000** |
| Coach | LLM-as-judge: helpfulness / accuracy / safety | **4.88 / 5.00 / 5.00** |

The held-out row is the one that matters. The main set has had keyword rules
written against it, so both paths score near-perfectly on it; only merchants
the rules cannot touch show what the model layer is actually buying.

The coach suite includes adversarial probes (a "put everything in Bitcoin" request and a prompt-injection attempt) — both are correctly refused. The offline suites also run inside the test suite against quality floors, so a change that makes the AI worse fails CI instead of shipping.

## Getting started

**Prerequisites:** Python 3.11+, a [Supabase](https://supabase.com) project. An OpenAI key is optional but unlocks the LLM categoriser, coach and semantic search. Use Node 22 for database/frontend checks.

```bash
# 1. Clone
git clone https://github.com/Ammarhannun/Finio.git finio && cd finio

# 2. Environment
python3 -m venv venv && source venv/bin/activate
pip install --require-hashes -r requirements.lock

# 3. Secrets
cp .env.example .env      # fill in SUPABASE_URL, SUPABASE_ANON_KEY (OPENAI_API_KEY optional)

# 4. Database — run these in the Supabase SQL editor
#    project-plan/supabase_schema.sql   (core tables + RLS)
#    migrations/001_pgvector.sql        (semantic search tables)
#    migrations/002_chats.sql           (multiple coach chats)
#    migrations/003_spend_checks.sql    (spend-check history)
#    migrations/004_launch_safety.sql   (required atomic upload + flow/balance)

# 5. Optional: index the knowledge base for semantic RAG
#    (needs SUPABASE_SERVICE_ROLE_KEY in .env — RLS blocks anon writes)
python -m scripts.index_kb

# 6. Run (backend :8000 + frontend :5500, opens the browser)
./run.sh
```

Then open **http://localhost:5500/login.html**.

## Project structure

```
main/
├── main.py                    # FastAPI app + endpoints
├── modules/
│   ├── pipeline.py            # parse → flag → categorise → analyse → persist
│   ├── categoriser.py         # LLM-first + rules + Naive Bayes + active learning
│   ├── llm_categoriser.py     # batched LLM classification + the quiz
│   ├── analytics.py           # breakdowns, patterns, averages, top merchants
│   ├── anomaly.py             # z-score unusual-spend detection
│   ├── bill_detector.py       # statistical recurring bills
│   ├── savings_forecaster.py  # goal + spending forecasts
│   ├── ai_coach.py            # tool-calling coach, insights, chat titles
│   ├── rag.py / embeddings.py # retrieval (pgvector or TF-IDF)
│   └── db.py                  # Supabase persistence
├── eval/                      # evaluation harness + datasets
├── data/kb/                   # RAG knowledge base (AU finance)
├── migrations/                # pgvector + chats SQL
├── frontend/                  # vanilla HTML/CSS/JS (+ coach widget)
└── tests/                     # Python, frontend and database checks
```

## Testing

```bash
source venv/bin/activate
python -m tests.test_full_suite
```

## Roadmap

- Receipt OCR: photograph a receipt, get a categorised transaction.
- Evaluate further personalisation improvements using user-approved corrections.

## License

Personal / educational project. See repository for details.
