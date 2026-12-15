# One-Click Compliance Checklist, Simplified PRD (RouteLogic)

**Author:** Me · **Status:** Draft · **Target:** High-Fidelity Prototype · **Persona:** Driver Coordinator

## 1. The Big Picture
- **Vision:** To eliminate the time it takes to pass the compliance checks with one simple to find clic for coordinators
- **Press release:** It makes the path shorter by putting the actions in the for front of the coordinator so that they can complete it. pre-fills basic data automatically reducing manual steps from the process. Easy review of what might be missing in terms of inputs. Visible confirmation that the task was completed and shows the new state of the routes and drivers next tasks. Saves the progress automatically so that if there is a cut in internet connection it can continue where it left off. Data presents live in less time to make reliable analysis real time. This will help coordinator not to use external manual inputs break their workflow and then remembering to update information later from external sources like whatsapp messages, notes, or even calls.
- **Success metric:** The amount of compliance checklist they completes
- **Guardrail:** The time completing the tasks shortens by at least 25% or lower

## 2. The Details
### User stories
- As a driver coordinator, I want the compliance checklist pre-filled from route, vehicle and driver data, so that I review the check instead of typing it.
- As a driver coordinator, I want to complete the whole check on one screen with one submit, so that I finish it without leaving the platform.
- As a driver coordinator, I want to save my progress and pick up where I stopped, so that an interruption doesn't force me to start over or finish it elsewhere.
- As a driver coordinator, I want to see my submitted check reflected in the live view right away, so that I trust the platform is current and don't update it by hand.
### Screens to build
- Screen	Purpose	Key elements
- 1. Entry point	Start a check in one tap from where the coordinator already works	A "Start compliance check" button on the dispatch view, a list of checks due or in progress, and a "Resume" label on saved drafts
- 2. Feature core: the checklist	Review, edit and submit everything on one screen	Pre-filled fields, editable values, plain-language error messages, a "Save draft" action, and a single "Submit check" button
- 3. Success confirmation	Prove the check was saved and is live	A clear "Check submitted" message, the time submitted, a link to the updated live view, and a "Start next check" action
### Functional requirements
- Single screen: all compliance items appear on one screen, with no more than 1 screen between the entry point and submit. (Must 1)
- Pre-fill coverage: at least 70% of checklist fields are pre-filled from existing platform data (proposed). (Must 2)
- Editable values: 100% of pre-filled fields can be edited before submit. (Must 3)
- Submit and confirm: one tap submits the check, and a confirmation shows within 2 seconds of a successful save (proposed). (Must 4)
- Draft persistence: every entry is kept when the coordinator leaves, and the draft can be resumed within 7 days with no data lost (proposed). (Must 5)
- Live view update: submitted data appears in the live view within 60 seconds (proposed), with the time of the last update shown. (Must 6)
- Event logging: the system records start, save, completion and abandonment with timestamps for 100% of checks. (Must 7)
### Smart behaviors (Situation → Outcome)
- If a vehicle, route and driver already exist in the platform, then the checklist fields are pre-filled from them.
- If a pre-filled value is missing or unknown, then the field stays empty and is marked as needing input.
- If a coordinator edits a pre-filled value, then the edit is kept and the original is not restored.
- If a required field is empty at submit, then the check is not submitted and the field shows a plain error message.
- If the coordinator leaves before submitting, then the check is saved as a draft and appears as "Resume" on the entry screen.
- If the connection drops during submit, then the entries stay on screen and the coordinator sees a message that the check was not saved yet.
- If submit succeeds, then the confirmation appears and the live view updates.
- If the live view cannot update, then the confirmation says so and shows the time of the last successful update.
### Technical constraints
- No AI-generated answers. Pre-fill uses simple rules on existing data. (B2 covers AI for reports.)
- No audit trail or PDF export. That belongs to B9.
- No manager analytics or reporting views. That belongs to B8, which is cut.
- No dashboard or navigation redesign. That belongs to B4.
- No new external APIs or third-party integrations. Use data and services the platform already has.
- No changes to compliance rules or form content. Only how the check is completed changes.
- No new data collection beyond the current checklist fields, except the event logs needed for the metrics.
- No new mobile app or device support. Build only for the surfaces the 3 pilot accounts already use.

