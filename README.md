# Opportunity Intelligence Engine

A Python pipeline that pulls commercial opportunities (tenders, freelance briefs, supplier requests) from several feeds, cleans and deduplicates them, scores each one against rules you control, and reports the ones worth chasing. It is for a small services business that is tired of checking portals by hand and keeping a stale spreadsheet. There is no LLM anywhere in the scoring.

Live demo: https://opportunity-intelligence-engine-iota.vercel.app (runs on bundled synthetic data)

This is a self directed case study, not a client project. All organisations in the demo data are fictional.

![Dashboard after running the bundled demo](docs/screenshots/dashboard.png)

## What it does

- Collects from mock, JSON, RSS and HTML sources. Each source runs on its own, so one broken feed does not stop the rest.
- Keeps the raw payload of every record so you can always see what a source actually sent.
- Validates and normalises messy fields (dates, currencies, values, locations).
- Deduplicates with fingerprints. Pairs it is unsure about are marked `AMBIGUOUS` instead of being merged automatically.
- Detects field level changes when the same opportunity is seen again.
- Scores each opportunity from 0 to 100 using `config/scoring.yaml` and stores the reasons next to the score.
- Flags deadline urgency (normal, closing soon, urgent, expired).
- Exports to Excel, CSV and JSON, prints alerts, and serves a FastAPI API and a small dashboard.
- Records every run and the health of each source.

## How it works

```mermaid
flowchart LR
    S[Sources: mock, JSON, RSS, HTML] --> R[Raw store]
    R --> V[Validate and normalise]
    V --> D[Deduplicate]
    D --> C[Change detection]
    C --> SC[Score and deadline urgency]
    SC --> DB[(SQLite or PostgreSQL)]
    DB --> API[FastAPI and dashboard]
    DB --> X[Excel, CSV, JSON exports]
    DB --> N[Console, email, webhook alerts]
```

The pipeline lives in `app/services`. Prefect 3 is only a thin wrapper around it, so the CLI works without a Prefect server. More detail is in [ARCHITECTURE.md](ARCHITECTURE.md), the design decisions are in [docs/decisions](docs/decisions), and the write up is in [CASE_STUDY.md](CASE_STUDY.md).

## Quick start

