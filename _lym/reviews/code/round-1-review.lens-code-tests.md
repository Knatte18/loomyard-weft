```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each critical behaviour the diff adds or fixes, find the test that would fail if it broke.

**Per critical behaviour, the test that pins it:**

1. **A tier's shell starts under a 1-byte soft core limit and keeps the hard limit** (the bug fix that stops the crash handler waking). Pinned by `TestTierAndBuildShellsRunAtLowPriorityWithCoreDumpsOff`, rows `ATiersShell` and `ATiersShellByDefault` (`internal/gatecli/tierrun_spawn_test.go:352-364`). Removing `limitCoreDumps()` from `NewShellChild` would leave the soft limit at 0, and the row would fail.
2. **The build's shell starts under the same limit.** `TheBuildsShell` row pins it, but only weakly: the limit is process-wide, so a build path that stops using `NewShellChild` would still pass once any other caller in the same process has set it. See finding 1.
3. **The red-first build shell (`redfirstcheckout.go:314`)** goes through the same `NewShellChild` as items 1 and 2. No separate test, and none needed.
4. **The new `calls` list in the report:** summing over tier runs, earliest start, ordering by start then id, the slug and since filters, and leaving out abandoned and no-verdict records. All pinned by `TestGateReport` (`internal/gatecli/report_test.go:27-176, 182-214`), through rows in the existing broad table. No narrow test was added.
5. **A call's counts stay readable after its worktree is torn down.** This comes from records being stored in the hub's gate run directory (`runLogDirOf`), which the diff does not change. No test needed.

**Findings:**

1. **MEDIUM · design · `internal/gatecli/tierrun_spawn_test.go:281-283, 310-312`**
   - **Summary:** The test lowers the whole test process's soft core limit to 0 while running in parallel with other tests, and its doc claims "it touches no other test's state, since no test relies on that limit". That claim is false.
   - **Why it matters:** `TestExitCodeOf` (`internal/gatecli/exitcode_integration_test.go:31-38`) is tier 1, runs in parallel in the same package, and kills shells directly with `exec.Command("sh", "-c", "kill -SEGV $$")` and `kill -ABRT $$`, without going through `NewShellChild`. Under a gate run, the test process inherits the 1-byte limit from the tier shell. That holds until this test sets it to 0. Any of those shells forked between this test's `Setrlimit` and its rows' first `NewShellChild` call (the rows are parallel, so they wait for slots) runs under 0. Each such shell then wakes systemd-coredump and the crash handler again: the SEGV/ABRT pair of `dash` dumps the board entry reports.
   - **Fix:** Don't lower the process-wide limit in a parallel test. Or run the test non-parallel and restore the limit with `t.Cleanup`. Or make the assertion independent of the inherited value some other way.
   - **Evidence:** `internal/gatecli/tierrun_spawn_test.go:284-312`, `internal/gatecli/exitcode_integration_test.go:17-38`.
2. **LOW · design · `internal/gatecli/tierrun_spawn_test.go:342-364`**
   - **Summary:** No row proves that its own spawn path set the limit. The limit is process-wide, and the other parallel callers of `NewShellChild` in the package set it to 1 too.
   - **Why it matters:** If `build.go` started its shell without `NewShellChild`, `TheBuildsShell` would still pass whenever the tier rows, or any other gatecli test that spawns a tier, ran first. The doc's promise that "a limit it already held never satisfies the rows" holds only at the moment of the `Setrlimit` call.
   - **Fix:** Read the limit inside the process the spawn path starts, after first resetting the test process's limit in the same serial step. Or state the weaker guarantee in the doc.
   - **Evidence:** `internal/gatecli/tierrun_spawn_test.go:280-283, 318-336`.

**Not findings:**
- The removed command-line (prelude) assertion is not a loosened check. The prelude itself is gone, and the core-limit assertion takes its place.
- `wantCoreLimits` uses `min(1, Max)`. That is the spec's literal 1 bounded by the hard limit, not the code under test being called.

Tool calls: none. My context already held every file this lens needed.
