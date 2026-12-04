# Experimentation Plan (Module 5)

## Get your documents ready
- **From M3, your hypothesis sentence:** Based on interviews showing coordinators run operations in WhatsApp and "can't find" the 5% of the product they need (UXR-02, UXR-04), and data showing compliance checks take 14.6 min vs. a 3-min benchmark with only 48% of coordinators completing them, I believe that streamlining compliance logging for fleet coordinators will result in them completing their full daily workflow inside RouteLogic, as measured by a 35% increase in compliance-step completion (48% → 65%). I will protect Core Dispatch CSAT (≥4.0) and Manager Compliance CSAT (≥3.9) and will make a go/no-go decision after an 8-week pilot.
- **From M3, your primary success metric & guardrail metric:** Primary: compliance-step completion rate among coordinators, from 48% to 65%, with average compliance time from 14.6 to ≤6 min.
Guardrails: Coordinator and Driver Core Dispatch CSAT stays ≥4.0, and Manager Compliance CSAT stays ≥3.9. Simplifying compliance must not break what works or reduce the data managers rely on.
- **From M4, the feature you scoped in your PRD this is what you're testing:** B1a One-Click Compliance Checklist (v1): a single screen with every compliance check for a vehicle, pre-filled with vehicle, driver, route, date and shift from data RouteLogic already holds. Checks default to "pass," the coordinator taps only the failures (confirm by exception), and one tap submits a record in the same format managers already use.

