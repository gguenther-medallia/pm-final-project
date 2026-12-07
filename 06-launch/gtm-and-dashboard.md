# GTM Launch Plan, RouteLogic (B2B)

| Field | Value |
|---|---|
| Feature | B1a One-Click Compliance Checklist |
| Goal | Engagement |
| Launch tier | M, Targeted |

## Goal & Audience
- **Goal:** Engagement. This feature isn't new value for new buyers. It fixes a step existing customers already pay for and abandon: only 48% of coordinators complete compliance, at 14.6 min vs. a 3-min benchmark, and Coordinator NPS has fallen from +18 to −12. The launch succeeds only if coordinators actually use the new checklist and finish their workflow inside RouteLogic, so deepening adoption among current users is the goal. Renewal and churn are downstream outcomes of that.
- **Target audience:**
  - **Primary:** fleet coordinators (dispatchers) at mid-size 3PL accounts who complete route assignment but abandon the compliance step. That's the 52% who don't finish it today, concentrated in accounts where complexity is a churn risk (4 of 5 churned accounts cite it).
  - **Secondary:** operations managers at those accounts. They own the renewal decision and rely on compliance records, so they need to see completion rise without losing report data (Manager Compliance CSAT ≥3.9).

## Launch Tier
- **M, Targeted.** Reach is narrow and known: existing coordinators at mid-size 3PL accounts, reachable in the product and through their account teams. Revenue impact is indirect but serious, since complexity is cited by 4 of 5 churned accounts and Coordinator NPS has fallen from +18 to −12. Saying nothing risks variant coordinators not noticing the new checklist and continuing to abandon compliance out of habit, which would under-read the test. A larger launch would reach control accounts during the 8-week A/B test and break isolation. Targeted in-product comms to variant accounts now; step up to L (manager and customer-wide comms) only after the ship decision.

## Channels
1. **Owned: In-app announcement at the point of need.** A banner on the route-assignment screen ("Compliance now takes about a minute, all checks pre-filled") that opens the new Compliance due screen, plus a one-time 3-step tooltip on first use. It reaches coordinators exactly where 52% abandon today. Variant accounts only.
2. **Owned: Customer success briefing for ops managers at variant accounts.** A short call or note from the account team showing that records keep today's format and that completion is being tracked. It protects the Manager Compliance CSAT ≥3.9 guardrail and keeps the renewal decision-maker informed.
3. **Owned: Email to coordinators at variant accounts on launch day.** Includes a 30-second walkthrough GIF of tapping only failures and submitting. It catches coordinators who skip in-app banners and reinforces the habit change.

## Enablement & Assets
- **Support:** briefed before launch on the "Needs input" message (submit blocked when a driver isn't assigned), the 15-second spot-check flag, and how to tell which arm an account is in.
- **Customer success:** a talk track for ops managers (same record format, completion tracking, no report changes) and the list of variant accounts, so they don't mention the feature to control accounts.
- **Assets:** in-app banner and 3-step tooltip copy, the launch email with a 30-second walkthrough GIF, a one-page manager FAQ, and help-center article updates. All are released to variant accounts only until the 8-week read.
- **Sales:** no enablement until the ship decision, so the feature isn't promised before it's proven.

## Ownership, Budget & Timeline
**Ownership & budget**
- **PM (me):** owns the launch plan, the A/B test setup and account randomization, and the 8-week read and ship decision.
- **Engineering lead:** owns building B1a for pilot accounts by week 4, the feature flag that splits variant and control accounts, and the logging for compliance completion and time-on-step.
- **Product designer:** owns the in-app banner, the 3-step tooltip and the 30-second walkthrough GIF.
- **Customer success lead:** owns the ops-manager briefings at variant accounts and keeps the variant list confidential from control accounts.
- **Support lead:** owns briefing the team on "Needs input" and the spot-check flag, plus the help-center updates.
- **Data analyst:** owns the weekly guardrail monitoring (Manager Compliance CSAT, Core Dispatch CSAT) and the final read.
- **Budget:** no paid spend; everything uses owned channels and existing team time.
- **Gap:** measuring the primary metric needs time-on-step tracking, which the MoSCoW lists as a Should, not a Must. It must ship with B1a or the test can't be read.

**Timeline**
- **Phase 1, beta (weeks 1–4):**
  - Week 2: B6 Driver Alerts ships to all accounts in both arms.
  - Week 3: the B1x spike memo finalizes the pre-fill fields.
  - Weeks 3–4: internal walkthrough with Support and CS; banner, tooltip, email and FAQ finalized; variant and control accounts randomized.
- **Phase 2, launch moment (week 4):** B1a goes live for variant accounts; in-app banner and tooltip on; launch email to variant coordinators; CS briefs variant ops managers.
- **Phase 3, post-launch (weeks 4–12):**
  - Weekly guardrail checks, stopping if Manager Compliance CSAT falls below 3.7.
  - No primary-metric peeking.
  - Week 12: 8-week read, then ship, iterate or kill.
  - If ship: roll out to all accounts, step up to L-tier comms (customer-wide email, a manager webinar, a pilot case study) and enable Sales.

## Success Metrics
- **Metrics:**
  1. **Compliance-step completion rate (primary):** 48% today; ship floor +5 points (53%); goal 65%.
  2. **Adoption:** % of variant coordinators who complete at least one check with the new checklist in their first 2 weeks. Target: ≥80%.
  3. **Median compliance time:** from 14.6 min to ≤6 min, which needs the time-on-step tracking flagged under Ownership & budget.
- **Bad signal to watch for:** High adoption but flat completion: coordinators open the new checklist and still abandon it, which means speed wasn't the barrier. Also watch for a high spot-check flag rate, meaning all-pass submissions under 15 s, which points to rubber-stamping.
- **Likely post-launch decision:** Double-down if completion reaches ≥53% (p < 0.05) at the week-12 read with Manager Compliance CSAT ≥3.9: roll out to all accounts, move to L-tier comms, and start the B1 full rollout. Iterate if the lift is positive but under 5 points. Pivot if adoption is high but completion is flat.

## Success dashboard

| KPI | Baseline | Target | Measurement window |
|---|---|---|---|
| Compliance-step completion rate (coordinators) | 48% | ≥53% to ship (goal 65%) | 8 weeks (weeks 4–12), read at week 12 |
| Variant coordinator adoption (≥1 check with new checklist) | 0% (new feature) | ≥80% | First 2 weeks after launch |
| Median compliance time | 14.6 min | ≤6 min | 8 weeks, weekly trend |
| Manager Compliance CSAT (guardrail) | 3.9 | ≥3.9; stop below 3.7 | Weekly through week 12 |
