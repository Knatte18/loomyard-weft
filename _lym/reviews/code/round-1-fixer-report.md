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

- F1 (`95d95e6ae`): in `internal/sourceformat/step_integration_test.go`, the subtest `AProjectInASubfolder_IsFormattedByItsOwnRuff` is now generated only when `runtime.GOOS != "windows"`, with a comment above the `if`; its in-body skip is gone.
- F2 (`fa14f21b7`, `1e3fc20d2`):
  - `ruffOf` in `internal/sourceformat/ruff.go` counts a `.venv` only beside a manifest.
  - Its comment, `internal/sourceformat/doc.go`, the formatter row of `docs/languages.md` and `_lym/landing/summary.md` state the same condition; `lym loom validate-description` passes.
  - The row of `TestRuffRuns` in `internal/sourceformat/ruff_test.go` gained `.venv/pyvenv.cfg` in its present files, and was renamed `AProjectWithNoVenv_BesideARootVenvWithoutAProject_TakesTheRuffOnPath`.
  - Red-check: before the `ruff.go` change, `TestRuffRuns/AProjectWithNoVenv_TakesTheRuffOnPath` failed under `lym gate test --tier 0` with `runs = []` and the skip `a/.venv/bin/ruff is absent`; it passes after.
- F3 (`19eb3c6a8`, `63d8edcf9`): the comments of `Format` and `Outcome.Notes` in `format.go` describe per-reason and per-run notes, and so does the twin comment on `Report.Notes` in `step.go`, which a self-check lens found.

`lym gate test --guards ./internal/sourceformat` passes at tier0 and tier1, and `lym loom lint-comments` is clean.

## Self-check

- fix-code-correctness, LOW: the PATH-fallback row's name no longer matched its setup — fixed (row renamed).
- fix-code-consistency, LOW: `Report.Notes` in `step.go` still said one note per language — fixed.
- fix-proposal, LOW: list item 3 in `_lym/landing/summary.md` ran past 120 characters — fixed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