You need Python 3.12 or newer and [uv](https://docs.astral.sh/uv/). These commands were run on Linux with Python 3.12 on 1 Nov 2026.

```bash
git clone https://github.com/TEHILLA-O/opportunity_intelligence_engine.git
cd opportunity_intelligence_engine
cp .env.example .env
uv sync --group dev
uv run alembic upgrade head
uv run opportunity-engine demo
uv run opportunity-engine api
```

Then open http://127.0.0.1:8000/ for the dashboard and http://127.0.0.1:8000/docs for the OpenAPI page.

If you have `make`, the shortcuts are `make install`, `make demo`, `make test` and `make api`.

## What the demo looks like

First run on an empty database (real output, trimmed):

```text
Status     success
Discovered 249
New        26
Updated    0
Duplicates 180
Invalid    2
Duration   1.1871s
```

Running it a second time adds nothing new, which is the point of the deduplication:

```text
Discovered 249
New        0
Duplicates 206
Invalid    2
```

The demo also prints alerts such as:

```text
ALERT  High-priority opportunity: Internal Reporting Automation
  Eastmere Borough Services scored 98 (VERY_HIGH).
ALERT  Closing soon: Python Data Extraction Automation, Phase 1
  Deadline status URGENT; 2 day(s) remaining.
```

Other demo options:

```bash
uv run opportunity-engine demo --apply-updates      # replays a changed feed to show change detection
uv run python scripts/run_case_study_demo.py
```

## API

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/health` | Liveness |
| GET | `/health/ready` | Database readiness |
| GET | `/metrics/summary` | Operations snapshot |
| GET | `/api/v1/opportunities` | Filtered, paginated list |
| GET | `/api/v1/opportunities/top` | Highest scores |
| GET | `/api/v1/opportunities/closing-soon` | Urgent deadlines |
| GET | `/api/v1/opportunities/new` | Recently first seen |
| GET | `/api/v1/opportunities/{id}` | Detail with score reasons |
| GET | `/api/v1/sources` | Source health |
| GET | `/api/v1/runs` | Run history |
| POST | `/api/v1/runs` | Trigger a run |
| POST | `/api/v1/exports` | Excel, CSV or JSON export |

List filters: `min_score`, `keyword`, `organisation`, `category`, `status`, `rating`.

Example, after the demo has run:

```bash
curl "http://127.0.0.1:8000/api/v1/opportunities/top?limit=1"
```

```json
[
  {
    "title": "Python Automation and ETL Platform Support",
    "organisation": "Westborough Housing Partnership",
    "category": "automation",
    "estimated_value": "90000.00",
    "currency": "GBP",
    "score": 100,
    "score_rating": "VERY_HIGH",
    "deadline_status": "NORMAL",
    "status": "open"
  }
]
```

(Some fields such as `id` and timestamps are left out above.)

## CLI

```bash
uv run opportunity-engine run                    # all enabled sources
uv run opportunity-engine run --source demo
uv run opportunity-engine sources
uv run opportunity-engine health
uv run opportunity-engine opportunities --top 20
uv run opportunity-engine export --format xlsx   # or csv
uv run opportunity-engine metrics
uv run opportunity-engine db upgrade
uv run opportunity-engine api
```

## Configuration

| File | What it controls |
| --- | --- |
| `.env` (copy of `.env.example`) | Database URL, logging, API host and port, optional SMTP and `WEBHOOK_URL` |
| `config/sources.yaml` | Which sources are enabled and how they are fetched |
| `config/scoring.yaml` | Keyword weights, excluded keywords, preferred contract types, categories and locations |

The default database is SQLite at `data/opportunity_engine.db`. Set `DATABASE_URL` to a PostgreSQL URL for anything shared. Email and webhook alerts only fire if you add your own credentials; console alerts always work.

## Tests and checks

```bash
uv run pytest
uv run ruff check app tests scripts
uv run ruff format --check app tests scripts
uv run mypy app
```

Results on 1 Nov 2026:

| Check | Result |
| --- | --- |
| pytest | 33 passed |
| ruff check | clean |
| ruff format | clean |
| mypy | 6 errors, all in `app/core/config.py` (the `Settings(**overrides)` call) |

The mypy errors are why the GitHub Actions run is currently red. Tests do not call outside websites; HTTP is mocked with `respx`.

## Deployment

- **Docker:** `docker compose up --build` starts PostgreSQL and the API. Not re-tested on 1 Nov 2026 (no Docker on the test machine).
- **Vercel:** `index.py` and `vercel.json` run the API as a serverless function. On a read only filesystem it copies the bundled seed database to `/tmp` instead of running the pipeline on boot. The live demo above was answering `/health` on 1 Nov 2026.

## Project structure

```text
app/
  api/          FastAPI routes and error handlers
  cli/          Typer CLI (opportunity-engine)
  core/         Settings, enums, logging
  dashboard/    Jinja dashboard
  db/           SQLAlchemy models and session
  repositories/ Data access
  services/     Pipeline, scoring, dedup, exports, alerts
  sources/      Source connectors
  workflows/    Prefect wrapper
config/         sources.yaml and scoring.yaml
data/demo/      Bundled synthetic feeds and the seed database
migrations/     Alembic
scripts/        Case study demo and benchmark
tests/          unit, integration, e2e
docs/decisions/ Architecture decision records
```

## Limitations and known issues

- The HTML, RSS and JSON sources read local fixture files. No live procurement portal is wired up.
- Running `demo` rewrites the dates inside `data/demo/*.json` and `sample_listing.html` so deadlines stay current. That leaves your git tree dirty; `git checkout data/demo` puts them back.
- mypy fails on `app/core/config.py`, so CI is red even though tests pass.
- Playwright support is optional and not exercised in CI.
- SQLite is fine for the demo but not for concurrent use.
- Fuzzy matching is cautious on purpose, so you will see `AMBIGUOUS` pairs that need a human look. There is no review screen for them yet.

## What went wrong along the way

[FAILURES.md](FAILURES.md) records the real problems hit while building and deploying this (mostly Vercel cold starts and SQLite paths), how each was fixed, and the results.

## Status

Working demo with synthetic data, a live read only deployment, and passing tests. Not used against real procurement portals yet. Next steps are fixing the mypy errors so CI is green, a review screen for ambiguous duplicates, and one permitted live source.

## Licence

MIT. See [LICENSE](LICENSE).

More of my work: https://cv.omnitest.dev/
