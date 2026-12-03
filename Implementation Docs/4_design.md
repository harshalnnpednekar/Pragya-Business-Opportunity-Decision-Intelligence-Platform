# PRAGYA — design.md

How it looks and feels. Source of truth for tokens, components, and patterns.

---

## 1. Design Principles

1. **Evidence first.** Numbers are never decoration; each is traceable (click → computation).
2. **Calm, professional, dense-but-legible.** A decision tool for managers, not a marketing site.
3. **Honesty in UI.** Visually distinguish *AI draft vs confirmed*, *estimated vs realized vs verified*, *correlation vs causation*, *confidence level*.
4. **Workflow awareness.** Users always see where an object sits in Discover→…→Learn and its lineage.
5. **Human in control.** Approval actions are explicit and weighty; AI suggestions are quiet and reversible.
6. **Accessible by default.** Contrast, keyboard, screen-reader labels, no color-only meaning.
7. **Consistent.** Same component = same behavior everywhere.

## 2. Brand

- **Name:** PRAGYA (प्रज्ञा — wisdom/discernment).
- **Tone:** clear, precise, measured. Avoid hype; avoid "magic AI" language.
- **Logo mark idea:** a simple geometric "P" formed from a rising path with a node (decision point).
- **Voice examples:** "Verified by 3 checks · 1 warning" not "Crushing it!"; "Estimated impact" not "You'll save".

## 3. Design Tokens

### 3.1 Color (CSS variables; light + dark)

| Token | Light | Dark | Use |
|---|---|---|---|
| `--bg` | #F7F8FA | #0E1116 | App background |
| `--surface` | #FFFFFF | #151A21 | Cards, panels |
| `--surface-2` | #F0F2F5 | #1C222B | Subtle fills, table headers |
| `--border` | #E2E5EA | #2A313C | Borders, dividers |
| `--text` | #14181F | #E8ECF2 | Primary text |
| `--text-muted` | #5B6573 | #98A2B3 | Secondary text |
| `--primary` | #3B4BDC | #7C8BFF | Primary actions, links, focus |
| `--primary-fg` | #FFFFFF | #0E1116 | Text on primary |
| `--accent` | #0E9F8E | #2DD4BF | Positive highlights, "AI-assist" accent |
| `--success` | #1F8A4C | #4ADE80 | Success / achieved |
| `--warning` | #B7791F | #FBBF24 | Warnings / caution |
| `--danger` | #C53030 | #F87171 | Errors / destructive |
| `--info` | #2B6CB0 | #60A5FA | Informational |

Chart categorical palette (colorblind-safe, 8): `#3B4BDC #0E9F8E #E08A00 #C0398F #6B7280 #2B9BD6 #8B5CF6 #84A309`. Sequential: single-hue indigo ramp. Diverging (variance): teal ↔ neutral ↔ amber/red.
All text/background pairs ≥ 4.5:1 (3:1 for large text and UI boundaries).

### 3.2 Semantic Status Colors (always paired with icon + label)

| Domain | Values |
|---|---|
| Opportunity status | New (neutral) · Investigating (info) · Ready for Review (primary) · Accepted (success) · Rejected (danger) · Deferred (warning) · In Implementation (accent) · Completed (success-outline) · Measured (success-solid) · Archived (muted) |
| Outcome class | Estimated (outline dashed, gray) · Influenced (info) · Realized (accent) · Verified (success + shield-check icon) |
| Confidence | Low (warning) · Medium (info) · High (success) — shown as 3-segment bar + label |
| Risk | Low / Medium / High — shield icons with label |
| Quality score | ≥90 success · 70–89 warning · <70 danger |
| Verification check | Pass ✔ · Warn ⚠ · Fail ✖ |
| AI provenance | `AI draft` (dashed accent chip) → `Confirmed by {user}` (solid chip) |

### 3.3 Typography
- **UI:** Inter (fallback system-ui). **Mono:** JetBrains Mono (SQL, code, IDs). Tabular numerals (`font-variant-numeric: tabular-nums`) for all numeric columns/KPIs.
- Scale (px / line-height): Display 30/38 · H1 24/32 · H2 20/28 · H3 16/24 (600) · Body 14/22 · Small 12/18 · Caption 11/16.
- Weights: 400, 500, 600. Numbers in KPI tiles 28–32/600.

