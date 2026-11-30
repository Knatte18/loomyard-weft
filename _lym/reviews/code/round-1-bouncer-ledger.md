---
round: 1
ledger:
  - key: cancel-aside-omits-park
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: mechanical
  - key: tender-resume-cannot-lift-pause-on-parked-run
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: goto-settles-record-without-park-mark
    rounds: [1]
    status: open
    class: scope
    severity: MEDIUM
    fix: mechanical
  - key: batten-run-lock-admission-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: resume-parked-once-per-process-reset-unpinned
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: clear-park-mark-crash-branch-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: absent-working-record-keeps-committed-mark
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: undecodable-record-goto-way-forward-loops
    rounds: [1]
    status: open
    class: decision
    severity: LOW
    fix: design-wrong
  - key: goto-admission-locks-not-held-through-move
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: design-wrong
  - key: undecodable-committed-record-fails-readrun
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: shedengine-doc-goto-running-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: shedverbs-doc-omits-goto-admit-running
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: pairteardown-doc-omits-park-mark
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: resume-parked-flag-wiring-unpinned
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: parked-over-landing-order-untested
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
---

Round 1 is the first round, and every key is open.

The main defect is that a cancel of a parked run is refused as parked, with a way forward that names the same cancel.
The other gating keys are test gaps: the batten-run-lock half of the goto admission, the once-per-process respawn reset,
and the park-mark clear's crash branch.

The park-mark clear and its readers carry related lower keys:
a settle on a record with no mark, an absent working record, and an undecodable record on both the goto and the cancel.

The tender-resume and undecodable-record way-forward keys wait on a choice by the run's parent.
