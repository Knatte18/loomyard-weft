```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the fixes for F1–F3 cover every member of each finding's set (callers, tests, sites).

Findings left unchecked: none.

no findings

- **F1:** `RecordInterruptedStop` has one production caller, `stopOrch`, which logs a returned error. The new return has its audit entry and justification, and the `doc.go:145` mention still holds. `StopStrand` (`stop.go:166`) still removes the strand on any `FindRun` error; the fix did not touch or reach it, so it is only a note.
- **F2:** the assertion sits in one of the integration tests that call `wireCLI`, and pinning the single wiring line at `cli.go:265` needs no more.
- **F3:** nothing under `internal` or `docs` still names the old test. The other `sweepOrphans` test calls cover other behaviour.

Tool calls:
1. Grep for `FindRun(`, `findRunByStrand(` and `RecordInterruptedStop`: the context had no list of all `FindRun` sites, and the recorder references predated the fix.
2. Grep for `wireCLI(` and `recordStop` in `internal/orchcli`: the context did not show which tests call `wireCLI`.
3. Grep for `sweepOrphans(` and the old test name: the context had no list of sweep test sites after the rename.

I created no throwaway repositories and committed nothing.
