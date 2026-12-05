---
round: 2
ledger:
  - key: keyon-log-config-key-not-in-full
    rounds: [1]
    status: resolved
  - key: rolerequests-literals-duplicate-named-constants
    rounds: [1]
    status: resolved
  - key: knockoff-row-always-left-out-of-column
    rounds: [1]
    status: resolved
  - key: escalation-preamble-extends-record-and-resume
    rounds: [1]
    status: resolved
  - key: autonomy-file-body-assertion-removed
    rounds: [1]
    status: resolved
  - key: byte-aim-unmet
    rounds: [1, 2]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: pattern-autonomy-table-background-stale
    rounds: [1]
    status: resolved
  - key: two-narrow-renderrolefile-tests
    rounds: [1]
    status: resolved
  - key: settablepertask-assertion-pins-specs
    rounds: [1]
    status: resolved
---

Round 1 raised nine findings; round 2 resolved eight of them.
The one still open is `byte-aim-unmet` (round 2's F1, carried from round 1's F6): the role and autonomy files shrink by about 18% and 9%, short of the Goal's "about half".
It is a `decision` finding held by the run's parent, so it is not gating.
