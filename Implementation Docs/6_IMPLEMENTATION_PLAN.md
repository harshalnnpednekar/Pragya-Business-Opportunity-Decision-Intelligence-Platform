# PRAGYA — Implementation Plan

The build order. Each phase ends with a **demonstrable exit criterion**. Build the thin end-to-end slice first, then deepen.

**Estimates** assume 1–2 developers; adjust to your team. Total MVP (Phases 0–8): ~20–26 weeks.

---

## 0. Strategy

1. **Vertical slice first.** Get Upload → … → Outcome working crudely, then improve each stage.
2. **Deterministic before AI.** SQL/EDA/stats engines and verification must work before LLM planning is layered on.
3. **Install only what the current phase needs.**
4. **Every phase ships with tests** (unit + analytical golden tests where relevant) and updates `tracker.md`.
5. **Schema via Alembic migrations only**; seed data and golden datasets grow with each phase.

## 1. Dependency Map

```
P0 Setup ─> P1 Foundation ─> P2 Data ─> P3 Analytics ─> P4 Investigation ─> P5 Opportunities
                                                                               │
P8 Impact <─ P7 Execution <─ P6 Decisions <─────────────────────────────────────┘
      │
      └─> P9 Decision Support ─> P10 Advanced Analytics ─> P11 Monitoring ─> P12 Advanced Features
```
**MVP = P0–P8.** P4 can start in stub form (hard-coded plans) in parallel with P3 once the SQL tool contract is fixed.

---

## Phase 0 — Project Setup (Week 0–1)

**Build**
- Monorepo: `backend/`, `frontend/`, `docs/` (put the 8 docs here), `docker-compose.yml`, `.env.example`.
- Backend skeleton (FastAPI, config, logging, health endpoint), `pyproject.toml`, ruff, mypy, pytest.
- Frontend skeleton (Vite + React + TS + Tailwind + shadcn/ui), eslint, prettier, vitest.
- PostgreSQL (with pgvector image) via docker-compose; Alembic initialised.
- CI: lint, type-check, tests.
- Pre-commit hooks.

**Exit:** `docker compose up` runs api + web + db; `/healthz` OK; CI green on empty tests.

## Phase 1 — Foundation (Weeks 1–3)

**Backend**
1. Models/migrations: users, organizations, memberships, role_permissions, refresh_tokens, audit_logs.
2. Auth: register, login, refresh, logout (Argon2, JWT, rotation).
3. Org context dependency (`X-Org-Id` + membership check); RBAC permission dependency.
4. Error envelope, request-id middleware, structured logging, audit helper.
5. Org + member endpoints.

**Frontend**
1. Design tokens, dark/light, base `components/ui`.
2. App shell: sidebar, topbar, org switcher, route guards.
3. Auth screens (S1), org onboarding (S2), empty dashboard (S3), settings/members (S23 partial).
4. API client with generated types, TanStack Query setup, error/toast handling.

**Tests:** auth flows; **cross-org isolation test harness** (reusable fixture); permission matrix tests.
**Exit:** Register → create org → invite member with role → role-restricted route proves 403.

## Phase 2 — Data Workspace (Weeks 3–6)

**Backend**
1. Models: datasets, dataset_versions, quality_reports, business_kpis.
2. Storage abstraction (local), upload endpoint with validation (type/size/magic bytes/formula-injection).
3. Ingestion: CSV/XLSX (sheet select) → DataFrame → Parquet v1 + manifest.
4. Schema detection (types, dates, roles).
5. Profiling module (stats, missing, dupes, cardinality, outliers, correlations).
6. Quality checks (completeness, validity, uniqueness, consistency, freshness) → score + issues.
7. Cleaning ops (declarative JSON) → new immutable version; transformation log.
8. Endpoints: upload, list, detail, preview, schema, profile, quality, clean, versions.
9. Background processing for large files with status polling.

**Frontend:** S4 list, S5 upload, S6 detail tabs (preview/schema/profile/quality/versions), S7 cleaning studio with before/after preview.

**Tests:** golden CSV fixtures (dupes, missing, mixed types, bad dates); profile numbers exact; versioning immutability; hostile-file tests.
**Exit:** Upload messy CSV → see profile & quality score → apply cleaning → v2 exists, v1 untouched.

## Phase 3 — Analytics Engine (Weeks 6–9)

