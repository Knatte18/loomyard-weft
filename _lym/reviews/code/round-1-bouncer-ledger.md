---
round: 1
ledger:
  - key: farm-attempt-crash-path-untested
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: crash-classifier-matches-whole-log
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: no-verdict-record-shapes-differ
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first round, with no earlier ledger.
F1 maps to `farm-attempt-crash-path-untested`: the `runFarmAttempt` toolchain-crash block has no end-to-end test.
F2 maps to `crash-classifier-matches-whole-log`: `toolchainCrash` matches marker and frame anywhere in the log.
F3 maps to `no-verdict-record-shapes-differ`: `markToolchainCrash` keeps counts and `Launches` that `noVerdictResult` leaves empty.
