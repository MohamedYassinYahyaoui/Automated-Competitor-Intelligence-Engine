# Automated Competitor Intelligence Engine — Asynchronous ETL & OLAP Analytics Pipeline

[![Loom Video Walkthrough](https://img.shields.io/badge/Loom-Video_Walkthrough-5542f6?style=for-the-badge&logo=loom&logoColor=white)](https://www.loom.com/share/bb6d64ce11834316989040e831c22e84)
[![Daily Competitor Intelligence Pipeline](https://github.com/MohamedYassinYahyaoui/Automated-Competitor-Intelligence-Engine/actions/workflows/daily-scraper.yml/badge.svg)](https://github.com/MohamedYassinYahyaoui/Automated-Competitor-Intelligence-Engine/actions/workflows/daily-scraper.yml)
[![Python 3.11+](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![DuckDB](https://img.shields.io/badge/OLAP-DuckDB-FFF000?logo=duckdb&logoColor=black)](https://duckdb.org/)
[![Pydantic v2](https://img.shields.io/badge/validation-Pydantic_v2-e92063?logo=pydantic&logoColor=white)](https://docs.pydantic.dev/)
[![Tests Passing](https://img.shields.io/badge/tests-7%20passed-brightgreen.svg)](tests/test_pipeline.py)
[![License: MIT](https://img.shields.io/badge/License-MIT-emerald.svg)](LICENSE)

[![Automated Competitor Intelligence Engine Overview](assets/thumbnail.png)](https://www.loom.com/share/bb6d64ce11834316989040e831c22e84)

Asynchronous e-commerce ETL, anti-bot scraping, and competitive intelligence pipeline built with **Python (`asyncio.gather`)**, **`curl_cffi` (TLS/JA3 Impersonation)**, **Headless Playwright Chromium**, **DuckDB Columnar OLAP**, **Pydantic v2**, and **Google Gemini 2.5 Flash**. Engineered with automatic `HTTP 403` Cloudflare escalation, idempotent `ON CONFLICT(product_id) DO UPDATE` upserts, a **Dead-Letter Queue (DLQ) quarantine & replay CLI (`scripts/replay_dlq.py`)**, and a **token-pruning transformation layer** that cuts LLM context bloat by **>90%** (184,185 chars → 13,635 chars, 92.6% reduction).

---

## System Architecture

```mermaid
flowchart TD
    subgraph Targets["Target E-Commerce Storefronts"]
        T1["Allbirds<br/>(Shopify JSON API)"]
        T2["Red Bull Shop<br/>(Shopify JSON API)"]
        T3["Gymshark US<br/>(Cloudflare Protected / HTML & JSON)"]
    end

    subgraph Ingestion["Two-Tier Anti-Bot Ingestion Layer (app/services/ingestion.py)"]
        Orch["Async Orchestrator<br/>asyncio.gather(*tasks)"]
        FastPath["Tier 1: Fast-Path HTTP Client<br/>curl_cffi AsyncSession (impersonate='chrome120')<br/>Browser TLS/JA3 Fingerprint"]
        StealthPath["Tier 2: Stealth Escalation<br/>Headless Playwright Chromium<br/>JS Challenge & Cookie Execution"]
        Orch --> FastPath
        FastPath -->|"HTTP 403 Cloudflare Challenge"| StealthPath
    end

    subgraph Extraction["Dual-Path Extraction & Validation (app/services/extractor.py)"]
        Router{"Payload Router"}
        JSON_Ext["Fast-Path Parser<br/>Shopify /products.json"]
        HTML_Ext["Fallback Microdata Parser<br/>BeautifulSoup4 Schema.org JSON-LD"]
        Pydantic["Strict Pydantic v2 Gate<br/>ProductRecord Schema Validation"]
        Router -->|"'products' in payload"| JSON_Ext
        Router -->|"'raw_html' in payload"| HTML_Ext
        JSON_Ext & HTML_Ext --> Pydantic
    end

    subgraph Storage["Embedded Columnar OLAP & Quarantine (analytics.duckdb)"]
        DuckDB_Main[("DuckDB: products<br/>Idempotent Upsert:<br/>ON CONFLICT(product_id) DO UPDATE")]
        DuckDB_DLQ[("DuckDB: dead_letter_queue<br/>Quarantined Payloads & HTTP Failures")]
        ReplayCLI["DLQ Remediation & Replay CLI<br/>scripts/replay_dlq.py"]
        DuckDB_DLQ -->|"Inspect & Remediate"| ReplayCLI
        ReplayCLI -->|"Promoted Validated Record"| DuckDB_Main
    end

    subgraph Synthesis["Context Pruning & Executive LLM Synthesis"]
        Pruner["Token-Pruning Layer (transform.py)<br/>Strips Raw HTML, Image Arrays & Variant Bloat<br/>(~92% Size Reduction)"]
        Gemini["Google Gemini 2.5 Flash API<br/>client.aio.models.generate_content()<br/>(temp=0.2, Deterministic OLAP Fallback)"]
        Report["Executive Market Intelligence Brief<br/>+ DuckDB SQL Pricing Summary"]
        Pruner --> Gemini --> Report
    end

    T1 & T2 & T3 --> Orch
    FastPath -->|"HTTP 200 OK"| Router
    StealthPath -->|"Rendered DOM / JSON"| Router
    FastPath & StealthPath -.->|"Unrecoverable 404 / Network Error"| DuckDB_DLQ
    Pydantic -->|"Valid ProductRecord"| DuckDB_Main
    Pydantic -.->|"ValidationError (Corrupt Schema)"| DuckDB_DLQ
    DuckDB_Main --> Pruner
```

---

## Core Engineering Highlights

1. **Concurrent Multi-Brand Ingestion (`asyncio.gather`):**
   - Extracts multi-brand catalogs concurrently across Shopify JSON endpoints and HTML storefronts rather than blocking sequentially on network I/O.
2. **Two-Tier Anti-Bot Ingestion (`curl_cffi` -> Headless Playwright):**
   - **Tier 1 (Fast-Path):** Uses `curl_cffi.requests.AsyncSession(impersonate="chrome120")` to match Chrome TLS/JA3 and HTTP/2 fingerprints with sub-second latency and minimal memory overhead.
   - **Tier 2 (Automatic Escalation):** Upon detecting an `HTTP 403` Cloudflare challenge, automatically escalates the target URL to a headless **Playwright Chromium** stealth context (`wait_until="networkidle"`) to solve JS challenges and extract either JSON or raw HTML (`Schema.org JSON-LD` microdata).
3. **Embedded DuckDB OLAP with Idempotent Upserts & Pydantic v2 Gate:**
   - Enforces strict **Pydantic v2 (`ProductRecord`)** validation (verifying non-empty titles, non-negative prices, and `price_max >= price_min`) before executing single-writer batch transactions into `analytics.duckdb` using `ON CONFLICT(product_id) DO UPDATE`.
4. **Dead-Letter Queue Quarantine & Replay CLI (`scripts/replay_dlq.py`):**
   - Schema-violating records and transport errors are isolated in `dead_letter_queue` without halting healthy targets. `scripts/replay_dlq.py` inspects unhandled DLQ rows, remediates recoverable schema anomalies, promotes fixed records into `products`, and purges dead 404s.
5. **Token-Pruning Transformation Layer (`app/services/transform.py`):**
   - Strips raw `body_html`, redundant image arrays, and per-SKU variant metadata before invoking `gemini-2.5-flash`, shrinking prompt payloads by **~92%** (`~184,000 chars` -> `~13,600 chars` on the live 3-brand run; exact values vary with catalog contents) and preventing LLM needle-in-a-haystack degradation.

---

## 1-Command Quickstart (`docker compose up`)

You can build and execute the entire pipeline (concurrent ingestion, Pydantic v2 validation, DuckDB persistence, OLAP SQL aggregation, and executive brief synthesis) in **one command**:

```powershell
docker compose up --build
```

> **Note:** Works out-of-the-box on a fresh clone even without a `.env` file! If `GEMINI_API_KEY` is provided in `.env` or your environment, the pipeline synthesizes the executive report via live `gemini-2.5-flash`; if omitted, it automatically executes its **Deterministic OLAP Fallback Engine** so you can test the full pipeline in 1 command with zero setup.

To run with a live Gemini API key:

```powershell
$env:GEMINI_API_KEY="your_gemini_api_key"
docker compose up --build
```

---

## Benchmarks & Failure Modes

### 1. Ingestion Benchmark: Concurrent `asyncio.gather` + `curl_cffi` vs. Headless Browser

Measured with [`scripts/benchmark_ingestion.py`](scripts/benchmark_ingestion.py): 3 live Shopify targets, 5 runs per mode, median reported. Peak RSS includes the Python process **and** all Chromium child processes (sampled every 50 ms). Raw results: [`benchmarks/ingestion.json`](benchmarks/ingestion.json).

| Ingestion Mode | Median Wall Time (3 brands) | Peak RSS Delta | vs. Playwright |
| :--- | :--- | :--- | :--- |
| **Sequential Playwright** (headless Chromium per URL) | `5.93 s` (`5.926s`) | `~344.9 MB` | 1.0x |
| **Sequential `curl_cffi`** (Chrome 120 TLS impersonation) | `0.96 s` (`0.956s`) | `~0.8 MB` | 6.2x faster |
| **Concurrent `asyncio.gather` + 2-tier** (production path) | **`0.52 s` (`0.517s`)** | **`~2.7 MB`** | **11.5x faster** |

*Environment: Windows 11, Python 3.13, 16 logical cores, 16 GB RAM, residential connection in Tunisia (2026-10-30). Network latency dominates; expect different absolute numbers on other machines/networks.*

> [!NOTE]
> On these targets `curl_cffi` received `HTTP 200` every time, so the Tier-2 Playwright escalation was **not triggered** during the benchmark. The concurrent row measures the fast path; the escalation path costs roughly what the Playwright row shows, but only for the URLs that actually return `403`.

#### Reproduce

```powershell
python scripts/benchmark_ingestion.py --runs 5
```

#### Actual Pipeline Run (`python main.py`, 2026-10-30)

```text
2026-10-30 14:10:53,068 [INFO] orchestrator: Concurrent ingestion completed in 0.49s.
2026-10-30 14:10:53,910 [INFO] app.services.transform: Successfully upserted 30 validated records into DuckDB (quarantined=0).
2026-10-30 14:10:53,927 [INFO] app.services.transform: Token-Pruning Layer: Compressed payload context from 184,185 chars to 13,635 chars (92.6% reduction).
2026-10-30 14:11:16,355 [INFO] app.services.analyzer: Successfully generated competitive analysis brief via 'gemini-2.5-flash'.
```

---

### 2. Token-Pruning Layer (`app/services/transform.py`)

The raw size is the JSON-serialized storefront payload exactly as fetched; the pruned size is the JSON payload sent to Gemini.

| Metric | Raw Storefront Payload | Pruned Payload | Change |
| :--- | :--- | :--- | :--- |
| **Payload size (3 brands, 30 products)** | `184,185 chars` | `13,635 chars` | **-92.6%** |

*Measured in characters, not model tokens. Values vary slightly between runs as live catalogs change.*

#### DuckDB OLAP Analytical Output (`analytics.duckdb`)

```text
=== DUCKDB OLAP ANALYTICAL SUMMARY (analytics.duckdb) ===
Target Brand       | Products |   Avg ($) |   Min ($) |   Max ($) | Avg Variants |   OOS
--------------------------------------------------------------------------------------
Red Bull Shop      |       50 |     67.10 |      5.69 |    489.95 |          1.5 |     6
Gymshark US        |       49 |     44.33 |     20.00 |     70.00 |          6.1 |     5
Allbirds           |       20 |    105.54 |      0.80 |    160.00 |         12.1 |     2
--------------------------------------------------------------------------------------
```

*Product counts grow across runs because `ON CONFLICT(product_id) DO UPDATE` keeps every SKU ever seen.*

---

### 3. Failure Mode 1: Cloudflare `HTTP 403` Block -> Automatic Playwright Escalation

* **What happens when a target enables Cloudflare Bot Fight Mode:** Standard HTTP clients (`requests`/`httpx`) can be blocked via TLS/JA3 fingerprinting, and even `curl_cffi` can hit an `HTTP 403` JavaScript challenge when protection levels are raised.
* **How the pipeline recovers:** `fetch_target_payload()` in `app/services/ingestion.py` intercepts `response.status_code == 403` and calls `fetch_with_playwright()`, which launches headless Chromium with a realistic viewport and User-Agent, waits for `networkidle`, and returns JSON or raw HTML (parsed by `extract_schema_json_ld()`).
* **How it is verified:** `tests/test_pipeline.py::test_ingestion_escalates_to_playwright_on_http_403` mocks a `403` from `curl_cffi` and asserts that the Playwright path is called and its payload returned. None of the three live demo targets currently return `403`, so this path is covered by the test rather than by a live log.

---

### 4. Failure Mode 2: Schema Corruption & Dead-Letter Queue (`scripts/replay_dlq.py`) Remediation

* **What happens when a competitor changes their JSON/DOM schema or returns corrupt pricing:**
  1. Instead of crashing the pipeline or polluting `analytics.duckdb` with `NULL` titles or inverted price ranges (`price_max < price_min`), `ProductRecord` raises a Pydantic `ValidationError`.
  2. `persist_products_to_duckdb()` catches the validation failure and routes the raw JSON payload, target URL, and error trace into the DuckDB `dead_letter_queue` table.
  3. Operators run `scripts/replay_dlq.py` to inspect quarantined items, remediate schema anomalies (e.g., swapping inverted `price_min`/`price_max` bounds and reconstructing missing titles from URL handles), promote fixed records into `products` via `ON CONFLICT(product_id) DO UPDATE`, and purge unrecoverable `HTTP 404` records.

#### Reproduce & Verify DLQ Quarantine + Replay (`scripts/replay_dlq.py`)

```powershell
& ".\myenv\Scripts\python.exe" "scripts/replay_dlq.py" --seed-demo --purge-404
```

#### Actual Terminal Output

```text
2026-10-30 14:24:04,114 [INFO] DuckDB analytical & DLQ schemas verified.
2026-10-30 14:24:04,147 [WARNING] [DLQ QUARANTINE] Target='Gymshark US' (https://us.shop.gymshark.com/products.json?limit=10) routed to DLQ (id=fe3a88f8). Cause: ValueError: ValidationError: title must not be empty; price_max (38.0) < price_min (46.0)
2026-10-30 14:24:04,198 [WARNING] [DLQ QUARANTINE] Target='Allbirds' (https://www.allbirds.com/legacy-v1-catalog.json) routed to DLQ (id=619d538c). Cause: RuntimeError: [404 HTTP STATUS] Missing resource on https://www.allbirds.com/legacy-v1-catalog.json
2026-10-30 14:24:04,199 [INFO] Connecting to DuckDB DLQ table in 'analytics.duckdb'...
2026-10-30 14:24:04,221 [INFO] DuckDB analytical & DLQ schemas verified.
2026-10-30 14:24:04,223 [INFO] Found 2 unhandled item(s) in Dead-Letter Queue:

2026-10-30 14:24:04,223 [INFO] --- DLQ ID: 619d538c | Target: Allbirds ---
2026-10-30 14:24:04,223 [INFO] Source URL: https://www.allbirds.com/legacy-v1-catalog.json
2026-10-30 14:24:04,223 [INFO] Error Type: RuntimeError | Message: [404 HTTP STATUS] Missing resource on https://www.allbirds.com/legacy-v1-catalog.json
2026-10-30 14:24:04,223 [WARNING] --> Skipping non-recoverable HTTP 404 / transport failure (use --purge-404 to clean).
2026-10-30 14:24:04,223 [INFO] --- DLQ ID: fe3a88f8 | Target: Gymshark US ---
2026-10-30 14:24:04,223 [INFO] Source URL: https://us.shop.gymshark.com/products.json?limit=10
2026-10-30 14:24:04,223 [INFO] Error Type: ValueError | Message: ValidationError: title must not be empty; price_max (38.0) < price_min (46.0)
2026-10-30 14:24:04,240 [INFO] --> SUCCESS: Remediated & upserted product 'gs-apex-seamless-9910' ('Apex Seamless T Shirt Black', $38.00-$46.00) into DuckDB 'products'.
2026-10-30 14:24:04,244 [INFO] Marked 1 record(s) as replayed=TRUE in dead_letter_queue.
2026-10-30 14:24:04,288 [INFO] Purged 1 non-recoverable HTTP 404 record(s) from DLQ.
```

---

## Local Development & CLI Usage

### 1. Local Environment Setup (Without Docker)

```powershell
python -m venv myenv
.\myenv\Scripts\Activate.ps1
pip install -r requirements.txt
playwright install chromium
```

### 2. Run the Full ETL & Synthesis Pipeline

```powershell
$env:GEMINI_API_KEY="your_actual_gemini_api_key_here"
python main.py
```

### 3. Run the Dead-Letter Queue Replay CLI

```powershell
# Inspect and remediate any unhandled records in dead_letter_queue
python scripts/replay_dlq.py

# Seed demo failure records, remediate recoverable schema anomalies, and purge dead 404s
python scripts/replay_dlq.py --seed-demo --purge-404
```

### 4. Run the Automated Unit & Integration Test Suite (`pytest`)

```powershell
pytest tests/test_pipeline.py -v
```

```text
tests/test_pipeline.py::test_extract_shopify_json_fast_path PASSED       [ 14%]
tests/test_pipeline.py::test_extract_schema_json_ld_html_fallback PASSED [ 28%]
tests/test_pipeline.py::test_ingestion_escalates_to_playwright_on_http_403 PASSED [ 42%]
tests/test_pipeline.py::test_pydantic_v2_validation_and_idempotent_duckdb_upsert PASSED [ 57%]
tests/test_pipeline.py::test_corrupt_schema_quarantined_to_dlq_and_replayed PASSED [ 71%]
tests/test_pipeline.py::test_token_pruning_layer_reduces_payload_size PASSED [ 85%]
tests/test_pipeline.py::test_fastapi_operational_router_endpoints PASSED [100%]
============================== 7 passed in 1.74s ==============================
```

---

## CI/CD Automation (`.github/workflows/daily-scraper.yml`)

The repository includes an automated GitHub Actions workflow (`push`/`pull_request` on `main`, `0 6 * * *` daily UTC cron, and manual `workflow_dispatch`) that builds the pinned `python:3.11-slim-bookworm` Docker container via Buildx, runs the 7-test `pytest` verification suite inside the container, executes `python main.py`, and uploads the updated `analytics.duckdb` snapshot as a build artifact.
