# Signal Desk

**AI-assisted alert triage for security operations teams.** Signal Desk groups related security alerts, has Claude investigate each group with read-only lookups, and proposes a severity and a disposition. Guardrails in the code, not the model, decide what an analyst must review. Analysts work the queue in a React app: they see the agent's reasoning, its evidence and every lookup it made, and then accept or override each decision.

![Signal Desk: incoming alerts, the triage queue and a decision with its evidence and lookup trace](docs/screenshot.png)

> **Status:** working prototype. The backend, database, UI and tests are complete and run locally with one command. The Claude path has been tested against a scripted stand-in, not yet against the live API. See [Limitations and roadmap](#limitations-and-roadmap).

## Contents

- [Features](#features)
- [Quick start](#quick-start)
- [A tour of the app](#a-tour-of-the-app)
- [How triage works](#how-triage-works)
- [Architecture](#architecture)
- [Project structure](#project-structure)
- [Running it other ways](#running-it-other-ways)
- [Configuration](#configuration)
- [Using Claude](#using-claude)
- [REST API](#rest-api)
- [Database](#database)
- [Command-line triage](#command-line-triage)
- [Testing](#testing)
- [Connecting real data](#connecting-real-data)
- [Security notes](#security-notes)
- [Troubleshooting](#troubleshooting)
- [Limitations and roadmap](#limitations-and-roadmap)

## Features

- **Deduplication and grouping.** Exact duplicates are folded together. Related alerts are grouped when they share a host, user, domain, IP, file hash or sender within 30 minutes, so analysts review incidents rather than individual alerts.
- **Agentic investigation.** Claude investigates each group with read-only tools: asset lookup, user lookup, threat-intel reputation and past case dispositions. It then submits a severity, a disposition, a confidence score, a rationale, evidence and recommended next steps.
- **Rules-based fallback.** Without an API key, a deterministic rules engine triages the same alerts with the same tools, so the whole app works offline.
- **Guardrails in code.** Five policy rules run on every decision. Critical alerts are never auto-closed, large severity downgrades and low-confidence closures are flagged, and decisions without evidence are flagged.
- **Full audit trail.** Every tool call the agent makes is stored with its input and result, and shown in the UI.
- **Analyst review loop.** Analysts accept or override each decision with a note. Reviews are append-only, and overrides are collected as feedback.
- **Run history.** Every triage run is saved, and you can reopen earlier runs.
- **Relational storage.** 14 normalised tables with foreign keys and check constraints. SQLite by default, Postgres in production, with Alembic migrations.
- **One-command start.** `npm start` sets up Python and Node, prepares the database, starts both servers and opens your browser.

## Quick start

**You need** [Node.js 18+](https://nodejs.org) and [Python 3.10+](https://www.python.org/downloads/).

```bash
git clone https://github.com/debra-builds-for-good/signal-desk.git
cd signal-desk
npm start
```

The first run takes a minute or two. It:

1. creates a Python virtual environment in `backend/.venv` and installs the backend packages
2. installs the frontend packages
3. creates a SQLite database (`backend/signal_desk.db`), applies the migrations and loads the sample data
4. starts the API on **http://localhost:8000** and the app on **http://localhost:5173**, then opens your browser

Later runs start in a few seconds. Press **Ctrl+C** to stop both servers.

| Command | What it does |
|---|---|
| `npm start` | Set up anything missing, run both servers, open the browser |
| `npm start -- --no-open` | The same, without opening a browser |
| `npm run setup` | Install everything and prepare the database, without starting the servers |
| `npm test` | Run the backend and frontend test suites |
| `npm run db:reset` | Delete all data (runs, reviews, ingested alerts) and reload the sample data |

No API key is needed to try it. Without one, triage uses the built-in rules. To use Claude, see [Using Claude](#using-claude).

## A tour of the app

The sample data has 7 alerts from an EDR, a proxy, an identity provider, an email gateway and a vulnerability scanner.

1. **Run triage.** Click **Run triage**. The 7 alerts become 5 groups: two duplicate PowerShell alerts on `FIN-LT-042` fold into one, and are linked with a proxy alert to the same command-and-control domain. Two groups need review, and three close automatically with cited history.
2. **Read a decision.** Click a group in the queue. The right-hand pane shows the severity, disposition, rationale, recommended next steps and evidence.
3. **Check the confidence.** The confidence bar marks the 0.85 line an alert must clear before it can be closed automatically.
4. **See the investigation.** Open **What the agent looked up** to see every lookup the agent made and what came back.
5. **Review it.** Type your name, then **Accept decision**, or **Override** it with a new disposition or severity and a note. The group moves to the **Reviewed** tab.
6. **Navigate quickly.** Click an alert on the left to jump to its group. Press **j** and **k** to move through the queue.
7. **Go back in time.** Use the run picker in the summary bar to reopen an earlier run, with its reviews.

## How triage works

```mermaid
flowchart LR
    A[Alerts] --> B[Dedupe and group<br/>deterministic code]
    B --> C{API key set?}
    C -- yes --> D[Claude investigates<br/>with read-only tools]
    C -- no --> E[Rules engine<br/>same tools]
    D --> F[Guardrails<br/>policy in code]
    E --> F
    F --> G[Queue ordering]
    G --> H[(Saved run)]
    H --> I[Analyst review:<br/>accept or override]
```

### 1. Grouping (`grouping.py`)

Grouping runs in code before any model call, so it's cheap, repeatable and auditable.

- **Duplicates.** Alerts with the same rule, host, user and indicators within 30 minutes are folded into one. The extras are kept as duplicates of the group.
- **Linking.** The remaining alerts are joined when they share an entity within 30 minutes. Entities are the host, the user (except `SYSTEM`), and indicator values of type `domain`, `ip`, `hash` and `sender`. Generic values such as process names are deliberately left out.

### 2. Investigation (`agent.py`, `offline.py`)

Each group is investigated separately. With Claude, the agent runs a tool-use loop of up to 8 model turns per group. Every tool is read-only:

| Tool | What it returns |
|---|---|
| `lookup_asset` | The host's owner, department, criticality, OS and notes |
| `lookup_user` | The user's title, whether they're privileged, location and notes |
| `check_reputation` | The verdict, score, tags and first-seen date for a domain, IP, hash or sender |
| `get_disposition_history` | How analysts closed this rule before, for this host, user or domain |
| `submit_triage` | Ends the investigation with the decision |

A decision contains a severity (`info` to `critical`), a disposition (`escalate`, `investigate`, `benign_true_positive` or `false_positive`), a confidence from 0 to 1, a summary, a rationale, evidence, and recommended actions. If the model stops without submitting, a conservative fallback decision is used and sent for review.

### 3. Guardrails (`guardrails.py`)

The model proposes, and the code decides what needs a person:

1. **No auto-closing critical alerts.** If the vendor rated any alert in the group critical, or it touches a critical asset, a closing disposition is changed to `investigate`.
2. **No large downgrades.** Lowering severity two or more levels below the vendor's rating needs review.
3. **No low-confidence closures.** Closing an alert with confidence below **0.85** needs review.
4. **People own escalations.** `escalate` and `investigate` always go to an analyst.
5. **No evidence, no trust.** A decision that cites no evidence needs review.

Each rule that fires adds a note, which the UI shows under **Sent for review by guardrails**.

### 4. Queue and review

Decisions are ordered with those needing review first, then by severity, then by confidence. Analysts accept or override each one. Reviews are stored as an append-only history, and the latest one is current. Overrides are listed at `/api/feedback`, next to the agent's original call, ready to feed back into disposition history or into evaluations.

## Architecture

```mermaid
flowchart LR
    subgraph Browser
        UI[React app<br/>Vite]
    end
    subgraph Backend[Python backend]
        API[FastAPI<br/>REST API]
        P[Triage pipeline]
        R[Repository<br/>SQLAlchemy]
    end
    DB[(SQLite or<br/>Postgres)]
    CL[Claude API]
    UI -- "/api/*" --> API
    API --> P
    P -- tool calls --> R
    API --> R
    R --> DB
    P -. optional .-> CL
```

- **Frontend:** React 18 and Vite, plain CSS, no UI or state library. Barlow and JetBrains Mono fonts are bundled, so nothing loads from external servers.
- **Backend:** FastAPI, Pydantic 2, SQLAlchemy 2, Alembic and the Anthropic Python SDK.
- **In development**, the Vite dev server forwards `/api/*` to the backend. **In production**, FastAPI serves the built app and the API from one port.

## Project structure

```
signal-desk/
├── package.json             npm start / setup / test / db:reset
├── scripts/start.mjs        one-command setup and launcher (macOS, Linux, Windows)
├── docker-compose.yml       optional local Postgres
├── docs/                    README images
├── backend/
│   ├── requirements.txt
│   ├── alembic.ini
│   ├── migrations/          Alembic environment and versions
│   ├── pytest.ini
│   ├── tests/               pytest suites (each test gets a fresh database)
│   └── signal_desk/
│       ├── api.py           REST API; also serves the built frontend
│       ├── pipeline.py      alerts → groups → decisions, plus the tool trace
│       ├── grouping.py      dedupe and grouping
│       ├── agent.py         Claude tool-use loop
│       ├── offline.py       rules-based triage
│       ├── tools.py         read-only tool definitions and dispatcher
│       ├── guardrails.py    policy rules on every decision
│       ├── store.py         the lookups behind the tools (SQL queries)
│       ├── repository.py    saves and loads alerts, runs, decisions and reviews
│       ├── orm.py           relational schema (SQLAlchemy models)
│       ├── models.py        Pydantic models shared by the API and the agent
│       ├── db.py            engine, sessions and database commands
│       ├── seed.py          loads the sample data
│       ├── config.py        settings
│       ├── cli.py           command-line triage
│       └── data/            sample alerts and context (JSON)
└── frontend/
    ├── package.json
    ├── vite.config.js
    └── src/
        ├── App.jsx          state, data loading, keyboard navigation
        ├── api.js           fetch client
        ├── labels.js        display names and formatters
        ├── styles.css
        ├── components/      TopBar, RunSummary, AlertList, TriageQueue, QueueItem,
        │                    DecisionDetail, ConfidenceMeter, ToolTrace, ReviewPanel, SeverityTag
        └── test/            Vitest and Testing Library
```

## Running it other ways

### Two terminals (development)

```bash
# Terminal 1: backend on :8000
cd backend
python -m venv .venv
source .venv/bin/activate            # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python -m signal_desk.db init        # create tables and load sample data (safe to repeat)
uvicorn signal_desk.api:app --reload --port 8000

# Terminal 2: frontend on :5173
cd frontend
npm install
npm run dev
```

### One server (production-style)

```bash
cd frontend && npm install && npm run build      # writes frontend/dist
cd ../backend && uvicorn signal_desk.api:app --port 8000
```

When `frontend/dist` exists, FastAPI serves the app at `/` and the API under `/api`. Set `SIGNAL_DESK_FRONTEND` to serve a build from another folder.

### With Postgres

```bash
docker compose up -d                 # optional: Postgres 16 from docker-compose.yml
export DATABASE_URL=postgresql://signal:signal@localhost:5432/signal_desk
npm start
```

The database itself must already exist. `npm start` (or `python -m signal_desk.db init`) creates the tables and loads the sample data.

## Configuration

All settings are environment variables.

| Variable | Used by | Default | Purpose |
|---|---|---|---|
| `ANTHROPIC_API_KEY` | backend | unset | Enables Claude triage. Unset means rules-based triage |
| `SIGNAL_DESK_MODEL` | backend | `claude-sonnet-5-5` | Model used by the agent |
| `SIGNAL_DESK_MAX_STEPS` | backend | `8` | Maximum model turns per alert group |
| `DATABASE_URL` | backend | `sqlite:///backend/signal_desk.db` | Database. Postgres: `postgresql://user:pass@host:5432/db` |
| `SIGNAL_DESK_CORS` | backend | `http://localhost:5173` | Comma-separated origins allowed to call the API |
| `SIGNAL_DESK_FRONTEND` | backend | `frontend/dist` | Folder of the built app to serve |
| `API_PORT` / `UI_PORT` | `npm start` | `8000` / `5173` | Ports for the two servers |
| `VITE_API_TARGET` | frontend dev | `http://localhost:8000` | Where the dev server forwards `/api` |
| `VITE_API_BASE` | frontend build | empty (same origin) | API base URL if the API is on another host |

## Using Claude

Set your API key in the terminal before starting:

```bash
export ANTHROPIC_API_KEY=sk-ant-...          # macOS / Linux
$env:ANTHROPIC_API_KEY="sk-ant-..."          # Windows PowerShell
npm start
```

The top bar then shows **Triage with Claude**, and the switch lets you fall back to rules for a run. Each alert group is one tool-use conversation of up to `SIGNAL_DESK_MAX_STEPS` turns, so cost and latency grow with the number of groups. Groups are investigated one after another.

The Claude path is covered by a test that drives the full tool loop with a scripted client. Before relying on it, compare its decisions with analyst labels on a set of historical alerts, and track the precision of automatic closures above everything else.

## REST API

Interactive docs are at **http://localhost:8000/docs**.

| Method | Path | What it does |
|---|---|---|
| `GET` | `/api/health` | Status, database state and type, Claude availability, model, auto-close threshold |
| `GET` | `/api/alerts` | Stored alerts (`?limit=`, default 500) |
| `POST` | `/api/alerts` | Add or update alerts (upsert by `id`) |
| `POST` | `/api/triage` | Triage stored alerts and save the run (see below) |
| `GET` | `/api/runs` | Run history, newest first (`?limit=&offset=`) |
| `GET` | `/api/runs/latest` | The most recent run, or `null` |
| `GET` | `/api/runs/{run_id}` | One run: alerts, groups, decisions with their latest review, and the tool trace |
| `POST` | `/api/runs/{run_id}/decisions/{group_id}/review` | Accept or override a decision |
| `GET` | `/api/feedback` | Analyst overrides next to the agent's original call (`?limit=`) |

### Examples

Add an alert:

```bash
curl -X POST localhost:8000/api/alerts -H 'Content-Type: application/json' -d '[{
  "id": "ALR-9001", "source": "EDR", "rule": "Mimikatz Detected",
  "vendor_severity": "critical", "timestamp": "2026-12-01T10:00:00Z",
  "host": "DC-01", "user": "SYSTEM",
  "indicators": {"process": "mimikatz.exe"},
  "description": "Credential dumping tool"
}]'
```

Triage it. Leave out `alert_ids` to triage every stored alert, or send `"alerts": [...]` to add and triage in one call. `"offline": true` forces the rules engine.

```bash
curl -X POST localhost:8000/api/triage -H 'Content-Type: application/json' \
  -d '{"alert_ids": ["ALR-9001"], "offline": true}'
```

```json
{
  "run_id": "3f9c2a1b7d4e",
  "mode": "offline",
  "started_at": "2026-12-21T09:15:02Z",
  "alerts": [ ... ],
  "groups": [{ "group_id": "GRP-001", "alert_ids": ["ALR-9001"], "duplicate_ids": [], "reason": "Single alert", ... }],
  "decisions": [{
    "group_id": "GRP-001", "severity": "critical", "disposition": "investigate",
    "confidence": 0.5, "needs_human_review": true,
    "summary": "...", "rationale": ["..."], "evidence": ["..."],
    "recommended_actions": ["..."], "guardrail_notes": [], "review": null
  }],
  "trace": [{ "group": "GRP-001", "step": 0, "tool": "get_disposition_history",
              "input": {"rule": "Mimikatz Detected", "host": "DC-01", "user": "SYSTEM"}, "result": [] }, ...]
}
```

Review a decision:

```bash
curl -X POST localhost:8000/api/runs/3f9c2a1b7d4e/decisions/GRP-001/review \
  -H 'Content-Type: application/json' \
  -d '{"action": "override", "analyst": "sam", "disposition": "escalate", "note": "Confirmed on DC"}'
```

An override must change the disposition or the severity. Errors come back as `{"detail": "..."}` with `404` for an unknown run or group, `422` for invalid input, and `503` if the database is unavailable or not set up.

## Database

Everything is stored in relational tables. The same code and migrations run on SQLite and Postgres, and the full test suite passes on both (Postgres 16 tested).

```mermaid
erDiagram
    alerts ||--o{ alert_indicators : has
    threat_intel ||--o{ threat_intel_tags : has
    triage_runs ||--o{ alert_groups : contains
    triage_runs ||--o{ tool_calls : logs
    alert_groups ||--o{ group_members : has
    alerts ||--o{ group_members : "is in"
    alert_groups ||--|| triage_decisions : gets
    triage_decisions ||--o{ decision_items : has
    triage_decisions ||--o{ reviews : "reviewed by"
```

| Area | Table | Holds |
|---|---|---|
| Reference data | `assets` | Hosts: owner, department, criticality, OS, notes |
| | `directory_users` | Users: title, privileged, location, notes |
| | `threat_intel`, `threat_intel_tags` | Indicator verdicts, scores (0–100), first-seen dates and tags |
| | `disposition_history` | How analysts closed past alerts by rule, optionally per host, user or domain |
| Alerts | `alerts` | One row per alert: source, rule, vendor severity, time, host, user |
| | `alert_indicators` | One row per indicator, indexed by key and value for pivoting |
| Triage | `triage_runs` | Each run: mode, model, start and finish times, alert count |
| | `alert_groups`, `group_members` | The groups in each run and their alerts, with duplicates flagged |
| | `triage_decisions` | Severity, disposition, confidence, summary, review flag, queue position |
| | `decision_items` | Ordered rationale, evidence, recommended actions and guardrail notes |
| | `tool_calls` | Every lookup the agent made, with input and result |
| | `reviews` | Append-only accept and override history |

The database enforces integrity itself: foreign keys, and check constraints on severities, dispositions, confidence (0 to 1), threat-intel verdicts and scores, and review actions.

**Database commands** (run in `backend/`; they use `DATABASE_URL` when it's set):

| Command | What it does |
|---|---|
| `python -m signal_desk.db init` | Apply migrations, and load the sample data if the database is empty |
| `python -m signal_desk.db upgrade` | Apply migrations only |
| `python -m signal_desk.db seed` | Reload the sample data (upsert, keeps runs and reviews) |
| `python -m signal_desk.db reset` | Delete everything and start fresh (asks first) |

**Changing the schema:** edit `orm.py`, run `alembic revision --autogenerate -m "describe the change"` in `backend/`, review the generated file in `migrations/versions/`, then apply it with `python -m signal_desk.db init`.

## Command-line triage

For quick checks without the UI (run in `backend/`; results are printed, not saved):

```bash
python -m signal_desk.cli --offline          # rules-based, stored alerts
python -m signal_desk.cli -v                 # with Claude, showing each tool call
python -m signal_desk.cli --alerts my.json   # triage alerts from a file
python -m signal_desk.cli --json             # machine-readable output
```

## Testing

```bash
npm test                                     # everything
cd backend && pytest -q                      # 14 backend tests
cd frontend && npm test                      # 5 frontend tests
```

- **Backend:** grouping, offline triage, guardrails, the Claude tool loop (with a scripted client), the API, persistence and reload of runs, append-only reviews, alert ingestion, error responses, and database constraints. Each test runs against a fresh, migrated and seeded database, and no test calls the real Claude API.
- **Frontend:** the confidence meter, queue items and the review panel (Vitest and Testing Library).
- **On Postgres:** `TEST_DATABASE_URL=postgresql://user@localhost/signal_test pytest -q` runs the same suite against an empty Postgres database.

## Connecting real data

All of the agent's lookups go through `backend/signal_desk/store.py`, which reads the reference tables. There are two ways to connect real systems:

- **Sync the tables** from your CMDB, identity provider, threat-intel platform and SOAR on a schedule. This is the simplest option, and keeps lookups fast and auditable.
- **Call live APIs** by replacing a function in `store.py`. Keep the return shapes the same, because the agent and the rules engine depend on them.

Alerts come in through `POST /api/alerts`, or through `"alerts": [...]` on `/api/triage`, for example from a SIEM webhook.

## Security notes

- **Least privilege.** The agent only has read-only tools. It recommends containment actions, and people carry them out.
- **Prompt injection.** Alert fields are attacker-influenced. Because the agent can't change anything, a successful injection can at worst skew a recommendation, and guardrails 1, 4 and 5 still force review on the highest-risk outcomes.
- **Audit trail.** Every tool call is stored with its input and result, so each decision can be replayed.
- **No authentication yet.** Anyone who can reach the app can use it, and analyst names are typed in. Run it only on a trusted network until sign-in is added.
- **CORS** is limited to the origins in `SIGNAL_DESK_CORS`.
- **Secrets** come from environment variables. The repository contains no credentials, and `.env` files are ignored by git.

## Troubleshooting

| Problem | Fix |
|---|---|
| `Python 3.10 or newer is needed` | Install Python 3.10+ and run `npm start` again. On Windows, the `py` launcher is detected too |
| `Port 8000 is already in use` | Close the other program, or run with `API_PORT=8001 npm start` (or `UI_PORT` for 5173) |
| The app says the database isn't set up | Run `python -m signal_desk.db init` in `backend/`. `npm start` does this for you |
| Postgres: `database "signal_desk" does not exist` | Create it first, for example `createdb signal_desk`, or use `docker compose up -d` |
| `Can't reach the triage service` in the app | The backend isn't running on port 8000. Check the `api` lines in the terminal |
| Want a clean slate | `npm run db:reset` |

## Limitations and roadmap

**Current limitations**

- No authentication or roles. Reviews aren't tied to verified users.
- The Claude path hasn't yet been measured against analyst labels on real alerts.
- Groups are investigated one after another, and reputation lookups aren't cached.
- Reference data and alerts are sample data until real sources are connected.

**Roadmap**

1. Sign-in and roles, so reviews are tied to real analysts
2. An evaluation run against a few hundred historical alerts with analyst labels, tracking the precision of automatic closures
3. Connectors for SIEM, EDR, CMDB, identity provider and threat intel
4. Feeding analyst overrides back into disposition history
5. Parallel investigation and cached lookups, to cut latency and cost
6. Drafted investigation notes, and an analyst chat copilot on the same tools
7. Container image and CI pipeline

## Licence

No licence has been chosen yet. Until one is added, all rights are reserved by the author.
