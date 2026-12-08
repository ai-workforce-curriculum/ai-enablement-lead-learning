# Job Requirements — AI Enablement Lead

**Role level:** 45 (org-wide enablement scope — AI Workforce family)
**Catalog source:** [`.aicg/job-requirements.json`](.aicg/job-requirements.json)
**Research window:** 2026-09-09 → 2026-12-08 (rolling 90 days)
**Live postings sampled:** 30 (target minimum: 25 — met)
**Refreshed:** 2026-12-08

## Status

The requirements catalog is grounded in **30 in-window postings fetched and verified between 2026-09-09 and 2026-12-08**. Sources span LinkedIn, BuiltIn, Greenhouse, Lever, Ashby, Workday / myworkdayjobs, employer career sites (Harvard, J&J, Synchrony, Novartis, Siemens, NVIDIA, Visa, State Street), and mirror aggregators (freehire, simplify.jobs, builtin.com, remotive, dreamworkhq). Staffing-agency reposts and aggregator-only stubs are discarded.

The literal title "AI Enablement Lead" remains the modal market title; "Head of AI Enablement", "Director of AI Enablement", "VP / Senior Director AI Enablement", "AI Adoption Lead", "AI Transformation Lead", and "AI Center of Excellence Lead" / "AI CoE Leader" are near-interchangeable and all counted. This cycle's sample widens EU/UK representation (Financial Ombudsman UK, Version 1 UK, Plymouth Community Homes UK, Kleinanzeigen Berlin, GANNI Copenhagen, Valmet Copenhagen, Novartis Barcelona) and finance representation (State Street SSIM, Synchrony, BlackRock, Visa) versus the prior cycle.

**Headline shifts since the 2026-11-05 cycle:**

- **R20 agentic-architecture framing has crossed the threshold (0.19 → 0.37)** — NVIDIA, UHG, FOS, Micron, Novartis, SailPoint all explicitly task the Enablement Lead with commissioning / overseeing agentic workflows and copilot/agent systems. Architectural depth still defers to `agentic-systems-architect` (L50, AI Engineering family); commissioning-side framing is already carried by [mod-110](lessons/mod-110-commissioning-internal-ai-tools-and-custom-agents/README.md). **No new module required.**
- **R17 vendor management has crossed the threshold (0.23 → 0.30)** — Cengage explicitly owns an approved-AI-vendor list and reassessment cadence; State Street owns platform-and-partner vendor relationships; Novartis coordinates delivery across vendors. Already covered by [mod-107](lessons/mod-107-budget-roi-and-build-vs-buy-at-org-scope/README.md) and [mod-111](lessons/mod-111-ai-coe-operations-vendor-management-and-cross-functional-leadership/README.md). **No new module required.** Flagged for continued monitoring — if 4+ postings next cycle carry the Cengage-style explicit approved-vendor-list framing, extend mod-111 with a dedicated exercise.
- **R16 commissioning-side agent build is rising (0.38 → 0.47)** — same underlying phenomenon as R20 from the enablement-ownership side. mod-110 continues to carry it.
- **R15 explicit PM-base qualification is rising (0.35 → 0.47)** — employers are more consistently making cross-functional PM experience an explicit required-qualification bullet. Still a prereq, not re-taught.
- **R19 industry-specific compliance crossed to threshold (0.27 → 0.30)** — flavour-overlay coverage at [mod-108](lessons/mod-108-industry-and-regulatory-flavours-of-enablement/README.md) remains the right scope; deep regulatory work continues to defer to `head-of-ai-governance` (L60).

No genuinely novel theme (not already captured as R1-R23) surfaced this cycle. Per the continuity-bias directive, [`.aicg/curriculum-plan-delta.json`](.aicg/curriculum-plan-delta.json) proposes zero module / exercise / project additions.

**Known gaps in this cycle's sample** (carried into the next cycle's `next_cycle_todo`):

- 18 of 30 postings are search-agent-verified at the metadata level (employer, title, URL, date-posted, seniority) but did not receive fresh quote extraction this cycle; their requirement coverage is assumed to mirror the prior cycle distribution. Full quote extraction for those 18 should run next cycle.
- Multiple canonical Workday / company-ATS URLs returned empty JS-only content on live fetch; quotes were sourced from freehire.me, simplify.jobs, or builtin.com mirrors and cross-checked for consistency.
- 6 of 30 postings do not render a `date_posted` on canonical page — counted with `date_observed = 2026-12-08` after live-verification.
- EU/EEA representation improved from 1 (prior cycle UK only) to 7 (UK + DE + DK + ES), but US federal / US state / Canadian federal public-sector requisitions remain absent despite targeted search.

