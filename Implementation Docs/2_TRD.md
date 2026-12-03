# PRAGYA — Technical Requirements Document (TRD)

**Principle:** Do not install everything at the start. Adopt only what the initial end-to-end workflow needs. Each technology below is tagged **[MVP]**, **[Soon]**, or **[Later]**.

---

## 1. Architecture Style

**Modular monolith.** One FastAPI deployable, one React SPA, one PostgreSQL. Boundaries are enforced in code (packages/layers), not by network.

```
React SPA ──HTTP/JSON──> FastAPI
FastAPI:  API Routes → Application Services → Domain Logic → Data Access → Database
                              │
                              ├─> LangGraph Orchestration ─> Analytics Tools ─> Verification ─> Evidence
                              └─> Storage: PostgreSQL (state) | Parquet files + DuckDB (analytics) | pgvector (retrieval)
```

**Hard rule:** Routes contain no analytical or business logic. Services orchestrate; domain holds rules; data-access talks to DB.

### 1.1 Layers
| Layer | Components | Responsibility |
|---|---|---|
| Client | React, TS | UX |
| API | FastAPI | Auth, validation, entry |
| Domain | Services, modules | Business rules |
| Orchestration | LangGraph | Multi-step investigation flow |
| Analytics | SQL, stats, (ML, forecast, NLP) | Deterministic computation |
| Business workflow | Opportunities, decisions, initiatives, impact | Action & outcome |
| Persistence | PostgreSQL | Transactional state |
| Analytical storage | Parquet + DuckDB | Query execution |
| Retrieval | pgvector | Semantic search [Soon] |
| Governance | RBAC, validation, audit | Security, traceability |

### 1.2 Responsibility Split (critical)
- **PostgreSQL** → users, orgs, permissions, workflow records, provenance pointers, audit.
- **DuckDB** → executes analytical queries over Parquet files. Never the system of record.
- **Parquet** → immutable dataset-version storage.
- **LLM** → plans, drafts, explains. **Never computes numbers.**
- **Analytics tools** → compute numbers, return structured results.

## 2. Technology Stack

### 2.1 Frontend
| Concern | Tech | Tag |
|---|---|---|
| Framework / build | React + Vite + TypeScript | MVP |
| Styling / components | Tailwind CSS + shadcn/ui | MVP |
| Icons | Lucide React | MVP |
| Server state | TanStack Query | MVP |
| UI state | Zustand | MVP |
| Forms / validation | React Hook Form + Zod | MVP |
| Charts | Recharts | MVP |
| Advanced charts | Apache ECharts | Soon |
| Graph viz | React Flow | Later |
| Animation | Framer Motion (subtle) | MVP (light) |
| Testing | Vitest, Playwright | MVP |

### 2.2 Backend
| Concern | Tech | Tag |
|---|---|---|
| Language / API | Python 3.11+, FastAPI, Uvicorn | MVP |
| Validation | Pydantic v2 | MVP |
| ORM / migrations | SQLAlchemy 2.x, Alembic | MVP |
| HTTP client | HTTPX | MVP |
| Async | asyncio (+ background tasks; Prefect later) | MVP |
| Auth | JWT, Argon2 (argon2-cffi), OAuth2 where needed | MVP |
| Testing | Pytest, HTTPX test client | MVP |

### 2.3 Data & Analytics
| Concern | Tech | Tag |
|---|---|---|
| Processing | Pandas (Polars optional) | MVP |
| Interchange/storage | PyArrow, Parquet | MVP |
| Analytical SQL | DuckDB | MVP |
| Excel parsing | OpenPyXL | MVP |
| Data quality | Custom checks first → Great Expectations | MVP→Soon |
| Pipelines | Prefect | Soon |
| Transformations | dbt Core | Later |
| Statistics | NumPy, SciPy, Statsmodels, Pingouin | MVP (selected) |
| ML | Scikit-learn, XGBoost/LightGBM/CatBoost, Optuna, SHAP, Imbalanced-learn, MLflow | Soon |
| Forecasting | Statsmodels (ETS, ARIMA/SARIMA), sklearn | Soon |
| NLP | spaCy, NLTK, Transformers, Sentence-Transformers, BERTopic, RapidFuzz | Soon |
| Documents / RAG | PyMuPDF, python-docx, pgvector | Soon |
| Causal | DoWhy, EconML, Statsmodels | Later |
| Optimization | SciPy, OR-Tools | Later |
| Deep learning | PyTorch, Torchvision, HF | Later (not MVP) |
| Graph | NetworkX → Neo4j only if justified | Later |

