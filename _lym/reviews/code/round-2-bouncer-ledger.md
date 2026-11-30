---
round: 2
ledger:
  - key: closeparked-refused-by-batten-alive
    rounds: [1]
    status: resolved
  - key: parked-cap-notice-warns-every-tick
    rounds: [1]
    status: resolved
  - key: reed-down-ends-resumed-parked-driver
    rounds: [1]
    status: resolved
  - key: parked-close-ignores-child-driver-lock
    rounds: [1]
    status: resolved
  - key: orch-hub-cap-and-paused-parked-corrections-unbuilt
    rounds: [1, 2]
    status: open
    class: decision
    severity: MEDIUM
    fix: mechanical
  - key: dobbyruns-parked-readings-untested
    rounds: [1]
    status: resolved
  - key: parked-engine-branches-untested
    rounds: [1]
    status: resolved
  - key: tier2-dobby-close-path-untested
    rounds: [1]
    status: resolved
  - key: resume-session-reopen-untested
    rounds: [1, 2]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: reed-down-help-omits-parked-case
    rounds: [1]
    status: resolved
  - key: failed-resume-spawn-spends-cap
    rounds: [1]
    status: resolved
  - key: parked-seam-reads-whole-run
    rounds: [1]
    status: resolved
  - key: noslot-startready-docs-stale
    rounds: [1]
    status: resolved
  - key: blast-radius-understated
    rounds: [1]
    status: resolved
---

## Rounds 1-2

Round 1 centred on how a parked run is closed, with test gaps and stale docs around it.
Round 2's review reports those resolved.

Two findings carry over.
The orch corrections on the board entry are neither recorded nor built, and wait on the parent's ruling.
The resume's session reopen still has no test past `TestPassArgs`;
the review says the parent ruled it in scope.