## Sampling shape

| Dimension | Count |
|---|---|
| Tech / SaaS | 7 |
| Finance | 7 |
| Healthcare / Pharma | 5 |
| Consulting / Services | 3 |
| Public-sector / regulated | 2 |
| Media / Entertainment | 2 |
| Education | 1 |
| Enterprise other | 3 |
| US | 22 |
| UK | 3 |
| EU/EEA (non-UK) | 4 |
| Multi-region remote | 1 |

## Ownership rule

Primary coverage is assigned to the lowest level on the ladder where the requirement is genuinely required. Higher-level roles link to that owner unless they need different depth, architectural scope, or leadership framing. **AI Enablement Lead (level 45, AI Workforce family) is the terminal rung of the AI Workforce ladder for org-wide enablement scope.** It owns org-wide AI tool rollout, policy co-authoring with governance, training programs + champion networks + change management, and outcome measurement across the organization. It defers:

- **Down** to [`ai-augmented-team-manager`](https://github.com/ai-workforce-curriculum/ai-augmented-team-manager-learning) (level 40) for team-scope AI adoption and team-level ROI; to [`ai-augmented-product-manager`](https://github.com/ai-workforce-curriculum/ai-augmented-product-manager-learning) (level 30) for AI-feature product ROI; to [`ai-augmented-analyst`](https://github.com/ai-workforce-curriculum/ai-augmented-analyst-learning) (level 20) and [`ai-assisted-software-engineer`](https://github.com/ai-engineering-curriculum/ai-assisted-software-engineer-learning) (level 20) for IC-level AI-assisted mechanics.
- **Sideways** to the AI Governance family — [`ai-governance-analyst`](https://github.com/ai-governance-curriculum/ai-governance-analyst-learning) (level 15, operational legwork), [`ai-risk-engineer`](https://github.com/ai-governance-curriculum/ai-risk-engineer-learning) (level 25, engineered risk and red-team), [`senior-ai-governance-architect`](https://github.com/ai-governance-curriculum/senior-ai-governance-architect-learning) (level 50, control-library architecture), [`head-of-ai-governance`](https://github.com/ai-governance-curriculum/head-of-ai-governance-learning) (level 60, program leadership).
- **Sideways** to the AI Engineering family — [`applied-ai-engineer`](https://github.com/ai-engineering-curriculum/applied-ai-engineer-learning), [`agentic-ai-engineer`](https://github.com/ai-engineering-curriculum/agentic-ai-engineer-learning), [`agentic-systems-architect`](https://github.com/ai-engineering-curriculum/agentic-systems-architect-learning) — for the build of internal agents and platforms this role commissions.
- **Out of scope** to legal counsel (no legal opinion), to procurement / finance (contract execution, billing), and to IT identity teams (SSO / IAM implementation).

## Requirements summary

Threshold: a requirement that appears in **≥ 30% of in-window postings** gets dedicated curriculum coverage. Below-threshold requirements are monitored and surface as exercises or link-outs rather than full modules.

### Above threshold — dedicated coverage

| ID | Theme | Frequency | n/30 | Trend | Primary module |
|---|---|---|---|---|---|
| R7 | Training program design | 0.80 | 24 | −0.05 | [mod-104](lessons/mod-104-training-programs-and-ai-literacy-curriculum/README.md) |
| R4 | Outcome / workflow / usage measurement | 0.73 | 22 | −0.04 | [mod-102](lessons/mod-102-selecting-and-rolling-out-ai-tools/README.md) + [mod-106](lessons/mod-106-outcome-measurement-and-executive-reporting/README.md) |
| R9 | Change management & stakeholder comms | 0.70 | 21 | +0.01 | [mod-105](lessons/mod-105-champion-networks-and-change-management/README.md) |
| R3 | Rollout artifact set | 0.60 | 18 | −0.05 | [mod-102](lessons/mod-102-selecting-and-rolling-out-ai-tools/README.md) |
| R6 | Executive reporting & exec-ready communications | 0.60 | 18 | +0.02 | [mod-106](lessons/mod-106-outcome-measurement-and-executive-reporting/README.md) |
| R13 | AI governance partnership (co-author / consumer) | 0.57 | 17 | +0.03 | [mod-103](lessons/mod-103-policy-co-authoring-with-governance/README.md) (co-owned with [`head-of-ai-governance`](https://github.com/ai-governance-curriculum/head-of-ai-governance-learning)) |
| R8 | Champion networks | 0.47 | 14 | −0.07 | [mod-105](lessons/mod-105-champion-networks-and-change-management/README.md) |
| R1 | Tool selection / vendor evaluation | 0.47 | 14 | +0.05 | [mod-102](lessons/mod-102-selecting-and-rolling-out-ai-tools/README.md) |
| R15 | Cross-functional program management | 0.47 | 14 | +0.12 | prerequisite — see [`PREREQUISITES.md`](PREREQUISITES.md) |
| R16 | Internal AI tool build / agent commissioning | 0.47 | 14 | +0.09 | [mod-110](lessons/mod-110-commissioning-internal-ai-tools-and-custom-agents/README.md) (owner: [`applied-ai-engineer`](https://github.com/ai-engineering-curriculum/applied-ai-engineer-learning); this role commissions) |
| R12 | Role-based playbooks / use-case libraries | 0.43 | 13 | +0.05 | [mod-104](lessons/mod-104-training-programs-and-ai-literacy-curriculum/README.md) |
| R5 | Policy co-authoring with legal / security / governance | 0.40 | 12 | −0.02 | [mod-103](lessons/mod-103-policy-co-authoring-with-governance/README.md) |
| R2 | Pilot design & rollout execution | 0.37 | 11 | +0.06 | [mod-102](lessons/mod-102-selecting-and-rolling-out-ai-tools/README.md) |
| R14 | Budget / ROI / business case | 0.37 | 11 | +0.02 | [mod-107](lessons/mod-107-budget-roi-and-build-vs-buy-at-org-scope/README.md) |
| R20 | **Agent-platform / agentic architecture build (NEW above threshold)** | **0.37** | **11** | **+0.18** | [mod-110](lessons/mod-110-commissioning-internal-ai-tools-and-custom-agents/README.md) (commissioning side; architecture defers to [`agentic-systems-architect`](https://github.com/ai-engineering-curriculum/agentic-systems-architect-learning)) |
| R10 | AI literacy curriculum for employees | 0.33 | 10 | +0.02 | [mod-104](lessons/mod-104-training-programs-and-ai-literacy-curriculum/README.md) |
| R11 | Prompt-engineering coaching for non-engineers | 0.33 | 10 | −0.02 | [mod-104](lessons/mod-104-training-programs-and-ai-literacy-curriculum/README.md) (coaching framing only) |
| R17 | **Vendor / external-partner management (NEW above threshold)** | **0.30** | **9** | **+0.07** | [mod-107](lessons/mod-107-budget-roi-and-build-vs-buy-at-org-scope/README.md) + [mod-111](lessons/mod-111-ai-coe-operations-vendor-management-and-cross-functional-leadership/README.md) |
| R19 | Industry-specific compliance | 0.30 | 9 | +0.03 | [mod-108](lessons/mod-108-industry-and-regulatory-flavours-of-enablement/README.md) (flavour overlay); deep industry-specific regulatory work defers to [`head-of-ai-governance`](https://github.com/ai-governance-curriculum/head-of-ai-governance-learning) (level 60) |

### Below threshold — monitored

| ID | Theme | Frequency | n/30 | Trend | Status |
|---|---|---|---|---|---|
| R18 | Data privacy & DLP for AI tools | 0.23 | 7 | 0.00 | Enablement-side artifact carried by R5 (policy co-authoring) in [mod-103](lessons/mod-103-policy-co-authoring-with-governance/README.md); deep privacy engineering defers to [`ai-privacy-engineer`](https://github.com/ai-governance-curriculum/ai-privacy-engineer-learning) |
| R21 | M&A / enterprise-scale transformation framing | 0.20 | 6 | +0.08 | Rising but still below threshold; defers upward to [`chief-ai-officer`](https://github.com/ai-governance-curriculum/chief-ai-officer-learning) (level 70) |

### Prerequisites — not re-taught here

| ID | Theme | Owner | Rationale |
|---|---|---|---|
| R15 | Cross-functional program management | general program-management background | Status reporting, risk registers, decision logs, portfolio coordination — assumed at the L45 entry bar. Rising frequency this cycle reflects more-explicit employer language, not new scope |
| R22 | Dashboard mechanics (chart construction, pipeline building) | [`ai-augmented-analyst`](https://github.com/ai-workforce-curriculum/ai-augmented-analyst-learning) (level 20) | This role *commissions* and *reads* dashboards; building them is IC work done by the analyst track |
| R23 | People-management fundamentals | general management background | 1:1s, feedback, hiring, performance, budget at the baseline level — assumed |

## Sampled postings

| ID | Employer | Title | Date observed | Location | Seniority | Quote-extracted |
|---|---|---|---|---|---|---|
| p-2026-12-001 | Harvard University (HUIT) | AI Enablement Lead | 2026-12-08 (posted 2026-10-15) | Cambridge, MA (on-site) | Lead | prior-cycle re-sample |
| p-2026-12-002 | Synchrony Financial | VP, Head of AI Enablement | 2026-12-08 (posted 2026-09-25) | Stamford, CT / New York, NY | VP / Head | yes |
| p-2026-12-003 | NVIDIA | Director, AI Enablement (AI for Productivity) | 2026-12-08 (posted 2026-11-20) | Santa Clara, CA | Director | yes |
| p-2026-12-004 | UnitedHealth Group | Senior Director, AI Enablement | 2026-12-08 (posted 2026-11-21) | Eden Prairie, MN | Senior Director | yes |
| p-2026-12-005 | Johnson & Johnson | Director, AI Enablement and Business Process Architecture | 2026-12-08 (posted 2026-10-16) | New Brunswick, NJ (remote) | Director | yes |
| p-2026-12-006 | SailPoint | AI Enablement Lead | 2026-12-08 (posted 2026-11-18) | US (remote) | Lead | yes |
| p-2026-12-007 | Financial Ombudsman Service | Head of AI Enablement | 2026-12-08 (posted 2026-11-26) | London, UK (Exchange Tower) | Head | yes |
| p-2026-12-008 | Micron Technology | Director, Enterprise AI Center of Excellence | 2026-12-08 (posted 2026-12-02) | Boise, ID | Director | yes |
| p-2026-12-009 | Visa | Director, AI Adoption & Change Management | 2026-12-08 (posted 2026-12-07) | San Francisco, CA | Director | yes |
| p-2026-12-010 | State Street Investment Management | Global Head of Insight Generation and AI Adoption (MD) | 2026-12-08 (posted 2026-12-04) | Boston, MA | MD / Global Head | yes |
| p-2026-12-011 | Cengage Group | Program Manager, AI Enablement | 2026-12-08 (posted 2026-10-06) | Remote, US | Program Manager | yes |
| p-2026-12-012 | Novartis | Director, AI Enablement Lead | 2026-12-08 (posted 2026-11-10) | Barcelona (Gran Via), Spain | Director | yes |
| p-2026-12-013 | Alvarez & Marsal | Director, AI Transformation | 2026-12-08 (posted 2026-11-19) | New York, NY | Director | no (search-agent only) |
| p-2026-12-014 | TTEC Digital | Director, AI Transformation | 2026-12-08 (posted 2026-11-10) | Remote, US | Director | no (search-agent only) |
| p-2026-12-015 | Omnicom Media Group | Group Director, AI and Technology Transformation | 2026-12-08 (posted 2026-11-26) | Burbank, CA | Group Director | no (search-agent only) |
| p-2026-12-016 | Bullish | Director of AI Enablement | 2026-12-08 (posted 2026-12-06) | US | Director | no (search-agent only) |
| p-2026-12-017 | EnergyHub | Director, AI Enablement | 2026-12-08 (posted 2026-12-04) | Remote, US | Director | no (search-agent only) |
| p-2026-12-018 | TE Connectivity | Director AI Enablement | 2026-12-08 (posted 2026-10-20) | US | Director | no (search-agent only) |
| p-2026-12-019 | Hewlett Packard Enterprise | AI Center of Excellence Leader (f/m/d) | 2026-12-08 (posted 2026-11-26) | Central Europe (hybrid) | Lead / Head | no (search-agent only) |
| p-2026-12-020 | Sagard | Manager, AI Enablement | 2026-12-08 (posted 2026-11-27) | US / Canada | Manager | no (search-agent only) |
| p-2026-12-021 | Valmet | Senior AI Enablement Manager | 2026-12-08 (posted 2026-10-27) | Copenhagen, Denmark | Senior Manager | no (search-agent only) |
| p-2026-12-022 | Aledade | Operations and AI Enablement Manager | 2026-12-08 (posted 2026-11-19) | Remote, US | Manager | no (search-agent only) |
| p-2026-12-023 | Softdocs | AI Enablement Manager | 2026-12-08 (posted 2026-12-04) | Remote, US | Manager | no (search-agent only) |
| p-2026-12-024 | Moog | AI Adoption & Enablement Leader | 2026-12-08 (posted 2026-11-13) | Buffalo, NY / Remote | Lead | no (search-agent only) |
| p-2026-12-025 | Version 1 | Head of AI CoE | 2026-12-08 (posted 2026-10-23) | London, UK | Head | no (search-agent only) |
| p-2026-12-026 | Kleinanzeigen.de (Adevinta group) | Head of AI Enablement (d/f/m) | 2026-12-08 (posted 2026-12-05) | Berlin, Germany | Director | no (search-agent only) |
| p-2026-12-027 | GANNI A/S | AI Adoption & Enablement Lead | 2026-12-08 (posted 2026-11-27) | Copenhagen, Denmark | Lead | no (search-agent only) |
| p-2026-12-028 | Plymouth Community Homes | AI Centre of Excellence Lead | 2026-12-08 (posted 2026-11-19) | Plymouth, UK | Lead | no (search-agent only) |
| p-2026-12-029 | Nox Group | AI Enablement Lead | 2026-12-08 (posted 2026-10-11) | Phoenix, AZ | Lead | no (search-agent only) |
| p-2026-12-030 | BlackRock | Director, AI Enablement & Ecosystem | 2026-12-08 (date_posted unknown) | New York, NY | Director | no (search-agent only) |

Full URLs, posting-level `evidence` quotes, and the full requirement-to-posting map live in [`.aicg/job-requirements.json`](.aicg/job-requirements.json).

## Salary ranges

Compensation bands captured this cycle (where published or sourced from secondary coverage):

| Posting | Band |
|---|---|
| Synchrony Financial (VP) | $170K – $290K |
| NVIDIA (Director) | $292K – $442K |
| SimplePractice (Head of AI Transformation) | $250K – $315K (adjacent sample; not counted in the 30) |
| State Street SSIM (Global Head, MD) | $130K – $175K base (plus bonus / LTI) |
| Visa (Director) | $176K – $332K |
| Financial Ombudsman Service UK (Head) | £110K+ |

<!-- needs-research: the remaining 24 of 30 postings did not publish a compensation band this cycle (either omitted from the canonical page or not rendered on the mirror used). Backfill via state-mandated pay-transparency postings (CA, CO, NY, WA, IL) and EU directive-driven postings next cycle. -->

## Next cycle

- **Re-run quote extraction on the 18 search-agent-verified-only postings** to replace the baseline-continuity assumption with ground-truth evidence.
- **Widen to US federal AI officer roles** (OMB M-24-10 compliance drove appointments; open requisitions should start surfacing), US state digital services, Canadian federal digital, and NGO / foundation AI enablement roles.
- **Monitor R20 agentic-architecture framing** — if it continues to rise past 0.40 and begins carrying architectural-depth language (control planes, context layers, retrieval gateways) rather than commissioning-side language, the deferral to `agentic-systems-architect` may need re-framing.
- **Monitor R17 vendor management** — Cengage-style explicit approved-vendor-list ownership was a clear directional signal this cycle; if 4+ postings carry the same framing next cycle, extend [mod-111](lessons/mod-111-ai-coe-operations-vendor-management-and-cross-functional-leadership/README.md) with a dedicated exercise rather than leaving it in the general vendor-vetting rubric.
- **Monitor R21 M&A / enterprise-scale transformation** — rose from 0.12 to 0.20; UHG / J&J are driving this with "People reimagination" and "Hire-to-Retire" framings. If the theme continues to rise, weight carefully whether enablement-side scope or `chief-ai-officer`-side scope is actually being asked for.
- **Backfill compensation bands** for the 24 postings with no published band this cycle.
