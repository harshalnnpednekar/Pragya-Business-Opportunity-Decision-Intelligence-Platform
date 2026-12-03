# PRAGYA — Product Requirements Document (PRD)

**Version:** 1.0 | **Status:** Draft for build | **Owner:** Product
**Workflow:** DISCOVER → INVESTIGATE → EVALUATE → DECIDE → EXECUTE → MEASURE → LEARN

---

## 1. Summary

PRAGYA is a **Business Opportunity and Decision Intelligence Platform**. It turns organizational data into evidence-backed opportunities, recorded decisions, executable initiatives, and measured outcomes — in one continuous, traceable workflow.

It is **not** a chatbot for CSV analysis. Its value is the *closed loop*: a finding becomes an opportunity, the opportunity becomes a decision, the decision becomes an initiative, the initiative's KPI is measured, and the result is remembered.

## 2. Problem Statement

| # | Problem | Consequence |
|---|---|---|
| P1 | **Analytical fragmentation** – data lives in sheets, CRM, ERP, databases | Analysts spend time consolidating before analyzing |
| P2 | **Reactive decision-making** – issues addressed after they are large | Revenue loss, churn, cost overruns |
| P3 | **Insight-to-action gap** – tools show trends but nobody owns the follow-through | Insights die in slide decks |
| P4 | **Unstructured decisions** – assumptions and intuition, no alternative comparison | Inconsistent, unauditable choices |
| P5 | **No outcome accountability** – recommendations implemented but never measured | Cannot learn what worked |
| P6 | **No analytical traceability** – recommendation lacks dataset, method, assumptions | Low trust in AI/analytics output |

## 3. Vision, Goals, Non-Goals

### 3.1 Vision
Every material business decision is backed by traceable evidence, has a named owner, and has its outcome measured and remembered.

### 3.2 Goals
- G1. Reduce time from business question → verified finding.
- G2. Reduce time from finding → recorded decision.
- G3. Make every recommendation traceable to dataset version, method, and computation.
- G4. Convert approved opportunities into trackable initiatives with KPI targets.
- G5. Measure actual outcomes against baselines, with honest attribution limits.
- G6. Preserve history (including rejected opportunities and failed initiatives) for learning.

### 3.3 Non-Goals (explicit)
- Not a generic BI/dashboard builder.
- Not a general-purpose chatbot.
- Not autonomous: AI never approves decisions, commits budgets, or assigns ownership.
- Not claiming novel AI/analytics technology; differentiation is workflow integration.
- Not a replacement for full project-management suites (initiative/task tracking is intentionally lightweight).
- No deep learning, benchmarking, external market intelligence, or graph DB in the MVP.

## 4. Target Users and Personas

| Persona | Role | Primary needs | Main workspaces |
|---|---|---|---|
| **Anika – Analyst** | Business/data analyst | Upload, clean, investigate, produce verified findings | Data, Investigation |
| **Mohan – Manager** | Marketing/Sales/Ops manager | Review opportunities, decide, run initiatives | Opportunities, Decisions, Initiatives |
| **Rhea – Executive** | CEO/CFO | Strategic view, portfolio, impact, briefings | Dashboard, Portfolio, Impact, Reports |
| **Omkar – Org Admin** | Admin | Members, roles, settings, retention | Settings |
| **Vik – Viewer** | Stakeholder | Read-only access to permitted items | Reports, Dashboard |

## 5. Product Positioning

| Conventional analytics tools | PRAGYA |
|---|---|
| Generate dashboards | Investigate business problems |
| Answer analytical questions | Identify actionable opportunities |
| Show trends | Evaluate interventions |
| Provide insights | Convert insights into decisions |
| Generate recommendations | Create execution plans |
| Track dashboards | Track initiatives and KPI outcomes |
| Produce reports | Maintain decision and outcome history |

## 6. Core Concepts (Glossary)

- **Dataset / DatasetVersion** – a logical dataset and its immutable, reproducible versions.
- **Investigation / Run** – a business question and each execution of its plan.
- **Finding** – a verified analytical result with evidence, method, assumptions, limitations.
- **Hypothesis** – a candidate explanation under investigation (not a conclusion).
- **Opportunity** – a business improvement linked to evidence, with impact/confidence/effort/risk.
- **Decision** – a human-recorded approve/reject/defer/modify with reasoning.
- **Initiative** – approved work with owner, tasks, milestones, budget, KPI targets.
- **Outcome** – measured actual result, classified as Estimated / Influenced / Realized / Verified.
- **Provenance** – the chain Dataset version → Method → Computation → Finding.

