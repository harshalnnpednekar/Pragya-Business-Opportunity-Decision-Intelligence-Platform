# PRAGYA — User Journey & Screen Flow

Which screens, in what order, who sees them, and what happens on each.

---

## 1. Journey at a Glance

```
[Landing/Login] → [Org Setup] → [Dashboard]
      │
      ▼
 DISCOVER      Data Workspace: Upload → Preview → Profile → Quality → Clean → Version
 INVESTIGATE   Investigation Workspace: Ask → Feasibility → Plan → Run → Evidence → Findings → Report
 EVALUATE      Opportunity Marketplace: Create from finding → Evaluate → Prioritize
 DECIDE        Decision Workspace: Review → Compare → Approve/Reject/Defer/Modify
 EXECUTE       Initiative Workspace: Draft → Confirm → Tasks → Milestones → Track
 MEASURE       Impact Workspace: Baseline → Target → Actual → Outcome classification
 LEARN         Performance Review / Reports: Estimate vs actual → History → Next opportunities
```

## 2. Global Navigation (left sidebar, in this order)

1. Overview (Dashboard)
2. Data
3. Investigations
4. Opportunities
5. Decisions
6. Initiatives
7. Impact
8. Reports
9. *Later:* Market Intelligence
10. Settings

Top bar: org switcher, global search, notifications (Soon), user menu. A persistent **workflow progress rail** on any record shows where it sits in Discover→…→Learn.

## 3. Screen Inventory (build order = journey order)

| # | Screen | Route | Primary persona | MVP |
|---|---|---|---|---|
| S1 | Login / Register | `/login`, `/register` | All | ✔ |
| S2 | Create/Select Organization | `/onboarding` | Admin | ✔ |
| S3 | Overview Dashboard | `/` | All | ✔ |
| S4 | Dataset List | `/data` | Analyst | ✔ |
| S5 | Upload Dataset | `/data/upload` | Analyst | ✔ |
| S6 | Dataset Detail (Preview/Schema/Profile/Quality/Versions tabs) | `/data/:id` | Analyst | ✔ |
| S7 | Cleaning & Transformation Studio | `/data/:id/clean` | Analyst | ✔ (cleaning) |
| S8 | Investigation List | `/investigations` | Analyst/Manager | ✔ |
| S9 | New Investigation (Ask) | `/investigations/new` | Analyst/Manager | ✔ |
| S10 | Investigation Workspace (Plan/Run/Evidence/Findings/Report) | `/investigations/:id` | Analyst | ✔ |
| S11 | Finding Detail (evidence & provenance) | `/findings/:id` | Analyst/Manager | ✔ |
| S12 | Opportunity Marketplace | `/opportunities` | Manager/Exec | ✔ |
| S13 | Opportunity Detail | `/opportunities/:id` | Manager | ✔ |
| S14 | Opportunity Evaluation panel | `/opportunities/:id/evaluate` | Manager | ✔ |
| S15 | Decision Workspace / Review Queue | `/decisions` | Manager/Exec | ✔ |
| S16 | Decision Record | `/decisions/:id` | Manager | ✔ |
| S17 | Initiative List | `/initiatives` | Manager | ✔ |
| S18 | Initiative Create/Confirm (from decision) | `/initiatives/new?decision=` | Manager | ✔ |
| S19 | Initiative Workspace (Overview/Tasks/Milestones/KPIs/Risks) | `/initiatives/:id` | Manager | ✔ |
| S20 | Impact Dashboard | `/impact` | Exec/Manager | ✔ |
| S21 | Measurement & Outcome Entry | `/initiatives/:id/measure` | Manager/Analyst | ✔ |
| S22 | Reports List / Report Viewer | `/reports`, `/reports/:id` | All | ✔ (basic) |
| S23 | Settings (Org, Members, Roles, KPIs, Weights) | `/settings/*` | Admin | ✔ |
| S24 | Decision Portfolio | `/decisions/portfolio` | Exec | Soon |
| S25 | Performance Review / Autopsy | `/performance` | Exec | Soon |
| S26 | Monitoring Rules & Events | `/monitoring` | Analyst | Soon |
| S27 | Documents | `/documents` | Analyst | Soon |
| S28 | Market Intelligence | `/market` | Exec | Later |

