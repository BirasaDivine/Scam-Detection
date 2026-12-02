# ScamGuard

[![CI](https://github.com/BirasaDivine/Scam-Detection/actions/workflows/ci.yml/badge.svg)](https://github.com/BirasaDivine/Scam-Detection/actions/workflows/ci.yml)

**Live site:** https://scam-guardv2.netlify.app · **Demo video:** https://youtu.be/ZL2sqTcvNLI · **Research notebook:** [`Models.ipynb`](Models.ipynb)

ScamGuard checks English text messages and chats for scams. Paste a single SMS or a conversation, or upload a WhatsApp chat export, and it returns one verdict, **scam** or **not scam**, with a confidence band (High, Medium, Borderline or Low).

It is the software part of the capstone project *"A Comparative Study of Machine Learning Models for Detecting SMS and Chat Scams"* (Birasa Laura Divine, African Leadership University, supervised by Dirac Murairi). The study compared 17 approaches on one benchmark, tested each on scam types it never saw in training, and deployed the best one here.

---

## Contents

1. [What ScamGuard does](#1-what-scamguard-does)
2. [Main research result](#2-main-research-result)
3. [How it works](#3-how-it-works)
4. [Repository structure](#4-repository-structure)
5. [Requirements](#5-requirements)
6. [Run it locally](#6-run-it-locally)
7. [Configuration](#7-configuration)
8. [Testing and continuous integration](#8-testing-and-continuous-integration)
9. [Reproducing the experiments](#9-reproducing-the-experiments)
10. [API reference](#10-api-reference)
11. [Deployment](#11-deployment)
12. [Privacy](#12-privacy)
13. [Troubleshooting](#13-troubleshooting)
14. [Data and credits](#14-data-and-credits)

---

## 1. What ScamGuard does

- **Three ways to check:** upload a WhatsApp `.txt` export (Android or iPhone), paste a chat, or paste a single SMS.
- **One clear verdict:** scam or not scam, a confidence band, and short advice. Results are a research demonstration, not a guarantee.
- **Private by design:** no accounts, no message text stored or logged. Names, emails, links, amounts and phone numbers are masked before the model sees the text.
- **Insights page for an admin:** counts of checks, verdicts and where reported scams came from, with recommendations. It never shows message text.
- **Small and fast:** a 571 KB linear SVM that runs on a free CPU server, about 40 ms for one SMS and about 1.2 s for a 100-message chat (measured locally).

## 2. Main research result

On a benchmark of real SMS (UCI SMS Spam Collection) and synthetic phone-call dialogues (BothBosu), each scam topic (reward, refund, SSN, support) was withheld from training in turn. Cut-offs were set on held-out normal messages at a 5% false-alarm rate, separately for SMS and chats.

| Model | F1 on withheld scam topics | Recall on withheld topics |
|---|---|---|
| **Linear SVM (deployed)** | **0.966** | **0.976** |
| Logistic Regression | 0.961 | 0.962 |
| Naive Bayes | 0.959 | 0.961 |
| CNN | 0.956 | 0.957 |
| DistilBERT | 0.943 | 0.931 |
| Random Forest | 0.943 | 0.936 |
| Qwen2.5-1.5B with LoRA | 0.937 | 0.921 |
| XGBoost | 0.935 | 0.921 |
| BiLSTM | 0.904 | 0.867 |
| Qwen2.5-1.5B zero-shot | 0.374 | 0.243 |

A sensitivity check gave the language models fairer inputs and prompts (notebook section 15). DistilBERT rose to F1 0.948 and the zero-shot model to 0.613, and neither overtook the SVM. Full results, including ensembles, one-class models and confidence intervals, are in the report and the notebook.

## 3. How it works

```mermaid
flowchart LR
    U[User's browser] -->|HTTPS| F[Frontend<br/>React + TypeScript + Vite<br/>Netlify]
    F -->|POST /analyze| B[Backend<br/>FastAPI in Docker<br/>Render]
    B --> P[Parse → cut into 45-word pieces<br/>→ mask → score with Linear SVM<br/>→ highest piece vs cut-off]
    P --> B
    B -->|verdict, format, time only| D[(PostgreSQL on Neon<br/>SQLite locally)]
    N[Models.ipynb<br/>Google Colab] -->|exports model files| M[backend/model/]
    M --> B
```

1. The **notebook** trains the models, picks the plain linear SVM and exports five files to `backend/model/`: the model, the cut-offs, the masking and chunking code, and 20 reference cases.
2. The **backend** loads those files at start-up. For each check it parses the input into messages, keeps sender names out of the model input, cuts chats into pieces of at most 45 words, masks each piece, scores it, and compares the highest piece score with the cut-off for that source (SMS or chat).
3. The **frontend** is a three-step flow: add the chat, confirm the source, see the result.
4. Only the verdict, the chat format, the time and (optionally) the reported scam source are stored.

## 4. Repository structure

```
.github/workflows/ci.yml   CI: lint, tests, frontend build, Docker build, notebook check
Models.ipynb               research notebook: data, the 17 approaches, results, export
backend/                   FastAPI service
  app/
    main.py                app factory and the four routes
    pipeline.py            one check: parse → prepare → score → verdict
    inputs.py              reads JSON text or a .txt upload (1 MB cap)
    parsing.py             WhatsApp, plain-text and SMS parsing
    engine.py              loads the model files (or a labelled mock)
    scoring.py             SvmScorer (real) and MockScorer (development)
    aggregate.py           chat score = highest piece score
    bands.py, cutoffs.py   verdict and confidence band from the cut-offs
    stats.py, insights.py  counts (SQLite or PostgreSQL) and the Insights summary
    config.py, errors.py   settings and fixed error messages
  model/                   exported model files (see backend/model/README.md)
  scripts/                 benchmark and load-test scripts
  tests/                   pytest suite (231 tests)
  Dockerfile               image used by Render
frontend/                  React + Vite + TypeScript, CSS Modules
  src/steps/               the three check steps
  src/pages/               Insights and Privacy pages
  src/components/          shared UI pieces
  src/__tests__/           Vitest suite (47 tests)
render.yaml                Render blueprint (backend)
netlify.toml               Netlify settings and security headers (frontend)
```

## 5. Requirements

| Area | Requirement |
|---|---|
| Operating system | Windows, macOS or Linux |
| Hardware | Any 64-bit CPU, no GPU. Runs within 512 MB RAM |
| Python | 3.11 |
| Node.js | 22 (with npm) |
| Backend | FastAPI 0.143.3, Uvicorn 0.54.0, Pydantic 2.14.1 |
| Model | scikit-learn 1.6.1, spaCy 3.8.16 with `en_core_web_sm` 3.8.0, NumPy 2.1.3, pandas 2.2.3 |
| Frontend | React 18.3.1, Vite 5.4.10, TypeScript 5.6.3 |
| Database | SQLite (local default) or PostgreSQL via `DATABASE_URL` |
| Tests and linting | pytest, Ruff 0.8.4, Vitest 2.1.4, Testing Library, ESLint 9.17.0 |
| Notebook (optional) | Google Colab with a T4 GPU |

All versions are pinned in `backend/requirements.txt` and `frontend/package.json`. The spaCy model is installed automatically from `requirements.txt`.

## 6. Run it locally

You need two terminals: one for the backend and one for the frontend.

### 6.1 Get the code

```bash
git clone https://github.com/BirasaDivine/Scam-Detection.git
cd Scam-Detection
```

### 6.2 Start the backend (terminal 1)

**Windows (PowerShell)**

```powershell
cd backend
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements-dev.txt
uvicorn app.main:app --port 8000
```

If PowerShell blocks `Activate.ps1`, run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` once, then try again.

**macOS or Linux**

```bash
cd backend
python3.11 -m venv .venv
source .venv/bin/activate
pip install -r requirements-dev.txt
uvicorn app.main:app --port 8000
```

The first start takes about 20 seconds while spaCy loads. Check it is running at http://localhost:8000/health. It should return `"mock": false`, which means the real model loaded.

### 6.3 Start the frontend (terminal 2)

From the `Scam-Detection` folder:

```bash
cd frontend
npm install
npm run dev
```

### 6.4 Use it

Open http://localhost:5173 and check a message, for example:

> Your bank account has been locked. Reply with your PIN and the code we just sent you.

To open the Insights page locally, set `SCAMGUARD_ADMIN_TOKEN` before starting the backend (see [Configuration](#7-configuration)), then open http://localhost:5173/#insights and enter the token.

### 6.5 Run the backend with Docker (optional)

```bash
docker build -t scamguard-api backend
docker run -p 8000:10000 -e SCAMGUARD_ALLOWED_ORIGIN=http://localhost:5173 scamguard-api
```

## 7. Configuration

Nothing needs configuring for a local run. These environment variables change the defaults. Examples are in `backend/.env.example` and `frontend/.env.example`. Never commit real values.

**Backend**

| Variable | Default | Purpose |
|---|---|---|
| `SCAMGUARD_ALLOWED_ORIGIN` | `http://localhost:5173` | Frontend address allowed by CORS. Separate several with commas |
| `SCAMGUARD_TIMEOUT_SECONDS` | `20` | Seconds before `/analyze` gives up (returns 504) |
| `SCAMGUARD_REQUIRE_MODEL` | off | Set to `1` on a server so it refuses to start without the model files |
| `SCAMGUARD_MODEL_DIR` | `backend/model` | Folder with the model files |
| `DATABASE_URL` | SQLite in `backend/data/` | PostgreSQL address for the counts, for example from Neon |
| `SCAMGUARD_ADMIN_TOKEN` | empty (Insights off) | Secret that unlocks `GET /stats` and the Insights page |

**Frontend**

| Variable | Default | Purpose |
|---|---|---|
| `VITE_API_URL` | `http://localhost:8000` | Backend address. Read at build time, and required for a production build |

Set a variable in PowerShell with `$env:SCAMGUARD_ADMIN_TOKEN="your-long-random-token"`, or in macOS/Linux with `export SCAMGUARD_ADMIN_TOKEN=your-long-random-token`, before starting the backend.

## 8. Testing and continuous integration

| Where | Command | What runs |
|---|---|---|
| `backend` | `python -m pytest` | 231 tests: API, parsing, bands, engine, counts, log privacy, and 115 parity tests |
| `backend` | `python -m pytest --cov=app` | the same, with line coverage (97%) |
| `backend` | `ruff check .` | Python linting |
| `frontend` | `npm test` | 47 Vitest tests: the three steps, errors, keyboard use, Insights, Privacy page and theme |
| `frontend` | `npm run lint` | ESLint |
| `frontend` | `npm run build` | type check and production build (set `VITE_API_URL` first) |

Run the backend commands with the virtual environment active. Coverage needs `pip install pytest-cov`.

**Parity tests.** `backend/model/golden_cases.json` holds 20 made-up reference messages with the masked text and score the notebook produced. The parity tests run them through the real API code and fail if anything differs, so the website can never silently drift from the experiments.

**Continuous integration.** `.github/workflows/ci.yml` runs on every push and pull request:

1. **Backend:** install, Ruff, and the full pytest suite including parity tests.
2. **Frontend:** `npm ci`, ESLint, Vitest and a production build.
3. **Docker:** builds the backend image used by Render.
4. **Notebook:** checks that `Models.ipynb` is a valid notebook.

The badge at the top of this page shows the latest result.

**Performance scripts** (run from `backend` with the virtual environment active):

```bash
python scripts/benchmark.py                          # time per SMS and per chat length, memory
python scripts/load_test.py http://localhost:8000    # many requests at once against a running API
```

## 9. Reproducing the experiments

All research code is in [`Models.ipynb`](Models.ipynb). Open it with the **Open in Colab** badge at the top of the notebook.

1. In Colab, choose **Runtime > Change runtime type > T4 GPU**. Classical models run on CPU; the CNN, BiLSTM, DistilBERT and Qwen2.5 models need the GPU.
2. Run the cells from the top. Both datasets download automatically from Hugging Face. No data files need to be added.
3. Some cells save scores and models to Google Drive. Allow Colab to mount your Drive when asked.
4. After a runtime restart, run **section 3 (GPU restart setup)** and the **masking_model** cell (section 5) first.

| Section | What it does |
|---|---|
| 1–2 | Data loading, 45-word pieces, balancing, first classical models, comparison at a fixed false-alarm rate |
| 4 | CNN, BiLSTM, DistilBERT, Qwen2.5 zero-shot and with LoRA, ensembles E1–E4 |
| 5–6 | Masking and the main masked results |
| 8 | One-class models (Isolation Forest, One-Class SVM) |
| 10–11 | Withheld scam topics, separate SMS and chat cut-offs, call-level calibration split |
| 12 | Exports the deployed model files |
| 13 | Final results tables and whole-chat evaluation |
| 14 | Comparison with existing public models |
| 15 | Sensitivity check: Random Forest, fairer DistilBERT and zero-shot runs, comparison table, error analysis |

All results use seed 42; the plain and calibrated SVM were also run on seeds 7 and 2026. GPU sections take several hours in total.

**Using a newly trained model in the website.** Section 12 writes `svm_plain.joblib`, `cutoffs.json`, `masking.py`, `chunking.py` and `golden_cases.json`. Copy them into `backend/model/`, then run the backend tests. The parity tests fail if the website no longer reproduces the notebook.

## 10. API reference

| Method and path | Purpose | Notes |
|---|---|---|
| `GET /health` | Status and model version | `mock: true` means the model files were not found |
| `POST /analyze` | Check a chat or SMS | JSON `{"text": "...", "source": "whatsapp" \| "plain" \| "sms"}`, or multipart with `file` (.txt, max 1 MB) and `source` |
| `POST /checks/{record_id}/origin` | Record where a scam came from | `{"origin": "whatsapp"}` etc. Once per check, scam verdicts only |
| `GET /stats` | Counts for the Insights page | Needs `Authorization: Bearer <SCAMGUARD_ADMIN_TOKEN>`; returns 404 when no token is set |

Example:

```bash
curl -X POST http://localhost:8000/analyze \
  -H "Content-Type: application/json" \
  -d '{"text": "Your account is locked. Send your PIN now.", "source": "sms"}'
```

The response holds `verdict` (`scam` or `not_scam`), `band` (`high`, `medium`, `borderline` or `low`), `pieces_scored`, `source_rule`, `model_version`, `disclaimer` and `record_id`. Errors come back as `{"detail": "..."}` with status 400, 413, 415, 422 or 504, and never repeat what was sent. Interactive documentation is at http://localhost:8000/docs.

**Limits:** 1 MB per file, 2,000 messages per chat, chats under 10 words are refused as too short.

## 11. Deployment

| Part | Service | How |
|---|---|---|
| Backend | Render (free plan) | `render.yaml` builds `backend/Dockerfile`. Set `SCAMGUARD_ALLOWED_ORIGIN`, `DATABASE_URL` and `SCAMGUARD_ADMIN_TOKEN` in the Render dashboard |
| Frontend | Netlify | `netlify.toml` builds `frontend`. Set `VITE_API_URL` to the Render address |
| Database | Neon PostgreSQL (free) | Copy the connection string into `DATABASE_URL` |

Both services redeploy automatically when `main` changes. The free Render plan sleeps after a period without visits, so the first request after a pause can take up to a minute.

## 12. Privacy

- Message text is processed in memory and never written to the database or logs.
- Sender names from WhatsApp exports are never passed to the model.
- Names, emails, links, money amounts and phone numbers are masked before scoring.
- Request logging is off, and error messages never echo the input.
- No third-party AI service receives the text: the model runs inside the backend.
- Only the verdict, chat format, time and an optional reported scam source are stored.

## 13. Troubleshooting

| Problem | Fix |
|---|---|
| `/health` shows `"mock": true` | The files in `backend/model/` are missing. Check that `svm_plain.joblib`, `cutoffs.json`, `masking.py` and `chunking.py` are there |
| The frontend says it cannot reach the server | Check the backend is running on port 8000, and that `SCAMGUARD_ALLOWED_ORIGIN` matches the frontend address |
| `npm run build` fails with "VITE_API_URL is not set" | Set it first, for example `$env:VITE_API_URL="http://localhost:8000"` (PowerShell) |
| PowerShell blocks `Activate.ps1` | `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` |
| Parity tests are skipped | `backend/model/golden_cases.json` is missing |
| The live site is slow on the first check | The free Render server is waking up; later checks are fast |

## 14. Data and credits

- **UCI SMS Spam Collection** (Almeida et al., 2011): 5,574 real SMS, 747 spam. https://huggingface.co/datasets/ucirvine/sms_spam
- **BothBosu scam dialogues** (Gumphusiri, 2024): 1,600 synthetic phone-call dialogues generated with Llama-3-70B-Instruct, labelled by topic. https://huggingface.co/datasets/BothBosu/scam-dialogue
- Pretrained models: `distilbert-base-uncased` (Sanh et al., 2019) and `Qwen/Qwen2.5-1.5B-Instruct` (Qwen Team, 2024).

**Limitations:** English only, no African or mobile money scam data, synthetic US-style dialogues, and about 21% of whole normal calls flagged with the current per-piece chat cut-off (10% with a whole-chat cut-off, tested in the notebook). Treat every verdict as advice, and verify urgent requests for money or codes through a trusted channel.

Built by Birasa Laura Divine as a BSc Software Engineering capstone at African Leadership University, 2026.
