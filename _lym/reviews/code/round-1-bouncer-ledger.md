---
round: 1
ledger:
  - key: peak-stored-only-for-passing-block
    rounds: [1]
    status: open
    class: decision
    severity: MEDIUM
    fix: design-wrong
  - key: blast-radius-omits-edit-directive
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: measurement-store-error-names-no-file
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: driver-wait-pid-contradicts-edit-directive
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: non-finite-rate-accepted
    rounds: [1]
    status: open
    class: design
    severity: NIT
    fix: mechanical
  - key: overview-package-tree-omits-measurements
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
  - key: measuredrate-docstring-names-defaultrate
    rounds: [1]
    status: open
    class: consistency
    severity: NIT
    fix: mechanical
---

Round 1: the diff builds the board entry and the four lead decisions with one narrowing, the peak stored only for a passing block.
That choice is for the run's parent. The other six findings are local corrections.
The fix for the driver's `wait <pid>` line carries an unverified point: how a Codex session's shell tool reports a background job's exit.
