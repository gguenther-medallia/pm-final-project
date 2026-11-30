# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## Roadmap

_Scenario: RouteLogic Velocity. Persona: fleet dispatcher (coordinator) at a mid-size 3PL. Primary metric: Compliance-step completion 48% → 65%; compliance time 14.6 → ≤6 min. Guardrails: Coordinator and Driver Core Dispatch CSAT ≥4.0; Manager Compliance CSAT ≥3.9._

_Team constraints: One squad (assumed: ~5 engineers, 1 designer, 1 PM; team size was not specified) working within the 8-week pilot window set in the Module 3 decision window._

_Quadrant rule: Value 4–5 = high value; Effort 1–2 = low effort. Interactive version: [`roadmap.html`](roadmap.html)._

### Scoring

| ID | Feature | Value (1–5) | Effort (1–5) | Quadrant | Bucket | Lane | Rationale |
|---|---|---|---|---|---|---|---|
| B1a | One-Click Compliance Checklist (v1) | 5 | 3 | Major Project | 70 Core | Now | Directly attacks the 14.6-min compliance step (5× benchmark) that drives the 48% completion rate. |
| B6 | Driver Alert Notifications | 4 | 2 | Quick Win | 70 Core | Now | Protects the Core Dispatch guardrail and fixes the M2 moment of misery (no push on reassignment, BUG-2044); its link to compliance completion is indirect, via pushing open compliance flags. |
| B1 | One-Click Compliance Checklist (full rollout) | 5 | 4 | Major Project | 70 Core | Next | Extends B1a to every check type and every account once the pilot proves the metric moves. |
| B2 | Smart Daily Report Auto-Fill | 5 | 4 | Major Project | 70 Core | Next | Strongest M3 signal after compliance: Coordinator Reporting CSAT is 1.3 (the only Critical coordinator cell), only 18% file the report, 9.7 min vs. 3.0 benchmark. |
| B3 | Shift Handoff Wizard | 4 | 3 | Major Project | 70 Core | Next | Next drop-off after compliance: only 31% reach handoff, 11.3 min vs. 4.5 benchmark. |
| B5 | Step Progress Indicator | 3 | 1 | Fill-In | 70 Core | Later | Cheap, but showing the steps doesn't make the slow ones faster; a distraction this quarter. |
| B10 | In-App Coordinator Training | 3 | 2 | Fill-In | 70 Core | Later | Real pain (UXR-08), but simplifying the workflow first shrinks what needs training. |
| B9 | Compliance Audit Trail Export | 3 | 2 | Fill-In | 20 Adjacent | Later | Serves managers and auditors, not the coordinator friction; revisit once B1 data is clean. |
| B7 | Contextual AI ETA Display | 2 | 2 | Fill-In | 10 Explore | Later | Unproven bet: the model exists but only 11% of drivers use it; a cheap inline test, not a priority. |
| B4 | Mobile-First Coordinator Dashboard (scoped: lean home screen) | 3 | 2 | Fill-In | 70 Core | Later | Scoped down from a full mobile rebuild to the lean home screen in my M2 journey map (BUG-2079); a full rebuild would risk the Core Dispatch CSAT 4.1 guardrail. |
| B8 | Fleet Analytics Manager View | 2 | 4 | Time Sinker | 20 Adjacent | Cut | Managers already rate Reporting 4.5; this doesn't touch the coordinator metric. |

### Now

_This cycle (8-week pilot): one major project's first shippable version plus one quick win that moves the primary metric._

- **B1a · One-Click Compliance Checklist (v1)** (Major Project, 70 Core)
  - **Ships:** Pre-filled compliance form for the top recurring checks, auto-populated from route and vehicle data already in RouteLogic; one-screen submit.
  - **Done when:** Live for pilot accounts by week 4; done when pilot median compliance time is ≤6 min and completion is trending toward 65%.
- **B6 · Driver Alert Notifications** (Quick Win, 70 Core)
  - **Ships:** Push notification to the driver on every route reassignment and every open compliance flag.
  - **Done when:** Shipped by week 2; done when drivers receive the alert within 1 min of a reassignment or flag in the pilot.

### Next

_Next one to two cycles, scoping started._

- **B1 · One-Click Compliance Checklist (full rollout)** (Major Project, 70 Core): All compliance check types, all accounts, plus edge cases the v1 pre-fill skipped.
- **B2 · Smart Daily Report Auto-Fill** (Major Project, 70 Core): Auto-populate the daily report from the day's dispatch and compliance data; one-click review and submit.
- **B3 · Shift Handoff Wizard** (Major Project, 70 Core): Guided handoff that carries open stops and compliance status to the next shift.

### Later

_Explore bets and the rest of the backlog, including Fill-Ins (distractions this quarter)._

- **B5 · Step Progress Indicator** (Fill-In, 70 Core): Coordinators can see how far through the daily workflow they are, reducing silent abandonment. _Requested by: M3 Funnel._
- **B10 · In-App Coordinator Training** (Fill-In, 70 Core): New coordinators become proficient in their first week without shadowing. _Requested by: CS._
- **B9 · Compliance Audit Trail Export** (Fill-In, 20 Adjacent): Managers produce a regulator-ready audit record in one click. _Requested by: Legal/CS._
- **B7 · Contextual AI ETA Display** (Fill-In, 10 Explore): Learn whether inline placement lifts AI ETA adoption beyond 11%. _Requested by: M3 Adoption._
- **B4 · Mobile-First Coordinator Dashboard (scoped: lean home screen)** (Fill-In, 70 Core): Coordinators reach Start Route, compliance and handoff from one lean home screen in two taps, without a redesign of core dispatch. _Requested by: M2 Journey._

### Cut List

| ID | Feature | Reason |
|---|---|---|
| B8 | Fleet Analytics Manager View | Managers already rate Reporting 4.5/5 and adoption is 86%; high effort that does nothing for coordinator compliance completion. |

### Now lane mix (70 / 20 / 10)

**Now: 100% / 0% / 0%** (2 Core, 0 Adjacent, 0 Explore). Both Now items improve the existing core workflow, which is deliberate: the crisis is coordinators abandoning the core product, so this cycle spends everything on it. No Explore item scored Value 4–5, so none qualifies for the second Now slot. B6 is the quick win; its effect on compliance completion is indirect and will be checked in the pilot.

_Whole backlog (B1–B10, counting B1 once): 70% / 20% / 10% (7 Core, 2 Adjacent, 1 Explore)._

## PRD snippets

_The key elements of your simplified PRD._

_____

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

_[screenshot or link to your prototype]_
