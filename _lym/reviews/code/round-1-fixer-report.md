---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

# Fixer report, code round 1

## What changed

- **F1** (`6a3ee3704`): added the test-only `StartPlaces` to `internal/boardengine/export_test.go`
  and the table-driven `TestStartPlaces` to `internal/boardengine/render_test.go`.
  The fact the review left unverified holds: `newBoardView` only stores the `Outputs` it is given.
- **F2** (`ffe838d37`): replaced the stale Queue cell sentence in `docs/overview.md` with the proposed one.
- **F3** (`b23e253e2`): an empty commit whose last paragraph is the proposed `Root-Cause:` trailer.
  No earlier commit was rewritten.
- **Self-check** (`2961a69fc`): `TestStartPlaces` also checks that the README `RenderToDisk` writes differs under an adopt hold.
  The new subtest failed with `renderFiles` passing `nil` holds, and passes with the call restored.
- **Change description:** the `## Tests` section of `_lym/landing/summary.md` now describes the added tests,
  and `lym loom validate-description` passes.

`lym gate test ./internal/boardengine` passes after the last commit.

## Self-check

- fix-code-correctness, LOW, no test pins that a render hands its holds to the start order: fixed with own change.
  The lens suggested a seam through the render or a test that reads the Queue cell;
  the subtest compares the written README with and without a hold instead, so no layout is pinned.
- fix-consistency, MEDIUM, the change description contradicts the added test: fixed as proposed.
- fix-proposal, LOW, the proposed seam skips the render's wiring: fixed, merged with the fix-code-correctness finding.
- fix-affected-set, LOW, the same wiring gap: fixed, merged with the fix-code-correctness finding.

The lenses also named the owner write's own passing of the store's holds.
No test pins what each board write passes to the render;
the added subtest covers `RenderToDisk` and what it calls.

## Disputed

## Deferred

## Rulings
