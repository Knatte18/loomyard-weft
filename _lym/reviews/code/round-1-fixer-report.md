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
  - id: F5
    disposition: fixed
---

# Fixer report, code round 1

## Changes

- **F1** (`f5e031e8b`): made the four edits to the `tenting` key comment in `internal/shuttleengine/template.yaml`.
- **F2** (`_lym/landing/summary.md`, not committed by this round): blast radius is `tenting`, and the sentence names confined code runs.
  `lym loom validate-description` answers `ok`.
- **F3** (`140921ea4`): reworded `internal/shuttleengine/doc.go` and `docs/overview.md` as proposed.
  The `doc.go` sentence is split in two to pass the comment linter.
  The same commit fixes stale twins in `internal/shuttleengine/tenter.go`:
  the doc comments of `RevivalWrap` and `launchWithTenter` said "no tenter found" and "whether or not tenter is installed".
- **F4** (`5d52c1b91`): rewrote the dispatch comment in `cmd/lym/main.go`.
- **F5** (`e6bfc140f`): replaced the made-up error text and its expectations in the four test files.
  The point the review left unverified holds: `TestBeginBatch_Refusals` passes with the new cause.
- **Gate repair** (`066a0a81f`): the verify command failed `TestGofmt_ModuleFilesAreFormatted`,
  since the longer F5 error text left the stubs in `internal/driftengine/capture_test.go` and `compare_test.go` unformatted.
  `lym loom fmt` reformatted both, with no change to an assertion.
  `TestGofmt_ModuleFilesAreFormatted` (tier0), `TestRunCapture` and `TestRunCompare` (tier1) pass after it.

Gate: tier0 over `cmd/lym`, `shuttleengine`, `websterengine`, `driftengine` and `languageconfig` passed.
`TestRunCompare`, `TestRunCapture` and `TestRunRenameCheck` skip in tier0; they passed in tier1 with `TestBeginBatch_Refusals`.

Red-check, each with the wrapped cause dropped from the covered code, then restored with a clean `git diff`:

- `TestBeginBatch_Refusals` (tier0) failed: the refusal no longer named the way forward.
- `TestRunCompare`, `TestRunCapture` and `TestRunRenameCheck` (tier1) failed: each error lacked the cause the row expects.

## Self-check

No fork returned a finding: fix-code-correctness, fix-code-consistency and fix-proposal.

## Disputed

## Deferred

## Rulings