### 3.4 Spacing, Radius, Elevation
- 4px base: 4, 8, 12, 16, 20, 24, 32, 48, 64.
- Radius: sm 4 (inputs, chips), md 8 (cards, buttons), lg 12 (modals).
- Elevation: flat by default; `shadow-sm` for cards on hover; `shadow-lg` for modals/popovers. Prefer borders over shadows.
- Grid: 12-col, max content width 1440, page padding 24 (desktop) / 16 (tablet).

### 3.5 Motion
Durations 120/200/320ms; ease-out. Use for: panel open/close, run-progress, list reordering, toast. Respect `prefers-reduced-motion` (disable non-essential). No decorative looping animation, except a subtle progress indicator during runs.

### 3.6 Iconography
Lucide, 16/20px, 1.5 stroke. Consistent mapping: Data `database`, Investigation `search-check`, Opportunity `lightbulb`, Decision `gavel`/`scale`, Initiative `flag`/`rocket`, Impact `trending-up`, Report `file-text`, Verified `shield-check`, AI `sparkles`, Warning `triangle-alert`.

## 4. Layout & Navigation

```
┌──────────┬───────────────────────────────────────────────┐
│ Sidebar  │ Top bar: org switcher · search · user          │
│ (240px)  ├───────────────────────────────────────────────┤
│ Overview │ Page header: title · status · primary action   │
│ Data     │ Lineage breadcrumb / workflow rail             │
│ Invest.  ├───────────────────────────────────────────────┤
│ Opport.  │ Content (cards / tables / tabs)  │ Side panel │
│ Decisions│                                  │ (evidence, │
│ Initiat. │                                  │ AI notes)  │
│ Impact   │                                                │
│ Reports  │                                                │
│ Settings │                                                │
└──────────┴───────────────────────────────────────────────┘
```
- Sidebar collapses to icons <1280px; becomes drawer <768px.
- Detail pages use **tabs** + optional right **context panel** (evidence, provenance, activity).
- **Workflow rail:** 7-node horizontal indicator (Discover … Learn) at record header, current node highlighted.

## 5. Core Components

| Component | Spec |
|---|---|
| **Button** | Primary (filled), Secondary (outline), Ghost, Destructive; sizes sm/md/lg; loading state; icon-left optional |
| **Input / Select / Textarea / DatePicker** | Label above, helper text, inline error, required marker; RHF + Zod |
| **Data Table** | Sticky header, sortable columns, column type alignment (numbers right), row selection, pagination, density toggle, empty/loading skeleton, horizontal scroll with frozen first column |
| **Cards** | Surface + border; header/body/footer; hover elevation when clickable |
| **KPI Tile** | Label, value (tabular), delta vs baseline/target with arrow + sign + text, sparkline, info-tooltip with definition & source |
| **Status Chip / Badge** | Icon + label; see §3.2 |
| **Confidence Meter** | 3-segment bar + text + tooltip explaining basis |
| **Impact Range** | `₹low — ₹base — ₹high` range bar with "Estimated" label |
| **Priority Score Badge** | Number 0–100 + tooltip breakdown (I, C, U, E, R, D with weights) |
| **Provenance Chip** | `Dataset v2 · SQL · 14 Oct` → opens computation drawer |
| **Computation Drawer** | Tabs: SQL/Code · Parameters · Raw output · Logs · Assumptions |
| **Evidence Card** | Title, chart/table thumbnail, method, n, limitation tag, "Show computation" |
| **Finding Card** | Description, confidence, limitations, hypotheses, linked opportunities |
| **Stepper / Run Timeline** | Steps with status icons, durations, expandable logs, cancel |
| **Verification Checklist** | List of checks with pass/warn/fail and explanations |
| **Quality Gauge** | Radial or bar by dimension + overall |
| **Column Profile Card** | Name, type, missing %, distinct, mini histogram/top values |
| **Version Timeline** | Vertical list, ops applied, diff summary |
| **Decision Panel** | Action buttons, mandatory reason, alternatives table, audit trail |
| **Kanban / Task List** | Draggable cards; owner avatar, due date (overdue in danger text + icon), priority |
| **Milestone Timeline** | Horizontal with markers, today line |
| **Modal / Drawer / Popover / Toast / Tooltip** | Focus-trapped; Esc to close; toasts auto-dismiss 5s (errors persist) |
| **Empty State** | Icon, one-sentence explanation, primary action |
| **AI Draft Banner** | Dashed accent border + sparkles icon + "Review before confirming" |