### 2.4 AI / Orchestration
| Concern | Tech | Tag |
|---|---|---|
| LLM access | Provider API behind an internal `LLMClient` interface | MVP |
| Structured output | Pydantic schemas | MVP |
| Orchestration | LangGraph (state machine) + LangChain components | MVP |
| Observability | Python logging; LangSmith, OpenTelemetry optional | MVP / Soon |

### 2.5 Infrastructure
Docker + docker-compose (api, web, postgres[pgvector]); `.env` config; object/file storage abstraction (local disk → S3-compatible); CI (lint, type-check, tests).

## 3. Repository Structure

```
pragya/
├── backend/
│   └── app/
│       ├── main.py, config.py
│       ├── api/ (router.py, dependencies.py, v1/{auth,organizations,datasets,investigations,runs,findings,opportunities,decisions,initiatives,tasks,impact,reports,documents,monitoring}.py)
│       ├── core/ (security, permissions, exceptions, logging, middleware)
│       ├── database/ (database, session, base)
│       ├── models/       # SQLAlchemy
│       ├── schemas/      # Pydantic
│       ├── services/     # application services
│       ├── data_engineering/ (ingestion, profiling, cleaning, validation, transformations, versioning)
│       ├── analytics/ (sql/, statistics/, ml/, forecasting/, nlp/, causal/, optimization/)
│       ├── agents/ (graph, state, orchestrator, planning, verification, opportunity_agent, reporting_agent)
│       ├── documents/ (parser, chunking, embeddings, retrieval, reranking)
│       ├── storage/ (file_storage, parquet_storage, dataset_storage)
│       ├── reports/ (report_service, templates/)
│       └── tests/ (unit, integration, analytical, api)
│   ├── migrations/, pyproject.toml, requirements.txt
└── frontend/
    └── src/ (main.tsx, App.tsx, routes.tsx, components/{ui,layout,charts,tables,forms,common}, features/{auth,dashboard,datasets,investigations,findings,opportunities,decisions,initiatives,tasks,impact,reports,documents,monitoring}, hooks, services, api, stores, schemas, types, utils, constants, styles, assets)
```
Create folders only when first needed.

## 4. Data Engineering Design

### 4.1 Ingestion Pipeline
`Raw Upload → File Validation → Schema Detection → Profiling → Quality Checks → Cleaning → Transformation → Versioned Dataset → Analytical Execution`

- **File validation:** extension + magic-byte check, max size, encoding detection, row/column caps, zip-bomb and formula-injection (`=`, `+`, `-`, `@` prefixes) checks, virus-scan hook.
- **Schema detection:** infer types (numeric, integer, boolean, datetime, categorical, text, ID); date-format inference; currency/percent parsing; user can override.
- **Profiling:** shape, dtypes, missing %, duplicates, cardinality, unique values, min/max/mean/median/std, quantiles, IQR outliers, distributions, correlations.
- **Quality dimensions:** completeness, validity, uniqueness, consistency, referential integrity, distribution drift, freshness → scored 0–100 per dimension with issue list.
- **Cleaning ops (declarative, replayable JSON):** `drop_duplicates`, `fill_missing(strategy)`, `cast_type`, `parse_date`, `normalize_category`, `strip/clean string`, `drop_invalid`. Each op logged.
- **Versioning:** each op batch writes a new Parquet file `datasets/{org}/{dataset}/v{n}.parquet` + manifest (parent version, ops, row counts, content hash, schema). Versions are immutable.

### 4.2 Storage Layout
```
storage/
  orgs/{org_id}/
    raw/{dataset_id}/{upload_id}.{ext}
    datasets/{dataset_id}/v{n}.parquet
    datasets/{dataset_id}/v{n}.manifest.json
    reports/{report_id}.{md|html|pdf}
    documents/{document_id}/...
```

## 5. Analytics Execution Design

