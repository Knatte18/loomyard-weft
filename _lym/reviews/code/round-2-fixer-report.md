---
dispositions:
  - id: F1
    disposition: fixed
---

# Round 2 fixer report

## What changed

- **F1** (`986661329`): `timeToFinalize` now drops only a run past Finalize.
  A run at Finalize with no queue entry is due at once, and an overdue one is dropped as for any row.
  `TestTimeToFinalize` has the `AtFinalize` row changed to `0, true` and a new `AtFinalizeOverdue` row.
  The `gatherBatch` and `timeToFinalize` comments, `internal/landingshed/doc.go`, `template.yaml` and `pattern/PATTERN-landing.md` say so.
  The design bullet in `_lym/landing/summary.md` is replaced, and `lym loom validate-description` passes.
- **Self-check** (`21d61154b`): `TestTimeToFinalize` now has a Finalize median and time spent at Finalize, so the `AtFinalize` row fails without the early return.
  The `timeToFinalize` comment limits the 0 to a run that is not overdue.
- **Self-check** (`789aa5596`): the shorter descriptions of the wait name the runs at Finalize.
- **Comment wrapping** (`065ab1843`): a comment on `Finalize.Call` that `789aa5596` wrapped mid-sentence is now one sentence per line.

`lym gate test ./internal/landingshed ./contracts/... ./internal/orchengine` passed at tier 0 on `789aa5596`'s content: 1502 passed, 0 failed, 4 skipped.
`lym gate test ./internal/landingshed` passed at tier 0 with the wrapping repair: 928 passed, 0 failed, 4 skipped.

## Self-check

- `fix-code-correctness`, LOW, no test fails with the at-Finalize early return deleted: fixed.
- `fix-consistency`, LOW, the `timeToFinalize` comment reports 0 for every run at Finalize: fixed.
- `fix-proposal`, LOW, the proposed rows pass with the early return deleted (same as the `fix-code-correctness` finding): fixed.
- `fix-affected-set`, LOW, shorter descriptions of the wait leave out the runs at Finalize: fixed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
