# PRAGYA — tracker.md

**Live status. Update on every meaningful change (end of each work session at minimum).**
AI assistants: read this file at session start; update it before ending a session.

---

## 0. Header (edit me)

| Field | Value |
|---|---|
| Last updated | YYYY-MM-DD HH:MM |
| Updated by | name / AI |
| Current phase | Phase 0 — Project Setup |
| Overall MVP progress | 0 / 30 MVP features |
| Next milestone | Phase 0 exit: `docker compose up` OK, CI green |
| Current blockers | None |

### Status Legend
`[ ]` Not started · `[~]` In progress · `[x]` Done · `[!]` Blocked · `[-]` Deferred/Dropped
Priority: **P0** critical path · **P1** important · **P2** nice-to-have
Format for entries: `- [ ] ID — Task (owner) (P#) (notes/links)`

---

## 1. Phase Dashboard

| Phase | Name | Status | Progress | Start | End | Exit criterion met? |
|---|---|---|---|---|---|---|
| 0 | Project Setup | Not started | 0% | | | No |
| 1 | Foundation | Not started | 0% | | | No |
| 2 | Data Workspace | Not started | 0% | | | No |
| 3 | Analytics Engine | Not started | 0% | | | No |
| 4 | Investigation Engine | Not started | 0% | | | No |
| 5 | Opportunity Engine | Not started | 0% | | | No |
| 6 | Decision Workspace | Not started | 0% | | | No |
| 7 | Execution Workspace | Not started | 0% | | | No |
| 8 | Impact Measurement | Not started | 0% | | | No |
| — | MVP Hardening | Not started | 0% | | | No |
| 9 | Advanced Decision Support | Not started | 0% | | | — |
| 10 | Advanced Analytics | Not started | 0% | | | — |
| 11 | Monitoring | Not started | 0% | | | — |
| 12 | Advanced Features | Not started | 0% | | | — |

---

## 2. Task Board

### Phase 0 — Project Setup
- [ ] P0-01 — Create monorepo structure (backend/, frontend/, docs/) (P0)
- [ ] P0-02 — Copy the 8 project docs into `docs/` (P0)
- [ ] P0-03 — FastAPI skeleton: main, config, logging, `/healthz` (P0)
- [ ] P0-04 — Frontend skeleton: Vite + React + TS + Tailwind + shadcn/ui (P0)
- [ ] P0-05 — docker-compose: api, web, postgres(pgvector) (P0)
- [ ] P0-06 — Alembic initialised; first empty migration (P0)
- [ ] P0-07 — Lint/type/test tooling: ruff, mypy, pytest, eslint, prettier, vitest (P0)
- [ ] P0-08 — CI pipeline (lint, types, tests) (P0)
- [ ] P0-09 — Pre-commit hooks; `.env.example` (P1)

### Phase 1 — Foundation
- [ ] P1-01 — Migrations: users, organizations, memberships, role_permissions, refresh_tokens, audit_logs (P0)
- [ ] P1-02 — Auth endpoints (register/login/refresh/logout), Argon2, JWT rotation (P0)
- [ ] P1-03 — Org context dependency + RBAC permission dependency (P0)
- [ ] P1-04 — Error envelope, request-id middleware, audit helper (P0)
- [ ] P1-05 — Org & member endpoints (P0)
- [ ] P1-06 — Design tokens, dark/light, base UI components (P1)
- [ ] P1-07 — App shell: sidebar, topbar, org switcher, route guards (P0)
- [ ] P1-08 — Screens S1, S2, S3 (empty), S23 (members) (P0)
- [ ] P1-09 — Typed API client from OpenAPI; Query setup; toasts (P1)
- [ ] P1-10 — Test: cross-org isolation harness + permission matrix (P0)

### Phase 2 — Data Workspace
- [ ] P2-01 — Migrations: datasets, dataset_versions, quality_reports, business_kpis (P0)
- [ ] P2-02 — Storage abstraction (local) (P0)
- [ ] P2-03 — Upload endpoint + file validation (P0)
- [ ] P2-04 — CSV/XLSX ingestion → Parquet v1 + manifest (P0)
- [ ] P2-05 — Schema detection (P0)
- [ ] P2-06 — Profiling module (P0)
- [ ] P2-07 — Quality checks + scoring (P0)
- [ ] P2-08 — Cleaning ops + versioning (P0)
- [ ] P2-09 — Dataset endpoints (list/detail/preview/schema/profile/quality/clean/versions) (P0)
- [ ] P2-10 — UI S4, S5, S6 tabs, S7 cleaning studio (P0)
- [ ] P2-11 — Golden fixtures + hostile-file tests (P0)