**Backend**
1. DuckDB runner: per-request connection, view registration for allowed dataset versions, resource limits.
2. SQL validator (sqlglot): single SELECT, deny-list, table allow-list, row cap, timeout; `execution_logs` writing.
3. `AnalyticalResult` contract + `analytical_results` table.
4. Analytics toolkit v1: aggregation, ranking, group-by, KPI calc, segmentation, cross-tab, variance & contribution, trend, EDA summaries.
5. Statistics v1: descriptive, CI, t-test, Mann-Whitney, chi-square, ANOVA/Kruskal, Pearson/Spearman, simple linear/logistic regression; each emits method/assumptions/n/effect size/CI/limitations.
6. Chart spec generator (data → chart JSON).
7. Endpoint `POST /analytics/query` and tool-level endpoints for UI.

**Frontend:** ad-hoc query panel (read-only SQL editor w/ results), chart components (Recharts), computation drawer.

**Tests:** **analytical golden tests** vs. pandas/scipy references; SQL denial suite (DDL, `read_csv`, `ATTACH`, multi-statement, comments tricks); timeout/row-limit tests; cross-org file access test.
**Exit:** Analyst runs safe SQL and a stats test on v2, sees table + chart + method details; malicious SQL blocked and logged.

## Phase 4 — Investigation Engine (Weeks 9–13)

**Backend**
1. Models: investigations, investigation_runs, findings, hypotheses, finding_hypotheses.
2. `LLMClient` interface (provider adapter, retries, usage logging, prompt versioning) + **stub LLM** for tests.
3. LangGraph graph: context → feasibility → plan → router → tools (sql_eda, stats) → verification → evidence → (opportunity draft hook) → end.
4. Feasibility assessor (schema/KPI-aware; Possible/Depends/Limited/Not reliable + reasons).
5. Planner producing Pydantic-validated plan; user-editable plan before run.
6. Verification module (9 checks incl. **number-match** between narrative and stored results; causal-language lint).
7. Evidence assembler → Finding records with provenance.
8. Run state checkpointing, progress events (SSE/WebSocket), cancel, retry bounds.
9. Report assembler (Markdown → HTML/PDF export).
10. Endpoints for investigations, runs, findings, logs, reports.

**Frontend:** S8, S9, S10 (stepper: feasibility/plan/execution timeline/evidence/verification/findings/report), S11 finding detail, S22 basic reports.

**Tests:** agent workflow tests with stub LLM (routing, retries, bounds, failing verification → inconclusive); prompt-injection fixtures in data/headers; hallucinated-number detection test; E2E happy path.
**Exit:** Ask "Which campaigns have poor conversion efficiency relative to spend?" → plan → run → verified finding with viewable SQL and limitations → report export.

## Phase 5 — Opportunity Engine (Weeks 13–15)

**Backend**
1. Models: opportunities, opportunity_evidence, opportunity_status_history.
2. Opportunity service: create from finding (AI draft + `ai_drafted` flag), manual create, confirm.
3. Evaluation service: impact range, confidence, effort, risk, urgency, dependency complexity; priority formula with org-configurable weights; breakdown stored.
4. Lifecycle state machine + history.
5. Endpoints per TRD; filters/sort/pagination.

**Frontend:** S12 marketplace (table + cards, filters), S13 detail, S14 evaluation with live score breakdown, "Create opportunity" from finding.

**Tests:** priority formula unit tests (known inputs → exact output); illegal transitions; evidence linkage; org isolation.
**Exit:** Finding → AI-drafted opportunity → user edits & confirms → ranked in marketplace with explainable priority.

## Phase 6 — Decision Workspace (Weeks 15–17)

**Backend:** decisions table (append-only), decision service (approve/reject/defer/modify/request analysis), evidence snapshot, alternatives (incl. "do nothing"), status transitions, audit.
**Frontend:** S15 review queue, S16 decision record, rejection history view.
**Tests:** permission gating (who can decide), append-only enforcement, rejected opportunity history retained.
**Exit:** Manager approves with reason; opportunity → Accepted; rejection preserved and searchable.

## Phase 7 — Execution Workspace (Weeks 17–20)

