```yaml
lens: code-tests
outcome: reported
```

Lens code-tests: for each critical behaviour the diff adds or fixes, the test that pins it, or none.

**Critical behaviours and the tests that pin them**

1. **A skip that names Landlock or the user bus counts as a tool skip.** Pinned by `TestCounters`, the row "a test that skips because a program is not on PATH or a host capability is missing…" (TestF and TestG) at `internal/gatecli/counters_test.go:224-240`.
2. **A passing farm run with a tool skip runs only the skipped test here, narrowed to its package and selected with `-run '^(…)$'`, and the tier passes.** Pinned by the new row of `TestFallbacksOverAScriptedFarm` at `internal/gatecli/farmroute_integration_linux_test.go:278-283`. That row checks the move line, one local attempt, its targets and args through `wantLocalRun`, and one `passed` record.
3. **A failure of the moved tests fails the tier** (`runSkippedHere`, `internal/gatecli/farmroute.go:327-334`). If this broke, the farm's green would hide a failing test and wrong code would land. None: no row has the local run of the moved tests fail.
4. **A moved test that cannot run here, or skips here too, keeps the tier's pass from being carried.** This covers the `cause != ""` branch at `farmroute.go:315-324` and `toolSkips = again.toolSkips` at `farmroute.go:326`. If this broke, a later call would carry a green that never ran the skipped test, which is the failure in issue #420. None. The new row does not assert `end.toolSkipped`, and the runner checks the green record only under `overBudget` (`farmroute_integration_linux_test.go:494-497`). No row reaches the no-slot, refusal or build-failure branch either.
5. **An upkeep call with no `--host` still lets the skips stand, and a skip for a program the farm carries still fails the run.** Pinned by the existing rows of `TestFarmRerunCause` (`farmroute_test.go:240-513`) and `TestFailOnCarriedToolSkips` (`farmroute_test.go:291-522`), with the wording updated.
6. **A tier that cannot select tests, or has no `{args}`, is still rerun whole.** No test. This is not critical: if it broke, the tier would fall back to the old whole-tier rerun, so it is no finding.

**Test economy:** the diff adds one row to the existing fallback table and extends the existing `TestCounters` row. It adds no narrow test that a broad one could hold.

**Findings**

- **MEDIUM, design.** Location: `internal/gatecli/farmroute.go:327-334` (`runSkippedHere`).
  - Summary: nothing tests that a moved test which fails on this machine fails the tier. Every fallback row's local rerun of the moved tests passes, and the record loop asserts `Failed == 0`.
  - Fix: add a row to `TestFallbacksOverAScriptedFarm` whose `piece` makes `TestNeedsUV` fail, and want records `{"failed"}` and a nonzero `end.code`.
  - Evidence: `farmroute_integration_linux_test.go:278-283` and `:523-525`.
- **MEDIUM, design.** Location: `internal/gatecli/farmroute.go:315-326` (`runSkippedHere`).
  - Summary: nothing tests that the pass is not carried when the moved tests could not run here, or skipped here too. The new row never asserts `end.toolSkipped` or the green record, so a change that cleared the farm's skips on these paths would carry a green that never ran those tests.
  - Fix: in the fallback runner, assert `end.toolSkipped`. Add one row whose local run skips `TestNeedsUV` again (or cannot take slots, via `noLocalSlots`) and want `toolSkipped` true.
  - Evidence: `farmroute_integration_linux_test.go:472-474` checks `end` without `toolSkipped`, and `:494-497` checks the green record only under `overBudget`.

Tool calls:
1. Grepped the gatecli tests for the move's lines, symbols and record expectations, since the manifest named no test of `runSkippedHere`'s branches.
2. Read `farmroute_integration_linux_test.go:436-530` to see what `runFallbackCase` asserts about `end`, the records and the green record, since the diff showed only the hunk it changed.

I created no throwaway repositories.
