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
  - id: F6
    disposition: fixed
---

# Round 1 fixer report

## Changes

All six findings share `_lym/landing/summary.md` or a code file, so they are one commit, `11740418f`.

- **F1:** `skipFileArgument` in `internal/driftengine/reinterpret.go` takes `--name={skip_file}` for any option and `--name {skip_file}` only for a skip-file option.
  The comments, `doc.go` and the change description name the narrower form, and the row `ASwitchBeforeAPositionalUseIsFlagged` is new.
- **F2:** the flagged line's way forward sets `<step>.command` alone.
- **F3:** a command that still holds the placeholder is flagged and left whole.
  The mixed row is now `AMixedCommandIsFlaggedAndLeftWhole`.
- **F4:** the flagged line, the doc comment and the change description say that a run which executes the command is refused.
  The same claim on the description's refusal bullet is corrected too.
- **F5:** the change description states the corrected cause, and `11740418f` carries the corrected `Root-Cause` trailer.
  Read for it: the fix-proposal fork found no other removal step than the `-e`/`--env` one at `3d3b48127^`.
- **F6:** the three registration tests are one table, `TestModules_RowsRegisterTheirReinterpretation`.

From the self-check:

- `9fe7cb8e2`: the positional row is now `APositionalUseIsFlaggedAndTheOtherStepStillRewritten`, which covers a flag and a rewrite in one file.
- `f683cc77b`: the batcher registration assertion moved into the table, and its test is now `TestLookup_BatcherChecksEveryProfile`.

`lym gate test --guards ./internal/driftengine ./internal/configreg` passed before the first commit and before the two self-check commits.

## Red checks

Each was run at tier 0 with the code broken, then restored to a clean tree.

- `ASwitchBeforeAPositionalUseIsFlagged`: with the old pattern, the command was rewritten to `run {baseline_dir}` and nothing was flagged.
- `AMixedCommandIsFlaggedAndLeftWhole`: with a mixed command rewritten in part, it got `run {baseline_dir} {skip_file}` and a rewrote line.
- `TestModules_RowsRegisterTheirReinterpretation/drift`: with the drift entry dropped, it got 0 entries.
- `TestModules_RowsRegisterTheirReinterpretation/batcher`: with the batcher entry dropped, it got 0 entries.
- `APositionalUseIsFlaggedAndTheOtherStepStillRewritten`: with the loop's `continue` as `break`, `compare` was not rewritten.

The orch and loom rows assert what their old tests asserted and were not broken one by one.

## Self-check

- fix-code-correctness, LOW, no row holds a rewrite and a flag in one file: fixed.
- fix-code-consistency, LOW, the batcher registration check stays outside the table: fixed.
- fix-proposal: no findings.

## Disputed

## Deferred

## Rulings
