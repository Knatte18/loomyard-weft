---
round: 1
ledger:
  - key: reseeded-row-passes-without-resume
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: read-run-status-moved-without-tier2-user
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: helper-header-claims-build-tags
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: producer-wait-message-and-doc-misfit-callers
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 reviewed the new tier-2 resume test and the move of its shared helpers.
The one gating key is the re-seeded row's post-resume assertion, which does not observe the resume (F1).
The other keys are a helper moved without a second caller (F2), a stale file header (F3),
and a wait helper whose failure message and doc do not fit the new caller (F4).
Each fix is a local correction that its finding text fixes.
