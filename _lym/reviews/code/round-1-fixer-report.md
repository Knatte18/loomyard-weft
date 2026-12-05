---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
---

## Changes

- **F1** (commit `e243f3c5e`): `internal/areacli/export_test.go` exposes `HostPlacementRequest` and `PlacedWindow`.
  `TestHostWindow` has a new subtest `PlacementRequestTakesItsModeFromTheFlag`, which asserts `Mode` and `ModeOf` both answer `next`.
  Red-checked: with `Mode` and `ModeOf` set to `"off"` in `hostPlacementRequest`,
  `lym gate test --tier 1 ./internal/areacli -- -run TestHostWindow` failed the subtest at `hostexits_test.go:86` and `:90`.
  The break was restored, and `git diff` and `git status` were empty afterwards.
- **F2**: `_lym/landing/summary.md` now says `**Door:** one-way`.
  `lym loom validate-description` returned ok.
  It sits under `_lym`, so it is not committed by this round.
- **F3** (commit `e85ab97c7`): `placeWindowCmd` registers `--placement` with the default `areaengine.File{}.PlacementMode()` and no longer marks it required.
  The `Use` line shows `[--placement <mode>]`.
  The summary's flag line now says the flag is optional and `same` when absent.
- **F4** (commit `4f6816bc0`): `docs/overview.md` and the summary's manual-check line say `lym reed window <worktree-dir>`.

`lym gate test --tier 1 ./internal/areacli -- -run TestHostWindow` passed.
`lym loom lint-comments` reported ok.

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
