---
round: 2
ledger:
  - key: midmerge-row-dropped
    rounds: [1]
    status: resolved
  - key: failed-carry-stale-stamp-untested
    rounds: [1]
    status: resolved
  - key: unpushed-hubwide-commit-test-removed
    rounds: [1]
    status: resolved
  - key: tier1-target-missed
    rounds: [1, 2]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: removed-assertions-no-loosened-check
    rounds: [1]
    status: resolved
  - key: merged-hold-log-unread-fact
    rounds: [1]
    status: resolved
---

Round 1 raised six findings; round 2 resolved five of them: the restored mid-merge row, the failed-carry walk,
the unpushed hub-wide commit test, the `Loosened-Check:` trailers and the mid-merge log value.
`tier1-target-missed` stays open.
It now reads as a design finding: tier1 time is still above 5 s at HEAD, and the change description's after figures
and every "halved" claim no longer match HEAD's walk count.
