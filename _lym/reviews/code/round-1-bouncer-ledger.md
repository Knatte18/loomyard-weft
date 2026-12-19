---
round: 1
ledger:
  - key: pass-gate-narrowing-unaccepted
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: land-pull-ungated-unlisted
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: cancelled-held-fetch-misreported
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: host-probe-ignores-carried-gate
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: design-wrong
  - key: takeovers-handover-drops-context
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: pass-wiring-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: unrun-tierpurity-test-unnamed
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: roundtrip-body-not-closed-on-gate-error
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: remote-refs-lock-bullet-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: tryholdpushround-doc-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: overview-names-github-calls
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

First round, so nothing is carried forward or recurring.

The open work falls in three groups.
The pass's carried gate misses some paths: the Land row's pull, the host probe and the pending-takeovers hand-over.
The gate's behaviour under cancel and on errors is wrong in `fetchFailure`, `fetchRunForCatchUp` and `RoundTrip`, and no test pins the pass wiring.
Several docs and the change description disagree with the diff.

The narrowing of the gate to the catch-up and verdict fetches waits for a ruling from the run's parent.
The review names the follow-up board task `dobby-pass-gate-remaining-calls` for the calls left unheld.
