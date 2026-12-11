---
round: 1
ledger:
  - key: summary-door-two-way-for-plan-format-change
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: undeclared-dependency-flags-done-card
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: wrapped-card-reference-missed-in-intent
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: plan-spec-renumber-claim-omits-removed-card-entry
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: summary-blast-radius-narrower-than-diff
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

# Ledger narrative, round 1

This is the first round, so there is no prior ledger.
The review raised five findings, and none of them is gating.

- **summary-door-two-way-for-plan-format-change** (F1, MEDIUM consistency): the landing summary calls the door two-way, but `**After:**` is a tracked plan-format field that older builds silently skip.
  The fix changes one line to `one-way`.
- **undeclared-dependency-flags-done-card** (F2, LOW design): at the plan gate, `undeclaredDependencyFindings` refuses a pending card whose Intent names a done card.
  The fix limits the check to cards in the `cards` argument, updates the spec entry and adds a test row.
- **wrapped-card-reference-missed-in-intent** (F3, LOW design): `mentionedCardSpans` splits the Intent on newlines, so a card reference wrapped across lines is missed.
  The fix scans the whole text once and adds a test row.
- **plan-spec-renumber-claim-omits-removed-card-entry** (F4, LOW consistency): the plan spec does not say that an `After` entry naming the card `remove-card` drops is left as written and is caught by `after-card-unknown`.
  The fix adds that one spec line.
- **summary-blast-radius-narrower-than-diff** (F5, LOW consistency): the blast radius should be `loom`, not `plan`, because the new edges reach dispatch and resume.

All five are marked `mechanical`, because each finding's text already states the exact correction.