---

## 4. Detailed Flow, Screen by Screen

### Step 0 — Access
**S1 Login/Register** → email + password; errors inline; rate-limit message. First-time users → **S2**.
**S2 Organization** → create org (name, industry, currency, fiscal year start) or accept invite. Seeds default roles, prioritization weights, empty KPI list.
**S3 Overview Dashboard** (empty state first): checklist "1. Upload data → 2. Ask a question → 3. Create an opportunity". Later fills with KPI tiles, active opportunities, pending decisions, active initiatives, recent investigations, outcome summaries, deviations, activity feed.

### Step 1 — DISCOVER (Data)
**S4 Dataset List** — table: name, rows, columns, quality score, latest version, updated, owner. CTA *Upload dataset*.
**S5 Upload** — drag-drop CSV/XLSX; sheet selector for Excel; file checks; progress; on success → S6.
**S6 Dataset Detail** tabs:
- *Preview*: paginated table, column type badges.
- *Schema*: editable types, date formats, roles (ID, date, measure, dimension), descriptions.
- *Profile*: per-column cards (missing %, distinct, distribution mini-chart, outliers), correlations.
- *Quality*: scored dimensions + issue list with "Fix" shortcuts into S7.
- *Versions*: timeline, diff (rows/cols/ops), restore-as-new-version.
**S7 Cleaning Studio** — pick operations (missing, duplicates, type, date, category, string, invalid) → preview effect (before/after counts) → **Apply** creates new version v(n+1). Transformation history sidebar.
*Exit:* a clean, versioned dataset exists.

### Step 2 — INVESTIGATE
**S8 Investigation List** — question, status, datasets, last run, findings count.
**S9 Ask** — large text box ("Why did revenue fall last month?"), dataset(s)/version picker, optional KPI link, template suggestions. Submit → feasibility.
**S10 Investigation Workspace** — stepper:
1. **Feasibility** card: Possible / Depends / Limited / Not reliable, with reasons and missing-data notes.
2. **Plan** (editable list of steps; user may remove/add steps or approve) → *Run*.
3. **Execution** live timeline: step status, tool, duration, logs; cancel button.
4. **Evidence**: result tables/charts, SQL/code viewer ("Show computation"), stats panel (method, assumptions, n, effect size, CI).
5. **Verification** panel: checklist with pass/warn/fail.
6. **Findings**: cards with confidence, limitations, hypotheses.
7. **Report**: auto-assembled, editable, export.
CTA on each finding: **Create opportunity**.
**S11 Finding Detail** — full provenance: dataset version → method → computation → result → assumptions → limitations; "used by" list (opportunities).
*Exit:* ≥1 verified finding.

### Step 3 — EVALUATE (Opportunities)
**S12 Marketplace** — card/table toggle; filters (category, status, owner, priority range); sort; columns: title, category, impact range, confidence, effort, risk, time to benefit, priority, status, owner. Bulk select → *Compare* (Soon).
**S13 Opportunity Detail** — header (title, status chip, owner, priority), tabs: *Overview*, *Evidence* (linked findings), *Evaluation*, *Decisions*, *History*.
**S14 Evaluation** — form with impact range (low/base/high + assumptions), confidence, effort, risk, urgency, time to benefit, dependencies, cost; live **priority score breakdown** (weights visible); AI-suggested values flagged "AI draft — review". Save → status *Ready for Review*.

### Step 4 — DECIDE
**S15 Review Queue** — opportunities Ready for Review, sorted by priority; Portfolio entry point (Soon).
**S16 Decision Record** — side-by-side: opportunity, evidence, alternatives (incl. "do nothing"), risks, cost; action buttons **Approve / Reject / Defer / Modify / Request more analysis**; mandatory reason field; reviewer/date; audit trail. Approve → prompts S18. Reject → reason retained and archived-ready. Request analysis → returns to *Investigating*, optionally pre-fills a new investigation.