## 7. Product Modules (Functional Scope)

### 7.1 Data Workspace
Upload, preview, schema detection, profiling, quality assessment, cleaning, transformations, versioning, metadata, validation.

### 7.2 Investigation Workspace
Business question, feasibility check, investigation plan, dataset selection, tool execution (SQL/EDA/stats now; ML/forecast/NLP/docs later), verification, evidence, findings, hypotheses, limitations, reports.

### 7.3 Business Opportunity Marketplace
Ranked, filterable list of opportunities across eight categories: Revenue growth, Cost reduction, Customer retention, Process efficiency, Operational risk reduction, Resource optimization, Customer experience, Product/service improvement.

### 7.4 Decision Workspace
Alternative comparison, impact/cost/risk assessment, tradeoffs, constraints, approval/rejection/deferral/modification, decision records with audit trail.

### 7.5 Initiative Workspace
Objective, scope, owner, team, tasks, milestones, deadlines, dependencies, budget, risks, KPI targets, progress.

### 7.6 Impact & Performance Workspace
Baseline, target, actual, measurement period/method/source, uncertainty, attribution limitations, outcome classification, corrective actions.

### 7.7 Later Modules
Reporting & stakeholder briefings, Document Intelligence (RAG), Business Performance Autopsy, What-If Scenario Analysis, Decision Portfolio optimization, Monitoring & Alerts, Experiment Tracker, Benchmarking, External Market Intelligence, Knowledge Graph.

## 8. Functional Requirements

Priority: **M** = MVP, **S** = Soon (post-MVP), **L** = Later.

### 8.1 Authentication & Organization
| ID | Requirement | Pri |
|---|---|---|
| FR-AUTH-1 | Register, login, logout, token refresh | M |
| FR-AUTH-2 | Passwords hashed with Argon2 | M |
| FR-ORG-1 | Create organization; user belongs to ≥1 via membership | M |
| FR-ORG-2 | Invite/add members with roles | M |
| FR-ORG-3 | Every record scoped to an organization; strict isolation | M |
| FR-RBAC-1 | Roles: Org Admin, Analyst, Manager, Executive, Viewer; permissions configurable | M |

### 8.2 Data Workspace
| ID | Requirement | Pri |
|---|---|---|
| FR-DATA-1 | Upload CSV and Excel; validate type, size, content | M |
| FR-DATA-2 | Preview first N rows | M |
| FR-DATA-3 | Auto schema detection (types, date columns, categoricals) | M |
| FR-DATA-4 | Profiling: dimensions, types, missing, duplicates, cardinality, outliers, distributions | M |
| FR-DATA-5 | Quality report: completeness, validity, uniqueness, consistency, freshness (+ referential integrity when multi-table) | M |
| FR-DATA-6 | Cleaning ops: missing values, duplicates, type/date/category/string normalization, invalid records | M |
| FR-DATA-7 | Transformations: filter, derive column, aggregate, join, group | S |
| FR-DATA-8 | Every clean/transform creates a **new immutable version** with transformation history | M |
| FR-DATA-9 | JSON/Parquet ingestion; DB connectors | S/L |

### 8.3 Analytics Engine
| ID | Requirement | Pri |
|---|---|---|
| FR-AN-1 | Execute read-only SQL via DuckDB over dataset versions | M |
| FR-AN-2 | SQL guardrails: read-only, allow-listed tables, validation, timeout, row limit, logging, org isolation, parameterization | M |
| FR-AN-3 | EDA and KPI calculation, segmentation, variance & contribution analysis, trend analysis | M |
| FR-AN-4 | Statistics (descriptive, CI, t-test, chi-square, ANOVA, correlation, regression) reporting method, assumptions, n, effect size, CI, limitations | M (selected) |
| FR-AN-5 | Tables and charts for results | M |
| FR-AN-6 | ML, forecasting, NLP, document retrieval, causal, optimization | S/L |

