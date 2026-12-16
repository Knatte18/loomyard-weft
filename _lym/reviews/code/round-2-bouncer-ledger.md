---
round: 2
ledger:
  - key: halted-review-batten-record-outlives-teardown
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: pattern-pair-remote-leftover-list-stale
    rounds: [1]
    status: resolved
  - key: resume-races-halted-review-teardown
    rounds: [1]
    status: resolved
  - key: request-landed-contract-stale
    rounds: [1, 2]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: runview-lacks-subject-gone-fact
    rounds: [1, 2]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
---

Round 1 raised five findings. In round 2 the leftover list in the pair-remote pattern and the resume race (RefuseWhenBusy) are resolved. The Go docs for `Request.Landed` now read correctly, but the pattern's settle sentence still says neither settlement happens while batten's run is running. That is false for a halted review, so the key stays open as a LOW mechanical finding.

The gating finding is still open. After a halted review's pair is removed, its batten run record still reads running, so the dobby keeps planning passes that the resume reconcile refuses. Closing it needs a new route that settles the record, or an accepted gap ruled by the run's parent. The departure from the Goal's run-view fact is a LOW decision that stays with the run's parent.
