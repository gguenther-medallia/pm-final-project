# Roadmap, PRD & Prototype (Module 4)

## Your strategic anchors
- **Persona (M2), who are you solving for?:** A fleet dispatcher at a mid-size third-party logistics provider (3PL) who assigns and reassigns routes and monitors delivery status across a team of drivers. Sources: UXR-02 and UXR-09.
- **Primary success metric (M3), your leading indicator:** Compliance-step completion rate among coordinators, from 48% to 65%, with average compliance time from 14.6 to ≤6 min.
- **Moment of misery (M2), the specific friction blocking the goal:** Reassignments take 8–15 minutes to reach drivers, with no push notification (BUG-2044). Delivered stops show “in progress” for 20–60 minutes (BUG-2072). The dispatcher “can’t trust the board,” so they run operations by hand through a WhatsApp group kept “as the real system.” Customers pay for a platform and then rebuild it in a chat app.
- **Guardrail metric (M3), what must not drop or break:** Coordinator and Driver Core Dispatch CSAT stays ≥4.0, and Manager Compliance CSAT stays ≥3.9. Simplifying compliance must not break what works or reduce the data managers rely on.

## Scan the backlog & set a human baseline
- **My instinctive highest-impact picks before Claude (2 to 3 feature IDs + why they move my M3 metric):** One-Click Compliance Checklist, Step Progress Indicator, Compliance Audit Trail Export - these all focus on the improvement of the compliance step completion rate, streamlines the process and makes the work straightforward.

## Override with your evidence
- **Where did you override Claude? (feature + old vs. new score or lane + why):** B4 Mobile-First Dashboard: Cut → Later. My M2 journey map's first stage was a lean home screen for core actions (BUG-2079), so cutting it contradicted my own research. I kept it out of Now because a full mobile rebuild risks the Core Dispatch CSAT guardrail (4.1), but scoped it as a later "lean home screen" outcome. B6 Driver Alert Notifications: Value 5 → 4, because its link to compliance completion is indirect, not proven. B2 Smart Daily Report Auto-Fill: Value 4 → 5 and moved ahead of B3 in Next, because Coordinator Reporting CSAT is 1.3, the only Critical coordinator cell.
- **Did Claude over-value a Sales/Eng request your M2 interviews don’t support?:** No. It cut the Sales request (B8 Fleet Analytics Manager View) because managers already rate Reporting 4.5, and it scored the engineering headline feature (B7 AI ETAs, 11% adoption) at Value 2 as an Explore bet. The closest to over-valuing was B6 Driver Alerts, which Claude first scored Value 5: it's well supported by M2 interviews, but its link to my compliance metric is assumed, not proven, so I lowered it to 4.
- **Did it underweight something your M3 cohort/funnel data strongly supports?:** Yes, B2 Smart Daily Report Auto-Fill. Coordinator Reporting CSAT is 1.3, the only Critical coordinator cell, and only 18% file the report (9.7 min vs. a 3-min benchmark). Claude first placed it last in Next at Value 4, behind Shift Handoff, despite stronger quantitative evidence, so I raised it to Value 5 and moved it ahead of B3.

## Check the roadmap before you ship
- **My Now lane: one major project + one quick win, and what each ships:** Major project, B1a One-Click Compliance Checklist v1 (~70% of capacity): ships a pre-filled compliance form for the top recurring checks, auto-populated from route and vehicle data, with one-screen submit. It's live for pilot accounts by week 4, and done when median compliance time is ≤6 min and completion is trending from 48% toward 65%.
Quick win, B6 Driver Alert Notifications (~20%): ships push alerts to drivers on every route reassignment and open compliance flag by week 2, fixing the missing push from BUG-2044.
High-impact Explore bet, B1x Compliance Auto-Fill Spike (~10%, my own addition): ships a findings memo by week 3 classifying every compliance field as auto-fill, pre-fill or manual, which sets how far B1a can cut compliance time.
- **My 70 / 20 / 10 check: mix reported in the file matches what I intend to ship:** Now is 70% Core / 20% Adjacent / 10% Explore, measured by share of team capacity: B1a Core ~70%, B6 Adjacent ~20% (driver push is a new channel), B1x Explore ~10%. It matches my intent: nearly all effort goes into the core compliance fix, plus one quick win and one Explore spike, both tied to the primary metric. By item count the whole backlog is 60 / 30 / 10.
- **What I cut, and the “no” I’m protecting the scope from:** I cut B8 Fleet Analytics Manager View, a Sales request. Managers already rate Reporting 4.5/5 with 86% adoption, and it does nothing for coordinator compliance completion. The "no" protects the pilot from building a dashboard for the buyer while the frontline user, the one churning, waits.
- **My Later backlog: explore bets and requests I’m parking, and where each came from:** B7 AI ETA Display (Explore, from M3 Adoption): learn whether inline placement lifts adoption beyond 11%.
B4 Lean home screen (from M2 Journey): two-tap access to core actions without a dispatch redesign.
B5 Step Progress Indicator (from M3 Funnel): coordinators see their place in the workflow.
B10 Coordinator Training (from CS): new coordinators proficient in week one.
B9 Audit Trail Export (from Legal/CS): regulator-ready audit record in one click.

## Roadmap

_Scenario: RouteLogic Velocity. Persona: fleet dispatcher (coordinator) at a mid-size 3PL. Primary metric: Compliance-step completion 48% → 65%; compliance time 14.6 → ≤6 min. Guardrails: Coordinator and Driver Core Dispatch CSAT ≥4.0; Manager Compliance CSAT ≥3.9._

