---
dispositions:
  - id: F1
    disposition: fixed
---

## Changes

- F1, fixed as proposed: `internal/boardengine/task.go` `Parked` comment and `internal/boardengine/store.go` `UpsertPayloadKeys` doc now say the operator, or an orch, may change a park.
  Commit d6d1acac7.
- F1, same defect at a twin site the review missed, found by the self-check: the `internal/boardengine/board.go:100` doc line now reads "It refuses a change to a park from any session but the operator's or an orch's, and the release of a task under a park."
  Committed separately because `board.go` was not touched by the earlier commit.
- `lym loom lint-comments` and `go vet ./internal/boardengine` pass.
  No test was added or changed, so no red-check applies.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: LOW, `board.go:100` stale twin comment — fixed as proposed.
- fix-proposal: no findings.
- fix-affected-set: MEDIUM, `board.go:100` stale twin comment (duplicate of the fix-consistency finding) — fixed as proposed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
