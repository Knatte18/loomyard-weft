# driftcli: cut tests that repeat the drift engine's cases

The `internal/driftcli` integration tests repeated check and capture cases that the `internal/driftengine` tests
now hold, so they are cut down to what the CLI adds: the wiring of the built `lym drift` verbs.
Only test files change.

Test lines in `internal/driftcli` (all `_test.go` files): 888 before, 819 after.

- `check_integration_test.go` keeps one case, a check that prints an unexpected cell and its findings,
  as `TestCheck_PrintsTheUnexpectedCell`.
  The cases for a run before Drift-Expect and for a missing baseline directory are removed;
  `internal/driftengine`'s `check_test.go` covers both rules.
- `TestCheckResultWouldPass` becomes `TestCheckResult`, which also asserts the `skipped` and `faults` fields
  that the check prints.
- `TestCapture_OutlivesCaller` no longer asserts the parts of the refusal text,
  or that the failed record's reason names exit 1, the directory and that nothing was printed.
  `internal/driftengine`'s `capture_test.go` covers both rules.
  It asserts that a refusal opens with the failed record's reason,
  and that the verb does not succeed while reporting a failed capture.
- The integration tests share `writeDriftConfig` and `writeRunStatus` instead of repeating them inline.

To check by hand:

- The refusal of an already-failed capture, in `TestCapture_OutlivesCaller` (`capture_integration_test.go`):
  confirm the assertions cover it.
  The capture can fail before or after the verb reads the record,
  so the refusal text is compared only on a run where the verb refuses.
- The findings output of `lym drift check`: confirm it is tested, in `TestCheck_PrintsTheUnexpectedCell`
  (`check_integration_test.go`), which looks for the case name, old value and new value in `findings`.

## Merge danger

**Door:** two-way
**Blast radius:** `driftcli`
