---
round: 1
ledger:
  - key: closeparked-refused-by-batten-alive
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: mechanical
  - key: parked-cap-notice-warns-every-tick
    rounds: [1]
    status: open
    class: design
    severity: BLOCKING
    fix: mechanical
  - key: reed-down-ends-resumed-parked-driver
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: parked-close-ignores-child-driver-lock
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: orch-hub-cap-and-paused-parked-corrections-unbuilt
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: mechanical
  - key: dobbyruns-parked-readings-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: parked-engine-branches-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: tier2-dobby-close-path-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: resume-session-reopen-untested
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: mechanical
  - key: reed-down-help-omits-parked-case
    rounds: [1]
    status: open
    class: consistency
    severity: MEDIUM
    fix: mechanical
  - key: failed-resume-spawn-spends-cap
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: parked-seam-reads-whole-run
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: noslot-startready-docs-stale
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: blast-radius-understated
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

## Round 1

The central defects are in how a parked run is closed.
The session-down check refuses the dobby's own close, and the same check lets a hand down end a resumed run's driver.
The close guard also misses the child driver lock.
The cap-notice failure path warns on every tick.

Test gaps cover the readings in `DobbyRuns`, several engine branches, the tier2 close path and the resume's session reopen.

Two decision findings wait on the run's parent: the unbuilt orch corrections on the board entry, and the untested session reopen.
