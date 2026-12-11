---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- F1, fixed as proposed: the doc comment of `agentActivityFor` at `internal/loomcli/looparm.go:223` now lists "a held drift capture marker, capture lock or compare marker", matching the paths `driftengine.Active` probes at `internal/driftengine/spawn.go:448`.
  Commit `0c8a1194d`.
  Comment-only change, so no test was added or red-checked.
  `lym loom lint-comments` passed, and the gate for `./internal/loomcli` passed with 1945 tests passing and none failing.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings; F1's set was rerun, and no other doc lists the probes `Active` makes.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
