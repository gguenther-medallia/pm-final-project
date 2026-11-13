# Future-State Journey Map: The Dispatcher on Velocity (Module 2)

**Persona:** A fleet dispatcher at a mid-size third-party logistics provider (3PL) who assigns and reassigns routes and monitors delivery status across a team of drivers. (UXR-02, UXR-09)

**Goal:** Keep every driver on the right route and know the true status of every stop in real time, without chasing anyone.

**Strategy:** Reclaim operational simplicity by stripping away legacy noise, so the tool is the fastest way to do everyday work.

## Timeline

```
 SHIFT START ─────────────── MID-ROUTE ─────────────── LIVE OPS ─────────────── SHIFT END

 ┌────────────────┐    ┌────────────────┐    ┌────────────────┐    ┌────────────────┐
 │ 1. DISPATCH    │───▶│ 2. REROUTE     │───▶│ 3. MONITOR     │───▶│ 4. RESOLVE     │
 │ Lean home      │    │ Instant push   │    │ Live board     │    │ Self-recovery  │
 │ screen         │    │ to driver      │    │ you can trust  │    │ & close-out    │
 └────────────────┘    └────────────────┘    └────────────────┘    └────────────────┘

 FEELS:    Focused              Confident             Trusting              In control
 REPLACES: Menu hunting         WhatsApp relay        Text check-ins        Phone read-outs
 FIXES:    BUG-2079             BUG-2044              BUG-2072              BUG-2031 · UXR-03
```

## The 4 Stages

**1. Morning Dispatch**
- **User Action:** Opens a lean home screen with core actions → assigns routes in seconds.
- **Internal State:** Sees only what matters → feels focused instead of hunting through menus.
- **Pain Point Addressed:** Removes buried core actions (BUG-2079) → no more menus inside menus.

**2. Live Reassignment**
- **User Action:** Reassigns a route once in RouteLogic → driver gets an instant push notification.
- **Internal State:** Trusts the change landed → no urge to repeat it in WhatsApp.
- **Pain Point Addressed:** Fixes 8–15 minute propagation (BUG-2044) → drivers stop acting on stale routes.

**3. Real-Time Monitoring**
- **User Action:** Watches the board update as drivers tap "delivered" → no texts to chase.
- **Internal State:** Believes the board → stops reconciling the dashboard against chat threads.
- **Pain Point Addressed:** Closes the 20–60 minute status lag (BUG-2072) → "in progress" means in progress.

**4. Exception Handling & Close-Out**
- **User Action:** Handles only flagged exceptions → crashed routes restore automatically, with no phone call.
- **Internal State:** Feels in control → manages the fleet, not the message relay.
- **Pain Point Addressed:** Ends 20-minute crash read-outs (BUG-2031, UXR-03) → the WhatsApp group becomes optional.

## 3 Competitive Advantages Over the Manual Workaround

1. **Single source of truth:** one entry updates driver and board → ends double work across RouteLogic and WhatsApp.
2. **Scales with the fleet:** structured, searchable and auditable → no missed messages as teams grow.
3. **Trustworthy data:** real-time status makes the reporting customers bought accurate → protects renewal (UXR-10).
