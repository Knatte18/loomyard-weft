```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the board entry's goal points (the code-scope lens).

**Decisions** (board entry `## Goal`, `## What to do`; the record has no `Added after Discussion` entries):
- G1: find which run left `reedcli` servers and panes alive after its run directory was gone, when its own end-of-package scan should have killed them.
- G2: make the leftover scan tell a process of an earlier, deleted directory from one of the current run, and report it as a machine finding instead of failing the package.

**Changes and their trace:**
- C1: `procStartTicks` in `internal/testkit/tmuxkit/proc.go:87-99` reads the start time. Traces to G2.
- C2: three linked edits that settle which processes count as an earlier run's, tracing to G2:
  - `Main` reads `runStart` (`tmuxkit.go:137,142,154`).
  - `leftovers` marks a process `earlier` when it started before `runStart` (`tmuxkit.go:246-264`, field at `:242-243`).
  - `afterRun` waits out the grace period only for this run's processes, kills the earlier ones and reports them as machine findings (`tmuxkit.go:168-196`).
- C3: the package doc (`tmuxkit.go:34-36`) and the `afterRun` and `leftover` doc comments (`:157-167`). Forced by C2, since the old text would be stale.
- C4: the existing `afterRun` callers now pass `runStart` 0 (`tmuxkit_test.go:109`, `tmuxkit_unix_test.go:185`, `tmuxkit_integration_linux_test.go:123`). Forced by C2's signature change.
- C5: the new test `TestAfterRun_ProcessOfAnEarlierRun` (`tmuxkit_integration_linux_test.go:167-209`). Traces to G2, as its test.
- C6: the rule statement added to `pattern/PATTERN-test-isolation.md:98-100`. Forced by C2: it is the repository's rule document for this scan.
- C7: commit 77134c73e re-wraps the comments of C3 at sentence boundaries. Forced by C3.

No change traces to nothing.

**Decisions and what builds them:**
- G2: C1, C2 and C5, with C3, C4, C6 and C7 as forced edits.
- G1: no change in the diff. Only the change description answers it, in `_lym/landing/summary.md:6-18`.

**Findings**

1. Severity: LOW. Class: `scope`. Location: `_lym/landing/summary.md:16-18`, together with the diff as a whole.
   Summary: goal point G1 is answered with a general mechanism, not the run it asks to find.
   - The description says the `reedcli` processes "came from such a binary of an earlier run". That binary was killed before its sweep, and the run directory's name was reused.
   - It then says "Which earlier run was killed is not recorded anywhere the report kept." It names no candidate run and gives no evidence that a `reedcli` binary was killed: no timeout and no signal source. It only infers the cause from the start-time model.
   - Nothing in the diff makes the culprit findable next time. The new machine finding (`tmuxkit.go:189`) names the pid, cwd and argv, but not the earlier process's start time or age. Those would let an operator match it to a killed gate run.
   - The fix keeps G2's outcome, a correct verdict, for a cause that is still unconfirmed. Either the description should state plainly that G1 is answered only as far as the mechanism goes, or the finding line should carry the earlier process's start time so the next sighting can be traced.
   - Evidence: `summary.md:16-18`; the decision record's `## Goal`, "Find which run left `reedcli` servers…" (`decision-record.md:35`); `tmuxkit.go:189`.

Tool calls: none. My inherited context already held the diff pieces, the decision record, the summary and the commit log.