### Step 5 — EXECUTE
**S17 Initiative List** — status, owner, progress %, budget used, next milestone, KPI health.
**S18 Initiative Confirm** — AI-drafted objective, scope, expected outcome, budget estimate, tasks, milestones, KPI targets; every draft field editable; **owner, budget, and deadline must be explicitly confirmed** → *Create initiative*.
**S19 Initiative Workspace** tabs: *Overview* (objective, owner, timeline), *Tasks* (list/kanban; owner, due, priority, dependencies), *Milestones* (timeline), *KPIs* (baseline, target, latest actual), *Risks*, *Activity*. Status moves via explicit actions (completion needs owner confirmation).

### Step 6 — MEASURE
**S21 Measurement Entry** — choose KPI → baseline (auto-pull from dataset query or manual), target, actual, period, method, data source, owner, uncertainty, attribution notes; choose classification (Estimated / Influenced / Realized / Verified — Verified requires authorized reviewer).
**S20 Impact Dashboard** — KPI target vs actual bars/bullets, initiative performance table, estimated vs realized value, classification breakdown, attribution-limit badges, corrective-action list.
Opportunity status advances to *Completed → Measured* when outcome recorded.

### Step 7 — LEARN
**Reports (S22):** investigation, opportunity summary, decision, performance reports; export.
**Performance Review / Autopsy (S25, Soon):** KPI deviation → period → segment contributors → confounders → explanations → interventions, "observed vs causal" labelled.
**History views:** rejected opportunities with reasoning, estimate-vs-actual accuracy, failed initiatives, unreliable assumptions; searchable "similar past investigations".
Loop closes: learnings and new deviations seed new investigations (Trigger → S9).

---

## 5. Role-Based Journeys

| Persona | Typical path |
|---|---|
| Analyst Anika | S5→S6→S7→S9→S10→S11→(Create opportunity)→S13 |
| Manager Mohan | S12→S13→S14→S16→S18→S19→S21 |
| Executive Rhea | S3→S20→S24→S16→S22 |
| Admin Omkar | S2→S23 (members, roles, weights, KPIs) |
| Viewer Vik | S3→S22 |

## 6. MVP Demo Script (narrative)

**Scenario:** A retailer's marketing manager suspects ad spend is inefficient.

1. **Upload** `campaigns_q3.csv` (campaign, channel, spend, clicks, conversions, revenue, date). Platform detects schema and shows quality score 86; flags 4% missing `channel` and 12 duplicate rows.
2. **Clean:** remove duplicates, fill `channel` = "Unknown" → **v2** created.
3. **Ask:** "Which campaigns have poor conversion efficiency relative to spend?" Feasibility: *Possible*.
4. **Plan:** compute cost-per-conversion by campaign/channel → rank → compare vs. median → test difference (Mann-Whitney) → verify.
5. **Run:** DuckDB SQL + stats execute; verification passes with warning "small n for 2 campaigns".
6. **Finding:** "5 of 22 campaigns have cost-per-conversion >1.8× median and account for ₹1.4 lakh of ₹5 lakh monthly spend." Computation viewable; confidence Medium; limitation: observational, no causal claim.
7. **Create opportunity:** "Reduce inefficient advertising spend" (Cost reduction). Impact range ₹0.15–0.35 lakh/month; effort Low; risk Low; priority 0.71.
8. **Evaluate & Decide:** Manager approves with reason; alternative "do nothing" recorded.
9. **Initiative:** "Reallocate 15% of ad budget," owner Marketing Manager, 60 days, tasks (pause 5 campaigns, shift budget, weekly review), KPI: cost-per-acquisition ₹500 → ₹400.
10. **Track:** tasks progressed; milestone hit.
11. **Measure:** after 60 days, actual CPA ₹430; recorded as **Realized** (not Verified) with attribution note ("seasonality not controlled").
12. **Impact dashboard** shows target vs actual, estimate vs realized; history preserved.

## 7. Cross-Screen UX Rules
- Every number is clickable → "Show computation / provenance".
- Every AI-generated field is badged *AI draft* until user confirms.
- Every status is a labelled chip (never color alone).
- Empty, loading, error, and no-permission states exist on every screen.
- Destructive/irreversible actions (reject, cancel, delete, verify) require confirmation + reason where relevant.
- Breadcrumb always shows lineage: Dataset v2 › Investigation › Finding › Opportunity › Decision › Initiative.
