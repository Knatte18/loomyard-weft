---
round: 2
ledger:
  - key: skipped-probe-leaves-watched-marker-stale
    rounds: [1, 2]
    status: resolved
  - key: goal-measurement-not-delivered
    rounds: [1, 2]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: unreadable-parent-lock-fails-whole-listing
    rounds: [1, 2]
    status: resolved
  - key: skip-covers-only-go-driven-running-child
    rounds: [1, 2]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: wait-reason-understates-probe-recurrence
    rounds: [1, 2]
    status: resolved
  - key: childdriving-comment-reports-that
    rounds: [1, 2]
    status: resolved
---

Round 1 raised six findings. Round 2 resolved four of them: the stale watched marker, the unreadable lock directory, the wait-reason wording and the comment nit. Two remain open, both decisions held for the parent under the arbiter's rulings: the missing per-hour measurement and the narrow skip.
