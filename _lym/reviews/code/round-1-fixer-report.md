---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The premise holds, but the proposed \"Each step rewrites the sources its expected values turn on\" is not true of step 2: its check that no failed-read warning is logged turns on every source read, including files only step 1 wrote. The comment and the change description now say only that the steps share the copy and a file stays until a later step rewrites it."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

## Changes

- F1 (fixed differently): in `internal/hubgeom/beammodes_integration_test.go`, the `TestBeamModes` doc comment now reads "The steps share the copy, so a file an earlier step set stays in place until a later step rewrites it. A failed step ends the flow."
  The matching line of `_lym/landing/summary.md` carries the same first sentence.
- F2: `_lym/landing/summary.md` says 26 pair adds over 12 copies.
  A `git grep` of the base `deb2c28f`, with its loops expanded, gives that count.
- F3: the lock-directory step's failure message in `internal/hubgeom/geometry_integration_test.go` now names the template's pair.

F1 and F2 share a commit (`08b17bc32`), F3 has its own (`ea7ff6020`).

No assertion was added, changed or moved, so no red check applies.

Each commit passed `lym gate test --guards ./internal/hubgeom`.
That call skips the integration tests of the changed files, so `lym gate test --tier tier2 ./internal/hubgeom` also ran for each change: 141 passed, none skipped.
`lym loom validate-description` passes.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings; no set left unchecked.
- fix-proposal: no findings.

## Disputed

## Deferred

## Handed to the parent

## Rulings
