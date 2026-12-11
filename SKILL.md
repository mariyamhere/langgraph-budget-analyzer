---
name: langgraph-budget-analyzer
description: Set up, run, debug, and extend the mariyamhere/langgraph-budget-analyzer repo, a pipeline that turns PDF invoices into Markdown, stores them in PostgreSQL, extracts vendor and amount with a LangGraph agent (via OpenRouter), and reports yearly budget usage with a Matplotlib chart. Use when the user mentions this repo, invoice or budget analysis with LangGraph, the processed_invoices table, or asks to add features (categories, new fields, connection pooling, tests) to it.
---

# LangGraph Invoice/Budget Analyzer

Repo: https://github.com/mariyamhere/langgraph-budget-analyzer (Apache-2.0 style LICENSE file present)

## What it does

1. Converts PDF invoices to Markdown (PyMuPDF).
2. Loads the Markdown into a PostgreSQL table.
3. A single-node LangGraph agent asks an LLM (through OpenRouter) to extract `vendor` and `amount` from each invoice.
4. Prompts for a yearly budget in the terminal, then prints spend, remaining balance, under/over status, the most expensive invoices, and saves a bar chart.

## Layout

```
.
├── LangGraph_agent.py          # AnalysisState + ParseInvoice node -> agent_app (compiled graph)
├── main.py                     # Entry point: processes unprocessed rows concurrently, prints report, saves chart
├── visualization.py            # generate_budget_chart(budget, spent, remaining, path) -> budget_chart.png
├── data_extraction/
│   └── pdf_to_markdown.py      # pdf_invoices/*.pdf -> markdown_invoices/*.md
├── postgresql_db/
│   └── markdown_to_db.py       # creates processed_invoices, upserts Markdown by file_name
├── requirements.txt
├── .env                        # DB_* and OPENROUTER_API_KEY, LLM_MODEL
└── README.md
```

## Data flow

`pdf_invoices/*.pdf` -> `markdown_invoices/*.md` -> `processed_invoices` (vendor/amount NULL) -> `main.py` fills vendor/amount via `agent_app.invoke(...)` -> report + `budget_chart.png`

Table schema (created by `init_db()`):

```sql
processed_invoices(
  id SERIAL PRIMARY KEY,
  file_name TEXT UNIQUE NOT NULL,
  markdown_content TEXT NOT NULL,
  vendor TEXT,
  amount NUMERIC(12,2),
  processed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
)
```

`main.py` only processes rows where `vendor IS NULL OR amount IS NULL`, so re-runs are incremental.

## Setup

Requirements: Python 3.10+, PostgreSQL 14+, an OpenRouter API key.

```bash
git clone https://github.com/mariyamhere/langgraph-budget-analyzer.git
cd langgraph-budget-analyzer
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
pip install pymupdf        # needed by pdf_to_markdown.py (imports fitz); not in requirements.txt
```

`.env` (never commit real values):

```
DB_HOST=localhost
DB_PORT=5432
DB_NAME=budget_analyzer
DB_USER=...
DB_PASSWORD=...
OPENROUTER_API_KEY=...
LLM_MODEL=meta-llama/llama-3-70b-instruct:free
```

Create the database first (`createdb budget_analyzer`), then `mkdir pdf_invoices` and drop PDFs in.

## Run order

```bash
python3 data_extraction/pdf_to_markdown.py
python3 postgresql_db/markdown_to_db.py
python3 main.py
```

`main.py` already imports the agent and the chart function, so it does the extraction and visualization itself. Running `LangGraph_agent.py` or `visualization.py` directly does nothing useful (they only define things). The README lists them as separate steps and omits the directory prefixes, so prefer the order above and run from the repo root.

## Key implementation details

- **Agent**: `AnalysisState` (TypedDict) holds `invoice_id`, `file_name`, `markdown_content`, `vendor`, `amount`. The graph is `START -> ParseInvoice -> END`. The node uses `ChatOpenAI` pointed at `https://openrouter.ai/api/v1`, temperature 0, JSON response format, and returns `{"vendor": str, "amount": float}`. On any failure it falls back to `{"vendor": "Unknown", "amount": 0.0}`.
- **Concurrency**: `ThreadPoolExecutor(max_workers=10)` in `main.py`. Each worker opens its own psycopg2 connection in `update_invoice_data` because connections are not safe to share across threads. If `max_workers` goes above ~10, switch to `psycopg2.pool.ThreadedConnectionPool`.
- **Report**: total spent is `SUM(amount)`; top invoices are rows with `amount > 0` ordered descending. Budget input is in USD.

## Known issues to check when debugging

- **`.env` is tracked in git.** Confirm it holds no real secrets; if it ever did, rotate the OpenRouter key and DB password, run `git rm --cached .env`, add `.env` to `.gitignore`, and ship a `.env.example` instead.
- **`pymupdf` missing from `requirements.txt`**, so `import fitz` fails on a fresh install.
- **`LLM_MODEL` is ignored.** `LangGraph_agent.py` hardcodes `model="openrouter/free"`; use `os.getenv("LLM_MODEL", ...)` if the env var should take effect.
- **Errors are swallowed.** `except Exception: pass` in `process_single_invoice`, `execute_extraction`, and the fallback in `parse_invoice_node` hide failures. Invoices that fail silently end up as `Unknown` / `0.0`, and `0.0` is not NULL, so they are not retried. Add logging, and consider leaving the row NULL on failure.
- **Free-tier rate limits.** 10 concurrent workers against a free OpenRouter model can hit 429s, which then show up as `Unknown` / `0.0` rows.
- **Scanned PDFs.** PyMuPDF text extraction returns nothing for image-only PDFs; OCR would be needed.
- **Currency and year assumptions.** All amounts are treated as USD and all rows count toward the "yearly" total regardless of invoice date.

## Extending the project

When asked to add features, keep the existing structure:

- New extracted fields (invoice date, currency, category): add a column in `init_db()` (use `ALTER TABLE ... ADD COLUMN IF NOT EXISTS` for existing DBs), add the key to `AnalysisState` and the prompt/JSON schema in `parse_invoice_node`, extend `fetch_unprocessed_invoices` and `update_invoice_data`.
- Per-vendor or per-category breakdowns: add queries in `get_budget_summary` and a new function in `visualization.py`.
- Multi-step agent (validate, categorize): add nodes and edges to the `StateGraph` in `LangGraph_agent.py` rather than new scripts.
- Prefer Pydantic or structured-output validation over raw `json.loads` for LLM output.
- Keep secrets in `.env`, loaded with `load_dotenv`, and keep per-thread DB connections (or a pool) in any concurrent code.