### 5.1 SQL Execution Service
- Per-request **ephemeral DuckDB connection**, `read_only`, memory/thread limits, with only the selected dataset-version Parquet files registered as views (alias → file).
- **Validation (before execution):** parse with `sqlglot`; allow only a single `SELECT`/`WITH`; deny DDL/DML, `COPY`, `ATTACH`, `INSTALL/LOAD`, `PRAGMA`, file-reading table functions (`read_csv`, `read_parquet`, glob), `pg_*`, system tables; table allow-list = registered aliases only.
- **Limits:** timeout (default 30s), row cap (default 10,000 returned), memory cap, max query length.
- **Parameterization** for all user-provided values.
- **Logging:** every query to `execution_log` (org, user, run, SQL, params hash, duration, rows, status).
- **LLM-drafted SQL** passes through the same validator; it is never trusted.

### 5.2 Analytical Result Contract
Every tool returns a typed `AnalyticalResult`:
```
{ tool, version, inputs{dataset_version_ids, params}, computation{sql|code, hash},
  outputs{tables[], metrics{}, charts[]}, stats{method, n, effect_size, ci, p_value, assumptions[]},
  warnings[], limitations[], executed_at, duration_ms }
```
Findings reference results by ID; no free-floating numbers.

### 5.3 Statistics Requirements
Each statistical output must include: method, assumptions (and whether checked), sample size, effect size, CI, p-value where relevant, limitations, and a **practical-significance** note. Default α configurable. Multiple-comparison warning when applicable.

### 5.4 Future Tools (Soon/Later)
- **ML:** Problem definition → split (train/val/test, time-aware when dated) → baseline → model comparison → tuning → metrics (P/R/F1/ROC-AUC/PR-AUC; MAE/RMSE/R²; silhouette) → SHAP → model report; tracked in MLflow.
- **Forecasting:** time-based validation, naive/seasonal-naive baselines, horizons, prediction intervals, error metrics.
- **NLP / RAG / Causal / Optimization:** as per PRD; each emits the same `AnalyticalResult` contract.

## 6. Investigation Orchestration (LangGraph)

### 6.1 State
```
InvestigationState {
  investigation_id, run_id, org_id, user_id, permissions,
  question, trigger, context{datasets, schemas, kpis, prior_findings},
  feasibility{status, reasons}, plan{steps[]},
  step_results[], findings[], hypotheses[], verification{checks[], passed},
  opportunities_draft[], errors[], retries, status
}
```
### 6.2 Graph
`context_retrieval → feasibility → planning → [router] → {sql_eda | statistics | (ml | forecast | nlp | docs)} → verification → evidence_assembly → opportunity_draft → END (await human)`

- Router chooses tools from plan; nodes are plain Python functions with typed I/O.
- **Bounds:** max steps per run, max retries per step, per-tool timeout, token/cost budget, no recursive agent spawning.
- Verification failure → targeted retry (once or twice) or finding downgraded/marked inconclusive.
- State checkpointed to PostgreSQL per step (resumable; powers run logs and progress UI).
- "Agent roles" (Orchestrator, SQL, Stats, Verification, Opportunity, Reporting …) are **logical node groups**, not separate services.

### 6.3 Verification Checks
1. Result answers the question asked. 2. Calculations actually executed (computation hash present). 3. Data relevant to the question. 4. Assumptions documented. 5. Sample sufficient. 6. Conclusions supported by numbers. 7. Causal language only if causal method used. 8. Numeric consistency (e.g., segment sums ≈ total; narrative numbers match stored outputs — **automated number-match check**). 9. Limitations disclosed.

### 6.4 LLM Guardrails
- All LLM outputs are Pydantic-validated; invalid → retry/repair → fail safe.
- Narrative generation receives only stored results; a post-check ensures every number in text exists in the results (tolerance for rounding).
- System prompts versioned; user/document content is delimited as untrusted data; instructions inside data are ignored.
- Tool allow-list per node; no arbitrary code execution; no network except approved adapters.
- Log prompt version, model, token usage, latency.

## 7. Domain Logic

### 7.1 Priority Score
`P = wI·I + wC·C + wU·U − wE·E − wR·R − wD·D`; inputs normalized to 0–1; weights per organization (defaults e.g. I .30, C .20, U .15, E .15, R .10, D .10; sum of positive weights = 1). Store inputs, weights, and result for audit. Documented as a heuristic.

