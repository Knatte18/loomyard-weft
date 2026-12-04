---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

F1, fixed as proposed in `41c12dd5e`: in `internal/loomcli/smoke_drivingsurface_test.go` each of the four scenarios of `TestSmokeStatusStrandAcrossDriverSeeds` now creates `env` right after `newWiredPairFixture` and before `registerBootstrapTeardown`.
The runs-strand scenario gained `env := scenarioEnv(t)` and passes it to its `loom start`.
Cleanups run last-in-first-out, so the account temp dirs are now removed after the kills and the fixture-process wait.

The self-check found two sibling tests with the same ordering, so the same reorder was made there in a second commit:
`internal/loomcli/smoke_recordseedresume_test.go` (`verbEnv`) and `internal/loomcli/smoke_driverstrand_test.go` (`startEnv`).

A gate finding reported one comment line of 120 or more characters in `smoke_recordseedresume_test.go`, added by the sibling reorder.
It is now split at its clause boundary into two lines.

`go vet ./internal/loomcli` passes.
The change reorders setup and adds or moves no assertion, so no red-check applies.
The tier-2 smoke tests were not run: the removal race is unverified by a run, as the review states.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: LOW, `smoke_recordseedresume_test.go` and `smoke_driverstrand_test.go` keep the old order; fixed as proposed.
- fix-proposal: no findings.
- fix-affected-set: LOW, same two sibling call sites; duplicate of the fix-consistency finding, fixed as proposed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