### Phase 3 — Analytics Engine
- [ ] P3-01 — DuckDB runner with view registration + limits (P0)
- [ ] P3-02 — SQL validator (sqlglot) + denial test suite (P0)
- [ ] P3-03 — execution_logs + analytical_results + `AnalyticalResult` contract (P0)
- [ ] P3-04 — Analytics toolkit v1 (aggregate, rank, KPI, segment, variance, contribution, trend, EDA) (P0)
- [ ] P3-05 — Statistics v1 (descriptive, CI, t, Mann-Whitney, chi², ANOVA/Kruskal, correlations, regression) (P0)
- [ ] P3-06 — Chart spec generator + frontend chart components (P1)
- [ ] P3-07 — `/analytics/query` endpoint + query panel UI + computation drawer (P1)
- [ ] P3-08 — Analytical golden tests vs pandas/scipy (P0)

### Phase 4 — Investigation Engine
- [ ] P4-01 — Migrations: investigations, runs, findings, hypotheses (P0)
- [ ] P4-02 — `LLMClient` + stub LLM + prompt versioning (P0)
- [ ] P4-03 — Feasibility assessor (P0)
- [ ] P4-04 — Planner (Pydantic-validated, editable) (P0)
- [ ] P4-05 — LangGraph graph + router + checkpointing (P0)
- [ ] P4-06 — Verification module incl. number-match + causal lint (P0)
- [ ] P4-07 — Evidence assembler → findings with provenance (P0)
- [ ] P4-08 — Run progress events, cancel, retry bounds (P1)
- [ ] P4-09 — Report assembler + export (P1)
- [ ] P4-10 — UI S8, S9, S10, S11, S22 (P0)
- [ ] P4-11 — Agent workflow + prompt-injection + hallucination tests (P0)

### Phase 5 — Opportunity Engine
- [ ] P5-01 — Migrations: opportunities, evidence, status history (P0)
- [ ] P5-02 — Create from finding (AI draft) / manual / confirm (P0)
- [ ] P5-03 — Evaluation + priority formula + org weights (P0)
- [ ] P5-04 — Lifecycle state machine (P0)
- [ ] P5-05 — Endpoints + filters (P0)
- [ ] P5-06 — UI S12, S13, S14 (P0)
- [ ] P5-07 — Tests: formula, transitions, isolation (P0)

### Phase 6 — Decision Workspace
- [ ] P6-01 — Decisions table (append-only) + service (P0)
- [ ] P6-02 — Alternatives + evidence snapshot (P0)
- [ ] P6-03 — Permissions + audit (P0)
- [ ] P6-04 — UI S15, S16 + rejected history view (P0)

### Phase 7 — Execution Workspace
- [ ] P7-01 — Migrations: initiatives, members, milestones, tasks, initiative_kpis (P0)
- [ ] P7-02 — Create-from-decision with AI draft + confirmation gate (P0)
- [ ] P7-03 — Tasks, milestones, dependency validation, progress rollup (P0)
- [ ] P7-04 — UI S17, S18, S19 (P0)

### Phase 8 — Impact Measurement
- [ ] P8-01 — Outcomes table + classification history + constraints (P0)
- [ ] P8-02 — Baseline capture (manual + dataset query) (P0)
- [ ] P8-03 — Measurement + verification flow (P0)
- [ ] P8-04 — Impact dashboard aggregates (P0)
- [ ] P8-05 — UI S20, S21 (P0)
- [ ] P8-06 — Playwright E2E: full MVP demo script (P0)

### MVP Hardening
- [ ] H-01 — Security review (OWASP, dependency scan) (P0)
- [ ] H-02 — Performance pass (P1)
- [ ] H-03 — Accessibility audit (P1)
- [ ] H-04 — Empty/error/loading state sweep (P1)
- [ ] H-05 — Demo seed data + recording (P1)
- [ ] H-06 — Backup/restore drill + runbook (P2)

### Backlog (post-MVP; not started)
- [ ] B-01 — Portfolio evaluation & optimization (Phase 9)
- [ ] B-02 — Scenario / What-If analysis (Phase 9)
- [ ] B-03 — Business Performance Autopsy (Phase 9)
- [ ] B-04 — Stakeholder briefings (Phase 9)
- [ ] B-05 — Forecasting (Phase 10)
- [ ] B-06 — ML tooling + MLflow + SHAP (Phase 10)
- [ ] B-07 — NLP (Phase 10)
- [ ] B-08 — Document Intelligence / RAG (Phase 10)
- [ ] B-09 — Causal analysis (Phase 10)
- [ ] B-10 — Monitoring & alerts (Phase 11)
- [ ] B-11 — Benchmarking (Phase 12)
- [ ] B-12 — Knowledge graph / analytical memory (Phase 12)
- [ ] B-13 — External market intelligence (Phase 12)
- [ ] B-14 — Integrations (Phase 12)
- [ ] B-15 — Experiment tracker (Phase 12)

---

## 3. MVP Feature Checklist (30 items from PRD §12)

