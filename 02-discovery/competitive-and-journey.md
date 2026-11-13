# Competitive Analysis & Journey Map (Module 2)

## Responses
- **Role, who are you solving for? (the specific user segment or profile):** Role: A fleet dispatcher at a mid-size third-party logistics provider (3PL) who assigns and reassigns routes and monitors delivery status across a team of drivers. Sources: UXR-02 and UXR-09.
- **Goal, what is this user ultimately trying to achieve?:** Goal: Keep every driver on the right route and know the true status of every stop in real time, without chasing anyone.
- **Friction, the main barrier (moment of misery) stopping them from succeeding:** Friction: Reassignments take 8–15 minutes to reach drivers, with no push notification (BUG-2044). Delivered stops show “in progress” for 20–60 minutes (BUG-2072). The dispatcher “can’t trust the board,” so they run operations by hand through a WhatsApp group kept “as the real system.” That’s the manual overhead your hook describes: paying for a platform and then rebuilding it in a chat app.
- **External tools, the outside platforms or tools the user is forced to use:** Workaround	Source
WhatsApp group kept “as the real system” for route changes and coordination	UXR-02
Text messages from drivers to confirm deliveries, instead of using “Mark delivered”	UXR-01, BUG-2055
Phone calls to the office, where someone reads stop lists aloud off a screen after a crash	UXR-03, BUG-2031
Driver-side backups (screenshots and paper manifests) that the dispatcher can’t see or update	UXR-06, UXR-12
- **The process, the 3 to 5 manual steps the user takes to get the job done:** The process: the dispatcher’s manual loop

Steps 1, 3 and 4 are directly in the research. Steps 2 and 5 are reasonable inferences from it, marked so you can decide whether to keep them.

Reassign the route in RouteLogic. The change takes 8–15 minutes to reach the driver, with no push notification (BUG-2044).
Repeat the change in the WhatsApp group so the driver sees it in time. (Inferred: UXR-02 says WhatsApp is “the real system” and that drivers otherwise “drive the wrong way.”)
Collect delivery confirmations by text and in WhatsApp. The dashboard shows completed stops as “in progress” for 20–60 minutes (BUG-2072, UXR-09), and drivers text instead of using the app (UXR-01).
Handle crash-recovery calls by reading a driver’s remaining stops aloud over the phone, about 20 minutes per incident (UXR-03).
Reconcile the board against the chat to work out which status is true. (Inferred from “I can’t trust the board,” UXR-09.)
- **Core frustration, the exact moment the process feels most “broken”:** Why this workaround is inefficient
Every action is done twice. Each reassignment and status update happens once in RouteLogic and again in WhatsApp or by phone. The platform adds work rather than removing it.
It doesn’t scale. A chat thread has no structure, search or audit trail, so as the fleet grows, messages get missed and the dispatcher becomes the bottleneck.
Errors still happen. Drivers act on stale routes before the message lands (UXR-02), so the hack reduces wrong-way driving but doesn’t eliminate it.
The dispatcher’s time goes to relaying information, not managing exceptions. One crash call alone costs 20 minutes.
The two systems drift apart. Neither the board nor the chat is complete, so the dispatcher holds the real state of the fleet in their head.
- **The evidence, a specific quote or behavior from the research that proves this:** How the hack drives the business crisis
RouteLogic is reduced to a backup. When WhatsApp is “the real system,” the platform becomes shelfware for the people meant to use it daily. That’s the adoption decline the regional manager links to renewal risk (UXR-10).
The customer pays for a tool that costs them time. This is the core of your hook: the dispatcher spends more time working around RouteLogic than the platform saves, which turns renewal from a default into a question.
The reporting, the reason they bought it, loses credibility. (Inference.) UXR-10 says admin reporting is “why we bought it,” but if delivery status lags 20–60 minutes and confirmations happen in texts, that reporting is built on incomplete or stale data. The platform’s one recognized strength gets weaker.
The leaner competitor becomes attractive. A team already running on WhatsApp has low switching costs, and UXR-04 shows at least one enterprise account is “evaluating a leaner competitor that just does routing well.”
The result is churn and stalled acquisition, which feeds the 10%+ YoY decline in your hook. That figure is your estimate, not a number from the research.
- **Your journey map, a shareable link, or the map file you committed (e.g. journey-map.html):** https://github.com/gguenther-medallia/pm-final-project/blob/main/02-discovery/journey-map.md
