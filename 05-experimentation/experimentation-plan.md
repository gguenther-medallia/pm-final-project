# A/B Experiment Brief, RouteLogic (B2B)

## Parameters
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
| Traffic split | 50 / 50 |
| Test duration | 8 weeks (≥2 weekly cycles; matches the M3 decision window) |
| Significance threshold | p < 0.05 (95%), no deviation |

## Control vs. Variant
- **Control (A):** Today's compliance form, unchanged. Coordinators re-key vehicle, driver, route and shift details RouteLogic already holds, review every check line by line, and move between screens to submit. The result (M3 Snapshot 2): compliance takes 14.6 min vs. a 3-min benchmark, only 48% of coordinators complete it, and just 31% reach shift handoff. Coordinator Compliance CSAT is 2.2/5. The abandoned work moves off-platform: WhatsApp kept "as the real system" (UXR-02), texts and paper manifests (UXR-12), and a board coordinators "can't trust" (UXR-09).
- **Variant (B):** Screen 1, Compliance due: a "X of Y complete" counter, and one row per vehicle with Due/Done status and a "Start check" button.
Screen 2, One-screen checklist: vehicle, driver, route, date and shift pre-filled from RouteLogic data; every check defaults to Pass with a one-tap Fail toggle; a live pass/fail counter; and a "Confirm 8 checks & submit" button. Submit is disabled with the reason shown inline when a field shows "Needs input."
Screen 3, Saved: record ID, timestamp, pass/fail counts, and the record in today's format.
Rules: pre-fill only where source data exists (no guessing), Fail and undo in one tap, one-tap submit with confirmation within 2 s, and an unchanged record schema.
- **Held constant (isolation check):** Identical in both arms:

Rest of the app: same app version; route assignment, the Live Dispatch Board and the Route Optimizer; the shift handoff and daily report steps; and onboarding and in-app help.
Compliance: the same compliance check items and the same record schema, so manager reports read both arms the same way.
B6 Driver Alerts: released to both arms at the same time; B1x is a research spike with no user-facing change.

Randomized by account, so no team sees both versions. Pilot accounts get no extra training or CS outreach in either arm.

## Hypothesis
> I believe that B1a One-Click Compliance Checklist v1: one pre-filled screen per vehicle, checks default to Pass, tap only failures, one-tap submit (control: today's form) for Fleet dispatcher (coordinator) at a mid-size 3PL who abandons the 14.6-min compliance step after route assignment will result in Coordinators complete compliance inside RouteLogic instead of abandoning it after route assignment, as measured by a +5 pts (48% → 53%) change in Compliance-step completion rate among coordinators within 8 weeks (≥2 weekly cycles; matches the M3 decision window). We will protect Manager Compliance CSAT (today 3.9) throughout the test.

## Shipping criteria
> We will **ship** if Compliance-step completion rate among coordinators improves by ≥ +5 pts (48% → 53%) at p < 0.05 (95%), no deviation and Manager Compliance CSAT (today 3.9) does not reach Must not drop below 3.9; stop the test below 3.7 after 8 weeks (≥2 weekly cycles; matches the M3 decision window).
> We will **iterate** if direction is positive but lift is below the MDE.
> We will **kill** if the primary metric shows no improvement or moves negatively.
> The read date is fixed at the end of 8 weeks (≥2 weekly cycles; matches the M3 decision window), no results reviewed before this date.
