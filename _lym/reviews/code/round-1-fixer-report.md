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

# Round 1 fixer report

## Changes

- F1: `pattern/PATTERN-gate-slot.md` has the `tiers` parity bullet below the `pattern` pair's third-caller sentence.
- F2: the row "a key's lints load in order" in `internal/gateslot/config_test.go` now loads `[pattern, tiers, comments]`.
- F3: `internal/tierlint` skips the directories in `skippedDirNames` besides any holding `testdata`;
  `doc.go` says so, and `TestLint_ChangedTestFiles` holds a bare fixture under the `_lym` directory.
- F4: `TestLintTiersCmd_OverARepository` drives the error envelope for a base git cannot read.
- From the self-check: the two lym directory names come from `lymdirs`;
  `TestLint_UnreadableChangedFileIsAnError` pins `Lint`'s read error;
  the loomcli test's doc comment and `_lym/landing/summary.md` name the new cases.
  `lym loom validate-description` passes.

- Gate repair: the doc comments of `TestLintTiersCmd_OverARepository` and `TestLint_UnreadableChangedFileIsAnError`
  are rewritten as one sentence per line.

`lym gate test --tier 0,1` over `internal/tierlint`, `internal/loomcli`, `internal/gateslot`, `internal/lymcwd` and `cmd/lym`
reported no failed test before the gate repair, which changes comments alone.
After the repair, `go vet` ran on `internal/loomcli` and `internal/tierlint`.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW (summary's `tierlint` bullet omits the new skipped directories): fixed.
- fix-consistency, LOW (summary's test list omits the new fixture and error envelope): fixed.
- fix-consistency, LOW (test doc comment omits the unreadable base): fixed.
- fix-proposal, MEDIUM (`_lym` and `.lym` spelled outside `lymdirs`): fixed.
- fix-affected-set, LOW (`Lint`'s read error untested): fixed.

## Disputed

## Deferred

## Rulings
