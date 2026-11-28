```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set lens, checking that the F28, F29 and F30 fixes cover every member of their sets.

Findings left unchecked: none. F27 is a decision finding held for the parent, so I did not check it.

no findings

- **F28:** the query report's field names are now compared recursively, and the three kscreen keys are asserted. Every field the review named is covered.
- **F29:** `recordedExec` no longer answers any hand-written KWin failure. The one remaining `errors.New`, at `runner_test.go:134`, only guards a call that has no recording.
- **F30:** my search found no raw `os.Getwd` added by the branch's Go changes. The other test files that call it are outside the finding.
- **Outside this lens:** `flow_test.go` (around lines 356, 481 and 542) also writes errors by hand into its own seams. The review did not raise this and the fix did not touch it.

Tool calls:
- grep for `os.Getwd` in test files and in the branch diff: my context held only the one site.
- grep for hand-written errors and answers in `kwinplace` tests: I had not seen the other test files.
- `snapshot.go`, the JSON tags and the `apply.js` reads: I needed the full list of fields lym reads.