## Define your experiment parameters
- **Feature under test pull from your M4 PRD:** B1a One-Click Compliance Checklist (v1): one screen per vehicle, pre-filled with vehicle, driver, route, date and shift. Every check defaults to Pass, the coordinator taps only failures, and one tap submits a record in today's format. Submit is blocked inline when a field needs input. Control: today's compliance form.
- **Persona pull your M2 persona:** A fleet dispatcher (coordinator) at a mid-size 3PL who assigns routes and monitors delivery status (UXR-02, UXR-09). Today they finish route assignment, then abandon the 14.6-minute compliance step.
- **Expected outcome the behaviour change you expect, from your M3 hypothesis:** Coordinators complete the compliance step inside RouteLogic instead of abandoning it after route assignment, and more of them continue on to shift handoff.
- **Primary success metric the one number that defines success, from M3:** Compliance-step completion rate: % of coordinators who start their daily workflow and submit the compliance step.
- **Baseline rate today's rate of your primary metric, from your M3 data:** 48% (Snapshot 2, Coordinator Daily Dispatch Workflow).
- **Guardrail metric & boundary what must not break, and how far it can move before you investigate:** Manager Compliance CSAT ≥3.9 (today 3.9): investigate if it drops below 3.9, and stop if it drops below 3.7. Core Dispatch CSAT ≥4.0 for coordinators (today 4.1) and drivers (today 4.3): investigate below 4.0.
- **Minimum Detectable Effect (MDE) the smallest improvement worth shipping, your floor:** +5 percentage points (48% → 53%). This is the floor in my Module 3 decision window ("kill if completion improves by less than 5 points"). Anything smaller isn't worth rolling out. The 65% target is the goal, not the MDE.
- **Sample size per arm use the calculator in the builder, baseline + MDE:** 1,569 coordinators per arm (baseline 48%, MDE 5 percentage points, 80% power, 5% significance), from the builder's calculator.
- **Traffic split & test duration 50/50 standard · cover ≥ 2 weekly cycles:** 50/50, randomized by account so coordinators on the same team see the same version. Run for 8 weeks, matching my Module 3 decision window and covering more than 2 weekly cycles, including week-start and week-end compliance peaks.
- **Significance threshold p < 0.05 is standard, explain any deviation:** p < 0.05, no deviation. Compliance is a regulated workflow, so a false positive (rolling out a form that doesn't actually help) is costly; there's no reason to loosen the threshold.

## Define your control and variant
- **Control (A) the current experience, reference your M2 moment of misery and M3 funnel/workflow data:** Today's compliance form, unchanged. Coordinators re-key vehicle, driver, route and shift details RouteLogic already holds, review every check line by line, and move between screens to submit. The result (M3 Snapshot 2): compliance takes 14.6 min vs. a 3-min benchmark, only 48% of coordinators complete it, and just 31% reach shift handoff; Coordinator Compliance CSAT is 2.2/5. The abandoned work moves off-platform: WhatsApp kept "as the real system" (UXR-02), texts and paper manifests (UXR-12), and a board coordinators "can't trust" (UXR-09).
- **Variant (B) your single change, copy the relevant screens & functional requirements from your M4 PRD:** B1a One-Click Compliance Checklist (v1), from the M4 PRD:
  - **Screen 1, Compliance due:** an "X of Y complete" counter, and one row per vehicle with Due/Done status and a "Start check" button.
  - **Screen 2, One-screen checklist:** vehicle, driver, route, date and shift pre-filled from RouteLogic data; every check defaults to Pass with a one-tap Fail toggle; a live pass/fail counter; and a "Confirm 8 checks & submit" button. Submit is disabled with the reason shown inline when a field shows "Needs input."
  - **Screen 3, Saved:** record ID, timestamp, pass/fail counts, and the record in today's format.
  - **Rules:** pre-fill only where source data exists (no guessing), Fail and undo in one tap, one-tap submit with confirmation within 2 s, and an unchanged record schema.
- **Isolation check, what has NOT changed? list everything identical between arms (app version, recommendation engine, notifications, onboarding). If something changed inadvertently, your test is compromised.:** Identical in both arms:
  - **Rest of the app:** same app version; route assignment, the Live Dispatch Board and the Route Optimizer; the shift handoff and daily report steps; and onboarding and in-app help.
  - **Compliance:** the same compliance check items and the same record schema.
  - **B6 Driver Alerts:** released to both arms at the same time; the B1x spike has no user-facing change.
  - Randomized by account, so no team sees both versions. No extra training or CS outreach in either arm.

## Formalize your hypothesis & shipping criteria
- **Your hypothesis (filled in):** I believe that the B1a One-Click Compliance Checklist (v1) for fleet coordinators at mid-size 3PLs will result in coordinators completing the compliance step inside RouteLogic instead of abandoning it after route assignment, as measured by a +5-point (48% → 53%) change in compliance-step completion rate within 8 weeks. We will protect Manager Compliance CSAT (≥3.9) and Core Dispatch CSAT (≥4.0) throughout the test.
- **Your shipping criteria (filled in):** We will SHIP if compliance-step completion improves by ≥ +5 points (48% → 53%) at p < 0.05, and Manager Compliance CSAT does not fall below 3.9 (and Core Dispatch CSAT stays ≥4.0) after 8 weeks.
We will ITERATE if the direction is positive but the lift is below +5 points.
We will KILL if completion shows no improvement or moves negatively.
The read date is fixed at the end of 8 weeks; no primary-metric results are reviewed before this date. Guardrails are monitored weekly, and the test stops early only if Manager Compliance CSAT falls below 3.7.
- **Hardest parameter to define, and did it change your hypothesis? quick debrief:** The MDE. My Module 3 hypothesis aimed for 48% → 65%, but that's the goal, not the smallest lift worth shipping. Setting the MDE at +5 points (the floor from my M3 decision window) changed the hypothesis from "hit 65%" to "detect at least a 5-point lift." It also showed the cost: detecting 5 points takes about 1,569 coordinators per arm, which may be more than a pilot has. If the pilot is smaller, I'd raise the MDE to +10 points (about 390 per arm) and accept that only a large effect will show up.

## A/B Experiment Brief, RouteLogic (B2B) (builder export)

### Parameters
| Parameter | Decision |
|---|---|
| Feature under test | B1a One-Click Compliance Checklist v1: one pre-filled screen per vehicle, checks default to Pass, tap only failures, one-tap submit (control: today's form) |
| Persona | Fleet dispatcher (coordinator) at a mid-size 3PL who abandons the 14.6-min compliance step after route assignment |
| Expected outcome | Coordinators complete compliance inside RouteLogic instead of abandoning it after route assignment |
| Primary success metric | Compliance-step completion rate among coordinators |
| Baseline rate | 48% of coordinators complete the compliance step today |
| Guardrail metric | Manager Compliance CSAT (today 3.9) |
| Guardrail boundary | Must not drop below 3.9; stop the test below 3.7 |
| Second guardrail | Core Dispatch CSAT, coordinators and drivers, must stay ≥4.0 |
| Minimum Detectable Effect | +5 pts (48% → 53%) |
| Sample size per arm | 1,569 |
| Traffic split | 50 / 50, randomized by account |
| Test duration | 8 weeks (≥2 weekly cycles; matches the M3 decision window) |
| Significance threshold | p < 0.05 (95%), no deviation |

### Control vs. Variant
- **Control (A):** Today's compliance form, unchanged. Coordinators re-key vehicle, driver, route and shift details RouteLogic already holds, review every check line by line, and move between screens to submit. The result (M3 Snapshot 2): compliance takes 14.6 min vs. a 3-min benchmark, only 48% of coordinators complete it, and just 31% reach shift handoff. Coordinator Compliance CSAT is 2.2/5. The abandoned work moves off-platform: WhatsApp kept "as the real system" (UXR-02), texts and paper manifests (UXR-12), and a board coordinators "can't trust" (UXR-09).
- **Variant (B):**
  - **Screen 1, Compliance due:** a "X of Y complete" counter, and one row per vehicle with Due/Done status and a "Start check" button.
  - **Screen 2, One-screen checklist:** vehicle, driver, route, date and shift pre-filled from RouteLogic data; every check defaults to Pass with a one-tap Fail toggle; a live pass/fail counter; and a "Confirm 8 checks & submit" button. Submit is disabled with the reason shown inline when a field shows "Needs input."
  - **Screen 3, Saved:** record ID, timestamp, pass/fail counts, and the record in today's format.
  - **Rules:** pre-fill only where source data exists (no guessing), Fail and undo in one tap, one-tap submit with confirmation within 2 s, and an unchanged record schema.
- **Held constant (isolation check):** Identical in both arms:
  - **Rest of the app:** same app version; route assignment, the Live Dispatch Board and the Route Optimizer; the shift handoff and daily report steps; and onboarding and in-app help.
  - **Compliance:** the same compliance check items and the same record schema, so manager reports read both arms the same way.
  - **B6 Driver Alerts:** released to both arms at the same time; B1x is a research spike with no user-facing change.
  - Randomized by account, so no team sees both versions. Pilot accounts get no extra training or CS outreach in either arm.

### Hypothesis
> I believe that the B1a One-Click Compliance Checklist (v1) for fleet coordinators at mid-size 3PLs will result in coordinators completing the compliance step inside RouteLogic instead of abandoning it after route assignment, as measured by a +5-point (48% → 53%) change in compliance-step completion rate within 8 weeks. We will protect Manager Compliance CSAT (≥3.9) and Core Dispatch CSAT (≥4.0) throughout the test.

### Shipping criteria
> We will **ship** if compliance-step completion improves by ≥ +5 points (48% → 53%) at p < 0.05, and Manager Compliance CSAT does not fall below 3.9 (and Core Dispatch CSAT stays ≥4.0) after 8 weeks.
> We will **iterate** if the direction is positive but the lift is below +5 points.
> We will **kill** if completion shows no improvement or moves negatively.
> The read date is fixed at the end of 8 weeks; no primary-metric results are reviewed before this date. Guardrails are monitored weekly, and the test stops early only if Manager Compliance CSAT falls below 3.7.
