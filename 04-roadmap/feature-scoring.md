# RouteLogic Velocity: Effort vs. Value Feature Scoring

## Strategic Anchors

| Anchor | Detail |
|---|---|
| **Persona** | Delivery Coordinator |
| **Primary metric** | 25% decrease in compliance check log drop-off |
| **Moment of misery** | Completing compliance checks and updating data in real time for frontline drivers is slow and manual. Coordinators do not trust it, so they leave the platform and finish later. |
| **Guardrails** | The compliance task must not take longer than today's 14.6 minutes. The satisfaction score must not fall below 2.2. |

**Constraints (assumed):** one squad of about 5 engineers and 1 designer, with a 6-week pilot window. Update if the real team or window differs.

## Scoring Method

- **Value (1-5):** 1 = negligible impact, 5 = directly moves the primary metric.
- **Effort (1-5):** 1 = days of engineering, 5 = months or high complexity.
- **Quadrants:**
  - **Quick Win:** Value 4-5, Effort 1-2
  - **Major Project:** Value 4-5, Effort 3-5
  - **Fill-In:** Value 1-3, Effort 1-2
  - **Time Sinker:** Value 1-3, Effort 3-5

## Scores

| # | Feature | Value | Effort | Quadrant | Rationale |
|---|---|---|---|---|---|
| **B1** | One-Click Compliance Checklist | **5** | 2 | **Quick Win** | It attacks the 14.6-minute step directly, so it moves compliance drop-off more than anything else in the backlog. |
| **B6** | Driver Alert Notifications | 4 | 3 | **Major Project** | It addresses the "don't trust it, so we go off-platform" problem, but alerts alone will not fix slow data propagation underneath. |
| **B4** | Mobile-First Coordinator Dashboard | 4 | 4 | **Major Project** | Getting compliance down to two taps would strongly cut drop-off, but it requires reworking navigation and layouts. |
| **B3** | Shift Handoff Wizard | 3 | 2 | **Fill-In** | The 6.8 minutes saved per day is real, but handoff is not the compliance step, so it will not move the primary metric. |
| **B2** | Smart Daily Report Auto-Fill | 3 | 4 | **Time Sinker** | It sits next to the compliance problem, but AI accuracy work makes it expensive and risky for the pilot window. |
| **B9** | Compliance Audit Trail Export | 2 | 2 | **Fill-In** | It serves legal and customer success needs, not the coordinator's moment of misery. |
| **B5** | Step Progress Indicator | 2 | 1 | **Fill-In** | It makes a long form feel shorter but does not cut the time, and B1 makes it largely moot. |
| **B10** | In-App Coordinator Training | 2 | 2 | **Fill-In** | Training for a slow flow treats the symptom, and simpler flows (B1, B4) reduce the need. |
| **B7** | Contextual AI ETA Display | 1 | 4 | **Time Sinker** | An 11% adoption rate says users do not want it, and it has no link to compliance. |
| **B8** | Fleet Analytics Manager View | 1 | 4 | **Time Sinker** | It is a Sales preference that serves managers, not the persona's friction. |

## Recommended Sequence

1. **Build now:** B1. It is the only item that is both a direct hit and low effort.
2. **Pilot candidate if capacity allows:** B6, scoped to compliance flags and route changes only. Check how fast the backend delivers data first, or alerts will arrive late.
3. **Plan next:** B4, informed by what B1 reveals about where coordinators still struggle.
4. **Only if there is slack:** B3 and B5.
5. **Say no or defer:**
   - B7 and B8: say no.
   - B2: defer. It can reuse B1's pre-fill logic later, which would reduce its effort.
   - B9: treat as a legal obligation and schedule separately if a deadline exists.

## Metric Framing

Drop-off is a good leading indicator, but the outcome that matters is how many compliance checks stay inside the platform, because that is what the off-platform workaround takes away.

| Role | Metric |
|---|---|
| **North-star** | Percent of compliance checks completed in-platform |
| **Leading indicator** | 25% decrease in compliance log drop-off |
| **Supporting** | Median time to complete the compliance check |

## Open Items to Confirm

- **Time baseline:** earlier notes used 11.6 minutes and this scoring uses 14.6. Confirm the correct figure and use it across all deliverables.
- **Guardrail target:** "must not exceed 14.6 minutes" only blocks making things worse. Add a target time to aim for.
- **Satisfaction guardrail:** 2.2 is near the floor of the scale, so it can barely fall. Consider adding a guardrail on data accuracy, since pre-filling a compliance form can introduce wrong entries with regulatory risk.
- **Persona consistency:** earlier work anchored on the delivery driver and this scoring uses the coordinator. B1, B4 and B6 hold up for either, but the final deliverables should use one persona throughout.