_Team constraints: One squad (assumed: ~5 engineers, 1 designer, 1 PM; team size was not specified) working within the 8-week pilot window set in the Module 3 decision window._

_Quadrant rule: Value 4–5 = high value; Effort 1–2 = low effort. Interactive version: [`roadmap.html`](roadmap.html)._

### Scoring

| ID | Feature | Value (1–5) | Effort (1–5) | Quadrant | Bucket | Lane | Rationale |
|---|---|---|---|---|---|---|---|
| B1a | One-Click Compliance Checklist (v1) | 5 | 3 | Major Project | 70 Core | Now | Directly attacks the 14.6-min compliance step (5× benchmark) that drives the 48% completion rate. |
| B6 | Driver Alert Notifications | 4 | 2 | Quick Win | 20 Adjacent | Now | Extends RouteLogic to a new channel (driver push). Protects the Core Dispatch guardrail and fixes the M2 moment of misery (no push on reassignment, BUG-2044); its link to compliance completion is indirect, via pushing open compliance flags. |
| B1x | Compliance Auto-Fill Spike (added; not in lab backlog) | 4 | 1 | Quick Win | 10 Explore | Now | Unproven bet tied directly to the primary metric: every field filled automatically removes time from the 14.6-min compliance step. |
| B1 | One-Click Compliance Checklist (full rollout) | 5 | 4 | Major Project | 70 Core | Next | Extends B1a to every check type and every account once the pilot proves the metric moves. |
| B2 | Smart Daily Report Auto-Fill | 5 | 4 | Major Project | 70 Core | Next | Strongest M3 signal after compliance: Coordinator Reporting CSAT is 1.3 (the only Critical coordinator cell), only 18% file the report, 9.7 min vs. 3.0 benchmark. Link to primary metric: the auto-filled report draws on compliance data, so completing the compliance step is what makes the report one click. |
| B3 | Shift Handoff Wizard | 4 | 3 | Major Project | 70 Core | Next | Next drop-off after compliance: only 31% reach handoff, 11.3 min vs. 4.5 benchmark. Link to primary metric: handoff carries open compliance items to the next shift, so incomplete checks get closed rather than abandoned. |
| B5 | Step Progress Indicator | 3 | 1 | Fill-In | 70 Core | Later | Cheap, but showing the steps doesn't make the slow ones faster; a distraction this quarter. |
| B10 | In-App Coordinator Training | 3 | 2 | Fill-In | 70 Core | Later | Real pain (UXR-08), but simplifying the workflow first shrinks what needs training. |
| B9 | Compliance Audit Trail Export | 3 | 2 | Fill-In | 20 Adjacent | Later | Serves managers and auditors, not the coordinator friction; revisit once B1 data is clean. |
| B7 | Contextual AI ETA Display | 2 | 2 | Fill-In | 10 Explore | Later | Unproven bet: the model exists but only 11% of drivers use it; a cheap inline test, not a priority. |
| B4 | Mobile-First Coordinator Dashboard (scoped: lean home screen) | 3 | 2 | Fill-In | 70 Core | Later | Scoped down from a full mobile rebuild to the lean home screen in my M2 journey map (BUG-2079); a full rebuild would risk the Core Dispatch CSAT 4.1 guardrail. |
| B8 | Fleet Analytics Manager View | 2 | 4 | Time Sinker | 20 Adjacent | Cut | Managers already rate Reporting 4.5; this doesn't touch the coordinator metric. |

### Now

_This cycle (8-week pilot): one major project's first shippable version, one quick win, and a timeboxed Explore spike tied to the primary metric. Capacity share shown per item._

- **B1a · One-Click Compliance Checklist (v1)** (Major Project, 70 Core, ~70% of capacity)
  - **Ships:** Pre-filled compliance form for the top recurring checks, auto-populated from route and vehicle data already in RouteLogic; one-screen submit.
  - **Done when:** Live for pilot accounts by week 4; done when pilot median compliance time is ≤6 min and completion is trending toward 65%.
- **B6 · Driver Alert Notifications** (Quick Win, 20 Adjacent, ~20% of capacity)
  - **Ships:** Push notification to the driver on every route reassignment and every open compliance flag.
  - **Done when:** Shipped by week 2; done when drivers receive the alert within 1 min of a reassignment or flag in the pilot.
- **B1x · Compliance Auto-Fill Spike (added; not in lab backlog)** (Quick Win, 10 Explore, ~10% of capacity)
  - **Ships:** A one-page findings memo listing which compliance fields can be auto-filled, with data source and accuracy for each, feeding B1a and the B1 full rollout.
  - **Done when:** Timeboxed to 10% of squad capacity; done by week 3, when every compliance field is classified auto-fill / pre-fill / manual.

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

**Now (by share of team capacity): 70% / 20% / 10%** — B1a Core ~70%, B6 Adjacent ~20%, B1x Explore ~10%.

The mix is measured by capacity, not item count: with three items, an item count can't express 70 / 20 / 10. B6 is bucketed Adjacent because driver push notifications extend RouteLogic to a channel it doesn't use today. B1x is an Explore spike I added (it is not in the lab's B1–B10 backlog); it qualifies for Now because it is high impact (Value 4) and tied directly to the primary metric.

_Note: Now (3 items) is the same size as Next (3 items), so the lab rule that Now is the smallest lane holds by capacity (one 8-week cycle vs. one to two cycles) but not by item count._

_Whole backlog by item count (B1–B10, counting B1 once, excluding the added B1x spike): 60% / 30% / 10% (6 Core, 3 Adjacent, 1 Explore)._

## PRD snippets

_The key elements of your simplified PRD._

_____

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

_[screenshot or link to your prototype]_