### 8.4 Investigation Engine
| ID | Requirement | Pri |
|---|---|---|
| FR-INV-1 | Create investigation from natural-language question | M |
| FR-INV-2 | Feasibility assessment: state when a question cannot be reliably answered | M |
| FR-INV-3 | Generate a structured, editable plan; plan is dynamic (not every tool runs) | M |
| FR-INV-4 | Conditional tool routing and bounded execution | M |
| FR-INV-5 | Verification step (relevance, executed calcs, assumptions, sample sufficiency, causal-language check, numeric consistency, limitations) | M |
| FR-INV-6 | Findings with full evidence record (see §8.5) | M |
| FR-INV-7 | Run history and execution logs | M |
| FR-INV-8 | Triggers other than user question (KPI deviation, anomaly, schedule) | S |
| FR-INV-9 | Report generation (Markdown/HTML/PDF export) | M (basic) |

### 8.5 Finding Record (required fields)
Finding ID, description, evidence, dataset ref, **dataset version**, method, result, supporting computation (SQL/code + output), confidence/uncertainty, assumptions, limitations, related hypotheses.

### 8.6 Opportunity Marketplace
| ID | Requirement | Pri |
|---|---|---|
| FR-OPP-1 | Create opportunity manually or from a finding (AI-drafted, user-confirmed) | M |
| FR-OPP-2 | Fields: title, description, category, origin, evidence refs, impact estimate **range**, confidence, effort, risk, time to benefit, dependencies, owner, priority, status | M |
| FR-OPP-3 | Prioritization: `P = wI·I + wC·C + wU·U − wE·E − wR·R − wD·D` with configurable weights; labelled as heuristic | M |
| FR-OPP-4 | Lifecycle: New → Investigating → Ready for Review → Accepted / Rejected / Deferred → In Implementation → Completed → Measured → Archived | M |
| FR-OPP-5 | Rejected opportunities keep history and reasoning | M |
| FR-OPP-6 | Filter/sort by category, status, priority, owner | M |

### 8.7 Decision Workspace
| ID | Requirement | Pri |
|---|---|---|
| FR-DEC-1 | Record decision: approve / reject / defer / modify / request more analysis | M |
| FR-DEC-2 | Decision record: opportunity, decision-maker, reason, alternatives, evidence, date, notes, audit trail | M |
| FR-DEC-3 | Approval creates initiative draft | M |
| FR-DEC-4 | Alternative comparison, tradeoffs | S |
| FR-DEC-5 | Portfolio under budget/resource/risk constraints; later optimization | S/L |
| FR-DEC-6 | Scenario / What-If analysis using real models or documented assumptions | L |

### 8.8 Initiative Workspace
| ID | Requirement | Pri |
|---|---|---|
| FR-INI-1 | Create initiative from approved opportunity (AI drafts; **user approves** owner, budget, commitments) | M |
| FR-INI-2 | Objective, scope, expected outcome, budget, owner, team, deadline | M |
| FR-INI-3 | Tasks: title, description, owner, due date, status, priority, dependencies | M |
| FR-INI-4 | Milestones and dependencies | M (basic) |
| FR-INI-5 | KPI targets with baseline | M |
| FR-INI-6 | Progress tracking, risks | M |

### 8.9 Impact Measurement
| ID | Requirement | Pri |
|---|---|---|
| FR-IMP-1 | Record baseline, target, actual per KPI, with period, method, data source, owner | M |
| FR-IMP-2 | Classify outcomes: Estimated, Influenced, Realized, Verified (distinct, never conflated) | M |
| FR-IMP-3 | Record uncertainty and attribution limitations | M |
| FR-IMP-4 | Impact dashboard: targets vs actuals, initiative performance | M |
| FR-IMP-5 | Corrective actions; estimate-vs-actual learning loop | S |
| FR-IMP-6 | Business Performance Autopsy (10-step workflow) | S |

### 8.10 Reports, Monitoring, Others
| ID | Requirement | Pri |
|---|---|---|
| FR-REP-1 | Investigation report, opportunity summary, decision report, performance report | M (investigation) |
| FR-REP-2 | Role-specific stakeholder briefings from verified findings only | S |
| FR-MON-1 | Monitoring rules, KPI thresholds, anomaly alerts, triggered investigations | S |
| FR-DOC-1 | Document upload, chunking, embedding, cited retrieval | S |
| FR-EXP-1 | Experiment tracker (hypothesis, control/treatment, sample size, result) | L |
| FR-BEN-1 | Benchmarking with fully documented source/comparability | L |
| FR-EXT-1 | External market intelligence | L |
| FR-INT-1 | Integrations (Sheets, Excel, CRM, Slack, etc.) | L |

