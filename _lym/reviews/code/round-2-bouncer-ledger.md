---
round: 2
ledger:
  - key: exit-relaunch-owner-check-untested
    rounds: [1]
    status: resolved
  - key: dropped-exit-relaunch-logged-as-relaunch
    rounds: [1, 2]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: exit-relaunch-rows-assert-static-stencil-prose
    rounds: [1]
    status: resolved
---

Round 1's owner-check test gap and the static-prose assertions in the exit-relaunch rows are resolved.
The dropped-relaunch log key stays open at LOW: the round 1 fix covered a removed strand but not a strand replaced under `start.lock`.
The review's F1 maps to it, and its fix is a local rewording of two Info log lines.
