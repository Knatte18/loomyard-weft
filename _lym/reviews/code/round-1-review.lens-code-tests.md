```yaml
lens: code-tests
outcome: reported
```

I reviewed the tests of the diff (lens code-tests): for each behaviour the diff adds or fixes, I looked for the test that would fail if it broke.

**Per critical behaviour, the test that pins it:**
- **farmserve leaves `GOTMPDIR` out of a Go run's environment.** Two tests pin it, at different layers:
  - `TestRunSettings/GoCachesLieInTheRamRootAndTempDirectoriesFollowTMPDIR` checks the `unset` list (`internal/farmserve/language_test.go:92-99`, `:125-129`).
  - `TestRunnerMode` checks what the command actually receives, with `GOTMPDIR` in its must-be-absent list (`internal/farmserve/runner_integration_linux_test.go:251`).
  - Both tests existed before the diff and were only changed, so neither is a new narrow test.
- **A child within the memory cap runs, and one over it is ended, on a host that limits the data segment.**
  - `TestRunMemoryCapped`, all three rows (`internal/proc/memorycap_test.go:57-60`).
  - The `hogMaxProcs` environment entry is used by every row through `memoryHog`.
- **testcover marks a hoarding stand-in as memory-capped under the data-segment limit.**
  - `TestRunAlone/MemoryCapped` (`internal/testcover/runner_test.go:176-178`).
  - The `standInMaxProcs` entry reaches every stand-in through `standIn`.
- **A cancel that comes before the tied handle exists kills the child's process group (`internal/gaterun/child.go:81-86`).** No deterministic test pins it.
  - `TestRunAttempt/CallerCancelEndsTheAttempt` (`internal/gaterun/attempt_integration_test.go:92`) cancels when the first output arrives.
  - That output comes after the child has started, so the cancel lands between the start and `tied.Store` only under load.
  - The change description says 40 idle-farm runs all passed before the fix.
  - So the row passes with the new branch removed on any host that is not loaded.
- **A failing row of `TestRunMemoryCapped` reports the child's stderr.** This is diagnostics only and nothing relies on it, so it needs no test.

**Narrow tests the diff adds:** none. Every change is a new row field, an assertion or a constant inside an existing table test.

**Findings:**

1. **LOW · design · `internal/gaterun/child.go:81-86`.** The group kill for a cancel before the handle exists has no test that fails when it breaks.
   - **Why it counts:** the race broke before; the change description reports a loaded farm run that took 10.07 s and left one process carrying the row's marker. The only row that reaches the branch does so only under load.
   - **Evidence:** `internal/gaterun/attempt_integration_test.go:92` (cancel on the first output, which comes after the start); `internal/gaterun/child.go:79-87`.
   - **Severity:** the rubric caps this kind of finding at MEDIUM. I rate it LOW, because the existing row does catch the break under load and a deterministic test would need a seam that does not exist yet.
   - **Fix:** one possible seam is a start hook in `RunTiedChild` that runs between `proc.StartTied` and `tied.Store`, so a test can fire the cancel inside the window. The hook would carry a shell child that holds the pipe, and the test would assert that no process carrying the marker is left and the elapsed time is far below the wait delay.

**Tool calls:**
- Read `internal/gaterun/attempt_integration_test.go` lines 60–175 and grepped for `RunTiedChild` tests. My context had only the row's line; I needed the harness to see when the cancel fires.

No throwaway repositories created.
