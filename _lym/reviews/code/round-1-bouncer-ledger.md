---
round: 1
ledger:
  - key: paused-over-done-child-uncovered
    rounds: [1]
    status: open
    class: design
    severity: MEDIUM
    fix: mechanical
  - key: halted-landing-row-tests-no-halt
    rounds: [1]
    status: open
    class: design
    severity: LOW
    fix: mechanical
  - key: orch-role-after-landing-says-nothing-sent
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
  - key: blast-radius-omits-orch-role-contract
    rounds: [1]
    status: open
    class: consistency
    severity: LOW
    fix: mechanical
---

Round 1 is the first round.

- `paused-over-done-child-uncovered`: `TestRunWatch` has no row that fails when `runfsm.Paused` is dropped from `watchStop`.
- `halted-landing-row-tests-no-halt`: the `AHaltedLandingPostsItsLine` row passes without the `Halted` arm and duplicates another row.
- `orch-role-after-landing-says-nothing-sent`: `## After landing` in the orch role contract contradicts the run watch passage.
- `blast-radius-omits-orch-role-contract`: the change description's blast radius names `dobbyengine` only.