### 7.2 State Machines
- **Opportunity:** New → Investigating → Ready for Review → {Accepted | Rejected | Deferred} → In Implementation → Completed → Measured → Archived. Deferred → Ready for Review; Rejected → Archived (history retained). Illegal transitions raise `InvalidTransition`. Each transition writes `status_history`.
- **Initiative:** Draft → Planned → Active → On Hold → Completed → Cancelled.
- **Task:** To Do → In Progress → Blocked → Done.
- **Run:** Queued → Running → Verifying → Completed | Failed | Cancelled.

### 7.3 Outcome Classification
`estimated` (projected) → `influenced` → `realized` (observed change) → `verified` (reviewed per verification process by authorized role). Downgrades allowed; upgrades logged with reviewer.

### 7.4 Initiative–Decision rule
An Initiative can be created only from an Opportunity with an `approve` (or `modify`) Decision. AI-drafted fields remain `draft` until a Manager confirms.

## 8. API Design

- Base `/api/v1`; JSON; Pydantic request/response; cursor or page-based pagination (`limit`, `cursor`/`page`); consistent filters/sort.
- **Error envelope:** `{ "error": { "code", "message", "details", "request_id" } }`. Status codes: 400/401/403/404/409/422/429/500.
- **Auth:** access token (short-lived JWT) + refresh token (rotating, httpOnly cookie or secure store); org context from `X-Org-Id` header validated against membership.
- **Long-running ops** (upload processing, runs) return `202` + run/job id; poll `/runs/{id}` or subscribe to `/runs/{id}/events` (WebSocket/SSE).
- **Idempotency-Key** header on create-heavy endpoints.
- OpenAPI auto-generated; TS types generated from it for frontend.

### 8.1 Endpoint Catalogue (proposed)
| Area | Endpoints |
|---|---|
| Auth | `POST /auth/register, /login, /refresh, /logout` |
| Orgs | `GET/POST /organizations`; `GET/PATCH /organizations/{id}`; `GET/POST /organizations/{id}/members` |
| Datasets | `POST /datasets/upload`; `GET /datasets`; `GET /datasets/{id}`; `/preview`, `/profile`, `/quality`, `/schema`, `/versions`; `POST /{id}/clean`, `/{id}/transformations` |
| SQL | `POST /analytics/query` (validated, read-only) |
| Investigations | `POST/GET /investigations`; `GET/PATCH /{id}`; `POST /{id}/run`; `GET /{id}/findings`, `/{id}/runs` |
| Runs | `GET /runs/{id}`, `/results`, `/logs`; WS `/runs/{id}/events` |
| Opportunities | `GET/POST /opportunities`; `GET/PATCH /{id}`; `GET /{id}/evidence`; `POST /{id}/evaluate`, `/{id}/decision` |
| Initiatives | `GET/POST /initiatives`; `GET/PATCH /{id}`; `POST/GET /{id}/tasks`; `PATCH /tasks/{id}`; `POST /{id}/milestones` |
| Impact | `GET /impact/dashboard`; `GET/POST /initiatives/{id}/measurements`; `GET/POST /initiatives/{id}/outcomes` |
| Reports | `POST/GET /reports`; `GET /reports/{id}`, `/export` |
| Documents | `POST/GET /documents`; `GET /{id}`; `POST /documents/search` |
| Monitoring | `GET/POST /monitoring/rules`; `PATCH/DELETE /{id}`; `GET /monitoring/events` |

## 9. Security & Governance

| Area | Requirement |
|---|---|
| Tenant isolation | `org_id` on every org-owned table; repository layer injects org filter; DuckDB sessions only see that org's files; tests assert cross-org access fails. Optional Postgres RLS later. |
| AuthN | Argon2id; JWT with short TTL; refresh rotation; login rate limiting; lockout/backoff |
| AuthZ | RBAC with permission strings (`dataset:upload`, `opportunity:decide`, …) mapped to roles; configurable per org |
| Uploads | Type/size/magic-byte checks; stored outside web root; random names; scanning hook |
| SQL/tools | See §5.1; tool allow-lists; no shell exec |
| Prompt injection | Untrusted-content delimiting; retrieved docs cannot change instructions/permissions; output schema enforcement |
| Secrets | Env/secret manager; never in repo or logs |
| Audit | Append-only `audit_log` for auth events, data access to sensitive resources, decisions, status changes, role changes, deletions |
| Retention | Configurable retention and hard-delete workflows for datasets/documents |
| Transport | HTTPS, HSTS, CORS allow-list, security headers, CSRF protection if cookies used |
| Dependency hygiene | Pinned versions, vulnerability scanning in CI |

