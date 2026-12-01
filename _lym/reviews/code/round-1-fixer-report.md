---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

## Changes

- F1 (`41d9eef7d`): `internal/gatecli/scopes_integration_test.go`, after the `writeCardKeys(true)` batch call, edits `lib/lib.go` and runs `--gate card --card 1`.
  It expects the tier1 runs over `./lib` and `.`, then the tier0 guard group and the tier1 guard group.
  Red-check: `TestGateTest_Scopes` through `lym gate test --tier 1 ./internal/gatecli -- -run TestGateTest_Scopes` passed with the code intact.
  With `scope.go:283` changed to `keptTiers(cfg, request)` alone, it failed at `scopes_integration_test.go:688` with the tier0 guard group missing.
  `scope.go` was restored, and `git status` showed only the intended files.
- F2 (`5e7c1fa04`): `contracts/stencils/webster/webster-body-implementer.md` guard rule now covers both gates: a card-gate guard failure is fixed in that card's own change before its commit, a batch-gate one in a ` (fix)` commit of the card that caused it.
- F3 (`36cb5b7d5`): deleted the two-line bullet from `pattern/PATTERN-test-speed.md`.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