## 6. Data Visualization Guidelines

- Choose chart by question: ranking → horizontal bar; trend → line; composition → stacked bar (avoid pie >5 slices); distribution → histogram/box; relationship → scatter + trendline; variance/contribution → waterfall; target vs actual → bullet chart.
- Always label axes with units and ₹ formatting (Indian digit grouping option: ₹12,00,000 / ₹12 lakh).
- Show n, period, dataset version in chart footer.
- Show uncertainty (CI bands/error bars) wherever computed.
- Don't truncate bar baselines. Max 8 categories before "Other".
- Direct labels where possible; legends accessible; colors paired with pattern/label.
- Tooltips: exact value + share/delta.
- Table alternative available for every chart (accessibility + audit).
- Forecast: history solid, forecast dashed, interval shaded, "Forecast — assumptions" label.

## 7. Content & Microcopy

- Dates `14 Oct 2026`; relative time with absolute on hover. Numbers: Indian grouping per org locale; currency per org.
- Use "Estimated", "Influenced", "Realized", "Verified" exactly; never "saved" unless Realized/Verified.
- Causal wording only on causal analyses; default phrasing: "is associated with", "contributed (observed)".
- Error copy: what happened + what to do. Example: "We couldn't read column 'Date' as dates. Choose a format or exclude the column."
- Confirmations name the object: "Reject 'Reduce inefficient advertising spend'?"

## 8. States (every screen/component)

Loading (skeletons, not spinners, for tables/cards) · Empty (guided) · Error (retry + details) · Partial (some tools failed) · No permission (explain which role) · Offline/stale (banner) · Long-running (progress + background continuation).

## 9. Accessibility Checklist

- WCAG 2.1 AA contrast; visible 2px focus ring (`--primary`) offset 2px.
- Full keyboard operation; logical tab order; skip-to-content link.
- Semantic landmarks, headings in order; ARIA labels on icon-only buttons; live regions for run progress and toasts.
- Tables use proper `th` scope; charts have text summary + data table.
- Color never the sole carrier (icon + text with status).
- Target size ≥ 32px; touch 44px on tablet.
- Reduced-motion and high-contrast support.

## 10. Responsive Behavior

| Breakpoint | Behavior |
|---|---|
| ≥1280 | Full sidebar + context panel |
| 1024–1279 | Icon sidebar; context panel becomes drawer |
| 768–1023 | Drawer nav; single-column cards; tables scroll |
| <768 | Read-only views prioritized (dashboard, reports, decisions review); heavy workspaces show "best on larger screen" |

## 11. Page Layout Patterns

- **Dashboard:** KPI row (4–6 tiles) → two-column (Active opportunities | Pending decisions) → (Active initiatives | Recent investigations) → Outcome summaries → Activity.
- **Marketplace:** filter bar → results table/cards → right preview panel on row select.
- **Investigation Workspace:** left stepper, center main content, right evidence/provenance panel.
- **Initiative Workspace:** header (owner, status, progress ring) → tabs.
- **Impact Dashboard:** summary tiles (Estimated | Influenced | Realized | Verified totals) → target vs actual bullets → table → corrective actions.

## 12. Implementation Notes (Tailwind + shadcn/ui)

- Tokens defined as CSS variables in `styles/tokens.css`; mapped in `tailwind.config.ts` (`bg-surface`, `text-muted`, etc.).
- Dark mode via `class="dark"` on `<html>`; user preference persisted.
- Wrap shadcn primitives in `components/ui`; domain components in `features/*/components`.
- Storybook-style example page (`/dev/components`) for visual QA (dev only).
- Number/currency/date formatting only through `utils/format.ts` (single source).