## 3. The Logistics
### Features out
- AI-generated answers (B2 covers AI for reports)
- Audit trail PDF export (B9)
- Manager analytics views (B8, cut)
- Driver-facing checklist (persona is the coordinator)
- Dashboard or navigation redesign (B4)
- New compliance rules or form content
- New integrations or APIs
- New devices or platforms
### Edge cases & safety guard
- Missing data: leave the field empty, mark it "needs input," block submit.
- Out-of-date pre-fill: show the source date and let the coordinator edit.
- Two coordinators on one check: the second sees it is in progress, and edits are not overwritten.
- Draft older than 7 days: warn that data may be stale before submit.
- Double submit: save one check and ignore the duplicate. Connection drops on submit: entries stay on screen, with a "not saved yet" message and a retry button.
- Live view fails to update: confirm the save, note the delay, show the last update time.
- Pre-fill fails to load: open a blank manual form so the coordinator can still finish.
- Submit with a required field empty
- Overwrite a coordinator's edit
- Show "submitted" before the check is saved
- Lose entered data
- Auto-submit for the coordinator
- Hide where a pre-filled value came from
### Decision log
- Rule-based pre-fill instead of AI. It cuts model work and accuracy risk, so 2 engineers can finish in the pilot window.
- Coordinator only, not drivers. One persona keeps design, testing and the success metric clear.
### Evals
- Accuracy: at least 95% of pre-filled values accepted without correction (proposed), with zero critical errors.
- Time on task: median completion at or under 7 minutes (proposed), and never above the baseline.
- Safety: 0 submits with empty required fields, 0 lost drafts, 0 overwritten edits.

## MoSCoW scope
- **Must:** Single-screen checklist. All compliance items on one screen, with no multi-screen navigation. This is the "one-click" promise.; Pre-fill from data the platform already holds. Populate fields from route, vehicle and driver records, so the coordinator reviews instead of types. Pre-fill is the main time saver. Check with engineering which fields are available today.; Review and edit before submit. Every pre-filled value stays editable. This is the accuracy protection, since wrong auto-filled entries are a compliance risk.; One-tap submit with visible confirmation. The coordinator sees the check was saved, which addresses the distrust that sends people off-platform.; Save progress and resume. A check interrupted halfway keeps its entries. Without this, drop-off cannot go down.; Submitted data appears in the live view right away. Real-time update is half of the moment of misery. If the check is fast but the board stays stale, trust doesn't improve.; Basic event logging. Capture start, completion, abandonment and time taken. Without it you cannot measure the primary metric or the guardrails, so the pilot would prove nothing.
- **Should:** Required-field validation with plain error messages. Catches mistakes before submit and protects accuracy.; Highlight pre-filled values that changed since last time. Draws attention to the entries most likely to be wrong.; Offline-tolerant draft. Keeps a check from being lost on a weak connection, which matters most for rural accounts in the pilot.; Per-account field configuration by the CS lead. The 3 pilot accounts may have different compliance fields, and this avoids engineering work for each one.; Short in-pilot feedback prompt after submit. One question to track the satisfaction score. Max three times then disappears
- **Could:** Smart defaults that learn from past corrections.; Step progress indicator (already B5 on your roadmap, so it stays separate).; Bulk check for several vehicles or routes at once.; Reminders for overdue checks.; Keyboard shortcuts for power users.; Handoff link to the Shift Handoff Wizard (B3).
- **Won't (now):** AI-generated answers. Rule-based pre-fill is enough to test the hypothesis. AI would raise effort and accuracy risk, and B2 already covers AI auto-fill for reports.; Audit trail PDF export. That's B9, and it doesn't move the primary metric.; Manager analytics or reporting views. Those belong to B8, which you cut.; Driver-facing checklist. The persona is the coordinator, so drivers are out of scope for this feature.; Redesign of the dashboard or navigation. That's B4.; New compliance rules or regulatory content. The feature changes how the check is completed, not what it asks.; Support for new device types or platforms beyond what the pilot accounts use.

---
**Builder hook:** Build a working prototype based on this PRD. Use the User Story as the core flow, Functional Requirements as build constraints, and prioritize speed and clarity over visual complexity.
