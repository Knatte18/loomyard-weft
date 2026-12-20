```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the F1/F2 change set agrees with its surroundings and covers each finding's set.

Sets left unchecked: none.
- **F1:** the parent's `FailedCaptureError` grep shows two call sites. The verb's (`cli.go:241`) is now asserted, and the child's (`cli.go:320`) is asserted through the child log.
- **F2:** every key `checkResult` returns (`would_pass`, `skipped`, `faults`, `unexpected`, `findings`) now has an assertion in `TestCheckResult` or the integration flow.

Findings:
- **LOW.** Changed text: the `findings` assertion in `internal/driftcli/check_integration_test.go`. The fix updated `_lym/landing/summary.md` to say the verb "prints the findings that name them", but left the twin descriptions in the test file as they were. The doc comment of `TestCheck_PrintsTheUnexpectedCell` still says only "prints the changed cell with its case, old value and new value", and the file header says only "the unexpected cell it prints". Neither mentions the printed findings the test now asserts. Both are still true, just incomplete.

Everything else agrees:
- The subtest comment in the capture test matches the restored check.
- The `doc.go` statement about refusing an already-failed record still holds.
- The summary's line count of 818 matches the `wc -l` output.

Tool calls: none.