### 9.1 Role → Permission Matrix (default)
| Permission | Admin | Analyst | Manager | Executive | Viewer |
|---|:-:|:-:|:-:|:-:|:-:|
| Manage org/members/settings | ✔ | | | | |
| Upload/clean datasets | ✔ | ✔ | | | |
| Run investigations | ✔ | ✔ | ✔ | | |
| Create/edit opportunities | ✔ | ✔ | ✔ | | |
| Record decisions | ✔ | | ✔ | ✔ | |
| Create/manage initiatives & tasks | ✔ | | ✔ | | |
| Record measurements/outcomes | ✔ | ✔ | ✔ | | |
| Verify outcomes | ✔ | | ✔ | ✔ | |
| View dashboards/reports | ✔ | ✔ | ✔ | ✔ | ✔ (permitted) |

## 10. Testing Strategy

| Layer | Tooling | Focus |
|---|---|---|
| Unit | Pytest, Vitest | Pure functions, validators, scoring, state machines |
| Integration | Pytest + test DB | Services + DB, versioning |
| API | HTTPX | Status codes, auth, org isolation, validation |
| Analytical | Pytest with **golden datasets** | Known inputs → exact expected outputs (SQL aggregates, stats vs. reference implementations) |
| Data quality | Custom / Great Expectations | Profiling and quality checks on fixtures |
| Agent workflow | Pytest with stub LLM | Routing, retries, bounds, verification failures |
| Security | Pytest | SQL injection/denied statements, cross-org access, upload abuse, prompt-injection fixtures |
| ML / RAG | MLflow, eval sets | Model quality; retrieval & grounding [Soon] |
| Frontend | Vitest + Testing Library | Components, forms |
| E2E | Playwright | MVP demo workflow end to end |

CI gates: lint (ruff, eslint), types (mypy/pyright, tsc), unit+integration+analytical+API tests, E2E smoke, migration check.

## 11. Observability
Structured JSON logs with `request_id`, `org_id`, `run_id`. Track per run: status, step timings, tool executions, errors, retries, analytical outputs, prompt versions, model name, token usage. MLflow for model experiments [Soon]. Health endpoints (`/healthz`, `/readyz`). Optional OpenTelemetry.

## 12. Performance & Scalability
- Parquet columnar reads; DuckDB pushdown; result caching keyed by (dataset_version, SQL hash).
- Profiling on sample for very large files with exact counts where cheap.
- Background execution for uploads and runs (FastAPI background tasks → Prefect/worker queue when needed).
- Pagination on all lists; indexes per `schema.md`.
- Scale-out path: split worker process from API; move storage to S3; add queue — without changing domain boundaries.

## 13. Configuration (env)
`DATABASE_URL, JWT_SECRET, ACCESS_TTL, REFRESH_TTL, STORAGE_BACKEND, STORAGE_ROOT, MAX_UPLOAD_MB, SQL_TIMEOUT_S, SQL_MAX_ROWS, LLM_PROVIDER, LLM_MODEL, LLM_API_KEY, RUN_MAX_STEPS, RUN_MAX_RETRIES, CORS_ORIGINS, LOG_LEVEL`.

## 14. Architecture Decision Records (initial)
| ADR | Decision | Rationale |
|---|---|---|
| 001 | Modular monolith | Simplicity, one team, clear seams for later split |
| 002 | PostgreSQL = state, DuckDB = analytics | Right tool per job; avoid dual-purpose DB |
| 003 | Parquet immutable versions | Reproducibility, provenance |
| 004 | LLM never computes numbers | Prevent hallucinated metrics |
| 005 | pgvector, not a separate vector DB | Fewer moving parts |
| 006 | Relational links before graph DB | Sufficient; NetworkX/Neo4j later if justified |
| 007 | LangGraph with bounded nodes | Conditional, inspectable, resumable workflows |
| 008 | Agents are logical roles | Avoid distributed complexity |
| 009 | Human approval gates | Accountability; AI drafts only |
| 010 | Heuristic priority formula, configurable | Transparent; not claimed as validated |
