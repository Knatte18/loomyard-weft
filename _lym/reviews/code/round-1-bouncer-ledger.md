---
round: 1
ledger:
  - key: age-dropped-watch-line-hides-stop
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: dropped-line-test-misses-prior-running-reading
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
---

Round 1 raised two MEDIUM findings, both in the run-watch part of the change.

- `age-dropped-watch-line-hides-stop` (F1): only the failed-post drop restores the earlier reading.
  A line dropped at `watchLineMaxAge`, the path an absent orch strand takes, does not.
  Marked `design-wrong` because the fix reverses a design decision the change description declares.
- `dropped-line-test-misses-prior-running-reading` (F2): the regression row drops only a first reading, so no test covers the clearing of `StatusSeen` and `ChildSeen`.

The review rejected one LOW item, that a beam already stuck under an older binary stays stuck.
