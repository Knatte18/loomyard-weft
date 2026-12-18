---
round: 1
ledger:
  - key: skipped-probe-leaves-watched-marker-stale
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: goal-measurement-not-delivered
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: unreadable-parent-lock-fails-whole-listing
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: skip-covers-only-go-driven-running-child
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: wait-reason-understates-probe-recurrence
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: childdriving-comment-reports-that
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1 raised six findings. The gating one is F1, where skipped probe passes no longer resync the batten-watched marker. The others are the undelivered measurement (F2, for the parent to decide), the unreadable lock directory failing the whole listing (F3), the narrow skip (F4, for the parent to decide), the wait-reason wording (F5) and a comment nit (F6). There was no earlier ledger.
