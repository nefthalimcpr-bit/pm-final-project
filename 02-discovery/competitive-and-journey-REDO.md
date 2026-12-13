# Competitive Analysis & Journey Map

> **Module 2 · Lab 2 — ★ Deliverable 2.** Repo file `02-discovery/competitive-and-journey.md` — part of your submission.
> Do the lab in the **Module 2 · Exercise 2 Guide** (linked from the Module 2 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Competitive Analysis & Journey Map** slide of your Module 6 final deck. Builds on your `ai-synthesis.md` and your Module 1 `problem-hook.md`.

## Responses

# Persona & Future-State Journey, Module 2

- **Scenario:** RouteLogic Velocity (B2B)

## Persona
- **Role:** Last-mile delivery driver working multi-stop routes, often has a free hand one-handed to use the phone.
- **Goal:** Complete each stop quickly and safely without breaking rhythm.
- **Friction:** Closing a stop takes three taps across three screens, so the driver writes manually then passed data to platform dispatch instead.

## Current workaround (the status quo to beat)
- **External tools:** SMS, phone calls, WhatsApp, voice calls, Phone screenshots, printed or handwritten manifests, Google Maps or similar, driver memory
- **The process:**
  - (1) The dispatcher reassigns the route in the platform.
  - (2) Arrive and hand over the package.
  - (3) Text the dispatcher "delivered."
  - (4) The platform is updated afterward, if at all.
  - (5) The driver moves on.
- **Core frustration:** The same work is done twice, and the board is wrong in the meantime. Drivers do not trust the app to survive the day.
- **The evidence:** They say that they use 5% of the available features because those are the features that are use all the times they perform their duties.

## Future-state journey map
1. 1. Start ready 
Driver opens a role-based home with Start Route on top; the full stop list caches automatically before leaving signal	
Begin in seconds, with the route guaranteed available offline	
_Buried core actions (BUG-2079), blank offline route (BUG-2050), onboarding confusion (UXR-08)_
2. 2. Drive with confidence	
Reassignments arrive instantly via push; the route persists locally so a crash cannot erase it; the optimizer applies saved local overrides
- No wrong-way driving and no lost routes
  _Stale routes (BUG-2044), crash data loss (BUG-2031), ignored closures and docks (BUG-2068)_
3. 3. Deliver in one tap	
One button that stays closer to the bottom of the phone. Photos go to a retry queue with a visible success confirmation	
Fast, one-handed completion popup with no retakes of repeated photos.
_Three-tap flow (BUG-2055), silent upload failures (BUG-2061)_
4. 4. Dispatch sees the truth
Status flows to the dispatcher board in near real time and exceptions surface automatically
Dispatch trusts the board and stops using the WhatsApp group for confirmations
_Status lag (BUG-2072), "in progress" on completed stops (UXR-09)_

## Competitive advantages
- Faster than a text message. One-tap completion costs less effort than typing a message, so the app wins on speed where it currently loses. Beats: texting the dispatcher. Manually updating states later that could be forgotten.
- Always on, even offline. Auto-cached routes and crash-safe state remove the reason to carry paper or screenshots. Beats: manifests and screenshots.
- Learns local knowledge. Saved overrides for closures, docks and access constraints mean drivers fix a problem once, not daily. Beats: personal memory plus app switching to consumer maps app with lack of other industry details.