## 9. AI Behavior Requirements

**AI may:** interpret questions, plan investigations, draft SQL, select tools, structure hypotheses, explain *verified* results, draft reports/initiatives/tasks.

**AI must not:** invent numbers, fabricate data, claim causation without causal evidence, approve decisions, bypass access controls, execute unrestricted SQL/code, or claim an initiative is complete without user confirmation.

**Honesty rules:** every number shown in a finding must come from an executed, stored computation; every impact estimate is a range with assumptions; descriptive ≠ predictive ≠ causal must be labelled.

## 10. Human-in-the-Loop Gates

| Gate | Human action required |
|---|---|
| Finding → Opportunity | User confirms creation |
| Opportunity → Decision | Authorized role records decision |
| Decision → Initiative | User approves owner, budget, KPIs |
| Task/Initiative completion | Owner confirms |
| Outcome "Verified" | Reviewer confirms per defined verification process |

## 11. Non-Functional Requirements

| Area | Requirement |
|---|---|
| Security | Org isolation, RBAC, secure uploads, Argon2, JWT, audit logs, OWASP, prompt-injection protection |
| Reproducibility | Same dataset version + same query = same result |
| Performance | Preview <2s; typical SQL result <5s on ≤1M rows; long runs async with progress |
| Reliability | Runs are resumable/inspectable; failures logged with retry history |
| Auditability | All decisions, status changes, and security-relevant actions logged |
| Accessibility | WCAG 2.1 AA target; keyboard navigation; non-color status cues |
| Responsiveness | Desktop-first; usable on tablet; read-only mobile views |
| Privacy | Data minimization, retention and deletion policies |
| Testability | Analytical tests against known datasets with expected outputs |

## 12. MVP Definition

**Demo workflow:** Upload Dataset → Profile → Investigate → Analyze → Verify → Generate Finding → Create Opportunity → Evaluate → Approve → Create Initiative → Track Tasks → Measure Outcome.

**MVP includes (30 items):** auth; org context; CSV/Excel upload; preview; profiling; quality; basic cleaning; versioning; DuckDB analytics; SQL; EDA; selected statistics; NL investigation; conditional tool execution; traceable findings; evidence; report; opportunity creation/evaluation/prioritization; decision recording; initiative creation; tasks; owners; deadlines; KPI targets; baselines; actual measurements; outcome tracking; impact dashboard.

**MVP excludes:** ML, forecasting, NLP, RAG, causal, optimization, deep learning, benchmarking, market intelligence, knowledge graph, integrations, experiment tracker, scenario engine.

## 13. Success Metrics

**Technical:** reproducible results; quality checks work; routing reliable; investigations complete; findings traceable; SQL controlled; org isolation verified; workflow tests pass.
**Product:** users complete investigations; understand evidence; opportunities are actionable; decisions recorded; initiatives managed; KPIs recorded; reports useful.
**Business workflow:** ↓ time question→analysis; ↓ time finding→decision; ↑ traceability; ↑ initiative visibility; ↑ outcome tracking; better prioritization.

## 14. Risks

| Risk | Mitigation |
|---|---|
| Scope explosion | MVP-first; phased domains |
| Unsupported impact claims | Ranges, assumptions, 4-level outcome classification |
| Hallucinated numbers | Execute → store → verify; numbers only from stored computations |
| Poor opportunity quality | Evidence validation, effect size, limitations, user feedback |
| False causal claims | Label analysis type; experiments; sensitivity checks |
| Privacy/leakage | Isolation, restricted tools, audit |
| Agent complexity | Bounded routing, structured outputs, retries, human gates |
| Outcome misattribution | Baselines, periods, experiments, attribution notes |
| Benchmark/external data unreliability | Defer; source metadata; never manufacture averages |

## 15. Open Questions
1. Which LLM provider(s) and hosting model for MVP?
2. Single-currency (₹) at MVP, or multi-currency?
3. Expected max dataset size for MVP (rows/MB)?
4. Self-hosted vs SaaS deployment target?
5. Who may mark an outcome "Verified" (role/process)?
6. Default prioritization weights per organization?
