# Strategic Discovery Map (Module 1)

## Responses
- **Write one feature from the map that, if an engineer asked “why is this a priority for our 12-week roadmap?”, you honestly could not give a strategic answer for.:** Very minimal context. Simply outputs a number of different components with limited knowledge of the details or goals. Logging: how people record intake.
Goals: how daily targets get set and adjusted.
Reminders: how the app prompts people without annoying them.
Insights: how it shows progress over time.
Health sync: how it connects to the rest of a person’s health data.
Profile: the personal details that shape the experience.
- **Write one feature that looks “correct” for the app but has zero strategic weight, you have no idea if it helps the company make money or whether a single user actually asked for it.:** User needs (purple) come down to one job: make hydration effortless. People want to stay hydrated, log a drink in seconds, get nudges that help rather than nag, and see that their effort is paying off.

Features (teal) map directly to those needs: one-tap logging for the most common sizes, smart reminders, trends and streaks for motivation, and health app sync so the data lives where people already track things. Together, these are a sensible MVP.

Potential problems (coral) are where most products in this category fail:

Notification fatigue: too many reminders get muted or lead to uninstalls.
Early drop-off: logging feels like a chore after the first couple of weeks.
Inaccurate sizes: cups and bottles vary, so totals drift from reality.
Generic goals: a flat “8 glasses” ignores body weight, climate, and activity. Over-drinking is also a real health risk, so the goal logic needs care.

The biggest product risk is the gap between the first-week novelty and the long-term habit. I’d put retention mechanics (adaptive reminders and light, non-judgmental streaks) ahead of extras like gamification or social features.
- **Compare V3 to your Step 1 baseline. What changed, and is the output objectively better, did the AI get smarter, or did your added PM knowledge (JTBD, effort/impact, retention) force it to be useful?:** PM knowledge added to a more useful product outcome. 
Water-tracking app: discovery sprint mindmap

Center: a mobile water-tracking app for busy adults aged 25 to 40 who know they should drink more but forget.

Strategic tensions are marked [T1 to T5] wherever they come up, and each is expanded at the end.

1. Core jobs-to-be-done
Remind me at a moment I can act on it, not at an arbitrary clock time. The real job is a well-timed interruption.
Let me log a drink in under two seconds, mid-meeting, without opening the app and thinking.
Tell me whether I’m on track without doing math. “You’re behind for 2pm” is more useful than cumulative ounces against a generic target.
Help the behavior become automatic, so I eventually stop needing the tool.

The first two jobs are the entry point. Jobs three and four decide whether people stay or leave.

2. Key friction points in existing behavior
Forgetting in flow. Forgetting is a context problem. People drink well on weekends and badly during focused work, so the trigger has to meet them inside their routine.
Manual logging. It has a high cost for a low-reward act, and most apps lose users here within about a week.
A vague goal. A fixed “8 glasses” ignores body size, climate, caffeine and activity, so progress feels meaningless.
Alert fatigue [T1]. People mute the app’s notifications, which kills the one mechanism the app relies on.
3. Feature ideas ranked by effort vs. impact

The numbers are a suggested build order.

Quick wins (low effort, high impact)

Home-screen widget with one-tap logging
Habit-anchored prompts, such as “after coffee” or “after a meeting”
Apple Health and Google Health Connect sync

Big bets (high effort, high impact)
4. Adaptive reminder timing [T1]
5. Personal goal engine using weight, weather and activity
6. Wearable auto-detection of drinking [T2]

Fill-ins (low effort, low impact)

Streaks and badges [T4]
Custom bottle icons
Beverage-type tagging

Money pits (high effort, low impact)

Smart-bottle hardware
Photo-based intake logging
Social leaderboards

The quick wins are your MVP. A widget, one-tap logging and routine-anchored prompts address jobs 1 and 2 directly and can be built and tested in a few weeks. The big bets deserve a spike, not a commitment. Streaks look cheap, but they carry T4 risk. Hardware, photo logging and leaderboards are what a sprint should explicitly kill, since this audience drinks privately and each needs heavy infrastructure for little behavior change.

4. Monetization paths and tradeoffs
Freemium subscription [T3]. This is the cleanest model, but paywall placement is the whole game.
Gating core logging or reminders caps growth.
Gating insights and personalization monetizes only users who already stuck, which is a small group.
Conversion for habit apps is typically low single digits, so you need a large top of funnel.
B2B (employer wellness, insurers).
Pros: larger contracts and a built-in retention hook through team challenges.
Cons: long sales cycles, a different product (admin dashboards, reporting) and a trust problem, since employees may not want an employer near health data.
Affiliate and bottle partnerships.
Pros: low build cost and no paywall friction.
Cons: small revenue, and recommendations that look like ads erode credibility in a health product.
Ads. Skip it. Revenue per user is low and it conflicts with a trust-based health positioning.

Suggested sequencing: ship free with no paywall to learn retention. Add premium personalization once you have a cohort that has stuck for 30 or more days. Treat B2B as a separate hypothesis to test later.

5. Retention risks and how to address them
Novelty decay. The app is exciting for two weeks, then invisible.
Fix: make the widget, watch and lock screen the primary surface so the app doesn’t need to be opened, and vary content with weekly summaries.
Streak guilt [T4]. A missed day breaks the streak and the user quits.
Fix: use forgiving mechanics such as weekly goals, “freeze days” and a rolling average instead of an all-or-nothing chain.
Plateau, or “win equals churn” [T5]. Once the habit forms, the app adds nothing.
Fix: move to adaptive goals (heat waves, workouts, illness) and occasional check-ins instead of constant prompts.
Accuracy drift. Manual logs get sloppy and the data loses meaning.
Fix: use bottle presets and “good enough” logging, and don’t punish approximation.
Safety. Aggressive goals encourage overhydration.
Fix: cap recommendations and apply medical guardrails, especially for adaptive goals.
Strategic tensions to debate

T1: Reminder frequency vs. alert fatigue. More nudges drive more logs in the short term and more muted notifications in the long term.

Experiment: test adaptive reminders against a fixed schedule and a low-frequency baseline. Measure 30-day notification opt-out as well as logs.

T2: Passive tracking vs. active habit formation. Auto-detection removes friction, but a user who never interacts never forms the habit and never sees a monetization surface.

Question: is the product a tracker or a habit coach?

T3: Paywall placement. Anything that helps users succeed is tempting to gate, and gating it risks the retention that makes premium worth selling.

Metric: look at conversion among retained users, not among installs.

T4: Gamification vs. guilt. Streaks are among the strongest retention levers in consumer apps, and also among the most common reasons people quit after a miss. This audience is busy and travels, so misses are guaranteed.

T5: Success equals churn. If the habit sticks, users stop needing the app.

Question: does success mean long-term engagement or successful graduation, and does the business model survive the second? This shapes pricing (annual plans or one-off purchases) and whether B2B is the more natural fit.
- **Key takeaway: how does this prove the PM’s role is to think while the AI’s role is to execute?:** The output is only as good as in the input. The more contexts, goals and outcomes provided, the higher level of details it can produce to help align with strategic initiative.