**Backend:** initiatives, members, milestones, tasks, initiative_kpis; "create from decision" with AI draft (confirmation required for owner/budget/deadline); dependency validation (no cycles); progress calculation.
**Frontend:** S17 list, S18 confirm, S19 workspace (tasks list/kanban, milestones, KPIs, risks, activity).
**Tests:** initiative requires approving decision; task dependency cycles rejected; progress rollup; permissions.
**Exit:** Approved opportunity → initiative with tasks/owners/deadlines/KPI targets; opportunity → In Implementation.

## Phase 8 — Impact Measurement (Weeks 20–23)

**Backend:** outcomes table + classification history; baseline capture (manual or from dataset query); measurement endpoints; verification flow (authorized reviewer); impact dashboard aggregates; opportunity → Completed/Measured transitions.
**Frontend:** S21 measurement entry, S20 impact dashboard (estimated/influenced/realized/verified), target-vs-actual bullet charts, attribution badges.
**Tests:** DB constraints (verified needs reviewer), aggregation correctness, estimate-vs-actual calc.
**Exit (MVP complete):** Run the full demo script in `3_USER_JOURNEY.md §6` via Playwright E2E.

### MVP Hardening (Weeks 23–26)
Security review (OWASP checklist, dependency scan), performance pass (preview/SQL timings), accessibility audit, empty/error states sweep, seed/demo data, docs, backup/restore drill, demo recording.

---

## Phase 9 — Advanced Decision Support (post-MVP, ~6 wks)
Portfolio evaluation (budget/resource/risk constraints; later knapsack/OR-Tools), alternative comparison, scenario analysis (documented assumptions or real models), Business Performance Autopsy (10-step workflow), stakeholder briefings (role templates from verified findings only), performance review screen.

## Phase 10 — Advanced Analytics (progressive, ~8–12 wks)
Order by value: (1) Forecasting (baselines, time-based validation, intervals) → (2) ML classification/regression/clustering/anomaly with MLflow + SHAP → (3) NLP on feedback/tickets → (4) Document Intelligence/RAG (pgvector, citations, access control) → (5) Causal analysis (DoWhy; assumptions surfaced) → (6) Optimization (SciPy/OR-Tools). Each plugs in as a router tool returning `AnalyticalResult`.

## Phase 11 — Monitoring (~4 wks)
Monitoring rules, KPI thresholds, anomaly detection, scheduler (Prefect/APS), alerts, auto-triggered investigations, notifications.

## Phase 12 — Advanced Features (later)
Benchmarking (documented sources only), knowledge graph/analytical memory (similar investigations, assumption review), external market intelligence (licensed/approved sources), integrations (Sheets, Excel, CRM, Slack/Teams), experiment tracker, deep learning if justified.

---

## 2. Cross-Cutting Work Streams (continuous)

| Stream | Cadence |
|---|---|
| Security & governance | Review each phase; threat-model before P3, P4, P10 (RAG) |
| Test data & golden datasets | Extend every phase |
| Documentation (ADRs, API docs, runbooks) | Update on change |
| Design QA & accessibility | End of each UI phase |
| Observability (logs, run traces, LLM usage) | From P1; deepen in P4 |
| Tracker updates | Every PR/day (see `7_tracker.md`) |

## 3. Definition of Done (per task)
Code merged; tests (unit + relevant integration/analytical) passing; types/lint clean; migration included and reversible; org-isolation and permission checks present; audit events where required; loading/empty/error states (UI); docs/tracker updated.

## 4. Phase Gate Checklist
1. Exit criterion demonstrated live.
2. All phase tests green in CI.
3. No P0/P1 bugs open.
4. Security checks for the phase done.
5. Tracker updated; retro notes captured.
6. Scope for next phase confirmed (add/defer items explicitly).

## 5. Major Risks to Schedule
| Risk | Plan |
|---|---|
| LLM planning unreliable | Keep deterministic fallback templates for common question types; stub-LLM tests |
| SQL sandboxing gaps | Dedicated security test suite in P3; peer review |
| Scope creep into advanced domains | Gate via phase checklist; backlog parked in tracker |
| Large-file performance | Sampling for profile, async processing, Parquet |
| UI complexity of workspaces | Build components in P1–P2 design system first |

## 6. Suggested Team Split (if 2+ devs)
- **Dev A (backend/data/AI):** P2 ingestion → P3 engine → P4 orchestration.
- **Dev B (frontend/product):** P1 shell → P2 UI → P4 UI → P5–P8 screens, with backend workflow CRUD shared.
Contract-first: agree OpenAPI schemas at phase start; use mocked endpoints to unblock UI.
