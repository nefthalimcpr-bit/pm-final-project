# PRD & Prototype Sprint

> **Module 4 · Lab 2.** Repo file `04-roadmap/prd-and-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 2 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It deepens the top feature from your `roadmap-prd-prototype.md` and feeds the **Roadmap, PRD & Prototype** slide of your Module 6 deck.

## Responses

**The "Now" feature I'm scoping**

One-Click Compliance Checklist. One button opens a single screen that shows all the routes I coordinate and the compliance checklist for each. Most answers are pre-filled from past data, so I only need to review the 2 or 3 items flagged as risky, then submit.

**My finalized Must-Haves (after overriding the AI)**
- One screen, opened from one button, that shows my routes and their checklists
- Pre-fill from historical data, so most fields are already complete
- Flagged items shown first, so I only input the risky ones
- Dropdown rows I can edit in place, where changes update the checklist behind the scenes
- An optional advanced edit for deeper changes, which I can skip when I don't need it
- One-tap submit with a clear confirmation
- Saved progress, so I can resume after an interruption
- A history log of what I've already done
- Live update, so the submitted check shows in the live view right away
- What I demoted from Must to Should or Won't, and why

I demoted everything related to AI and smart integrations that doesn't affect the checklist right now. These items would be complex engineering projects that don't fit this sprint, and the coordinator can still finish a check without them. Rule-based pre-fill from history is enough to test the hypothesis. The AI work can return in a later release, once the core flow is proven.

**One thing my PRD makes explicit that a vague brief would have missed**

The supporting pieces that reduce the coordinator's mental load: confirmation settings, notifications, clear buttons, and a history log of what has already been done. A vague brief would only say "make the check faster." The PRD spells out that speed also depends on knowing what is done, what is saved, and what still needs attention.

Where the prototype revealed a gap in my PRD logic (what I updated)

My PRD planned three screens, but the goal was to do everything from one screen with one button. The prototype fixed this with expandable dropdown rows. I can edit directly in a row, and the change updates behind the scenes. Advanced changes are optional and tucked behind it. I updated the PRD so the entry point, the checklist and the confirmation all live on one screen, and the "3 screens" requirement became "one screen with expandable rows."

Two things to check before you submit
Match the screen requirement. If your PRD still says "exactly 3 screens," change it to one screen so the PRD and prototype agree.
Notifications. On your roadmap, driver alert notifications (B6) are in the Next lane. Make sure the notifications in this PRD only cover the coordinator's check, such as submit and save confirmations, so scope doesn't creep into B6.
- **My shareable prototype URL:** _[(Route Logic Compliance Checks)](https://route-check-storysmith.lovable.app)_