| # | Feature | Phase | Status |
|---|---|---|---|
| 1 | Authentication | 1 | [ ] |
| 2 | Organization context | 1 | [ ] |
| 3 | CSV and Excel uploads | 2 | [ ] |
| 4 | Data preview | 2 | [ ] |
| 5 | Profiling | 2 | [ ] |
| 6 | Data quality | 2 | [ ] |
| 7 | Basic cleaning | 2 | [ ] |
| 8 | Dataset versioning | 2 | [ ] |
| 9 | DuckDB analytics | 3 | [ ] |
| 10 | SQL | 3 | [ ] |
| 11 | EDA | 3 | [ ] |
| 12 | Selected statistics | 3 | [ ] |
| 13 | Natural-language investigation | 4 | [ ] |
| 14 | Conditional tool execution | 4 | [ ] |
| 15 | Traceable findings | 4 | [ ] |
| 16 | Evidence | 4 | [ ] |
| 17 | Report | 4 | [ ] |
| 18 | Opportunity creation | 5 | [ ] |
| 19 | Opportunity evaluation | 5 | [ ] |
| 20 | Prioritization | 5 | [ ] |
| 21 | Decision recording | 6 | [ ] |
| 22 | Initiative creation | 7 | [ ] |
| 23 | Tasks | 7 | [ ] |
| 24 | Owners | 7 | [ ] |
| 25 | Deadlines | 7 | [ ] |
| 26 | KPI targets | 7 | [ ] |
| 27 | Baselines | 8 | [ ] |
| 28 | Actual measurements | 8 | [ ] |
| 29 | Outcome tracking | 8 | [ ] |
| 30 | Impact dashboard | 8 | [ ] |

---

## 4. Screen Build Status

| Screen | Status | Screen | Status |
|---|---|---|---|
| S1 Login/Register | [ ] | S13 Opportunity Detail | [ ] |
| S2 Org Onboarding | [ ] | S14 Evaluation | [ ] |
| S3 Dashboard | [ ] | S15 Review Queue | [ ] |
| S4 Dataset List | [ ] | S16 Decision Record | [ ] |
| S5 Upload | [ ] | S17 Initiative List | [ ] |
| S6 Dataset Detail | [ ] | S18 Initiative Confirm | [ ] |
| S7 Cleaning Studio | [ ] | S19 Initiative Workspace | [ ] |
| S8 Investigation List | [ ] | S20 Impact Dashboard | [ ] |
| S9 New Investigation | [ ] | S21 Measurement Entry | [ ] |
| S10 Investigation Workspace | [ ] | S22 Reports | [ ] |
| S11 Finding Detail | [ ] | S23 Settings | [ ] |
| S12 Marketplace | [ ] | | |

## 5. Test Health

| Suite | Count | Passing | Last run |
|---|---|---|---|
| Backend unit | 0 | 0 | |
| Backend integration | 0 | 0 | |
| Analytical (golden) | 0 | 0 | |
| API | 0 | 0 | |
| Security (SQL/org/upload/injection) | 0 | 0 | |
| Agent workflow | 0 | 0 | |
| Frontend (Vitest) | 0 | 0 | |
| E2E (Playwright) | 0 | 0 | |

## 6. Decisions Log (append only)

| Date | Decision | Why | Alternatives | Doc affected |
|---|---|---|---|---|
| (init) | Modular monolith; PG + DuckDB + Parquet; LLM never computes numbers | See TRD ADRs | Microservices | TRD |
| | | | | |

## 7. Open Questions

| # | Question | Owner | Needed by | Answer |
|---|---|---|---|---|
| Q1 | Which LLM provider(s)/hosting for MVP? | | Phase 4 | |
| Q2 | Currency scope: INR only at MVP? | | Phase 2 | |
| Q3 | Max dataset size for MVP? | | Phase 2 | |
| Q4 | Deployment target (self-hosted vs SaaS)? | | Phase 0 | |
| Q5 | Who may mark outcomes "Verified"? | | Phase 8 | |
| Q6 | Default prioritization weights? | | Phase 5 | |

## 8. Risks & Issues Register

| ID | Type (Risk/Issue) | Description | Severity | Mitigation / Action | Status |
|---|---|---|---|---|---|
| R1 | Risk | Scope explosion into advanced analytics | High | Phase gates; backlog parked | Open |
| R2 | Risk | LLM hallucinated numbers | High | Number-match verification; computed-only numbers | Open |
| R3 | Risk | SQL sandbox bypass | High | sqlglot validation + denial tests + read-only DuckDB | Open |
| R4 | Risk | Cross-org data leakage | High | Isolation tests in CI | Open |
| R5 | Risk | Unreliable LLM planning | Med | Deterministic fallback templates | Open |

## 9. Blockers

| Date | Blocker | Affects | Owner | Resolution |
|---|---|---|---|---|
| | None | | | |

## 10. Changelog (newest first)

| Date | Change | By |
|---|---|---|
| YYYY-MM-DD | Project docs (PRD, TRD, journey, design, schema, plan, tracker, rules) created | |

## 11. Session Handoff Notes (overwrite each session)

**What was done last:**
**What's in progress / half-done:**
**Next 3 actions:**
1.
2.
3.
**Gotchas / things to remember:**
