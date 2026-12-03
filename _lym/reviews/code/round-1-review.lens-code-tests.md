```yaml
lens: code-tests
outcome: reported
```

Task: review the tests of the diff through the code-tests lens (critical behaviours, how much of each the tests pin, and test economy).

**Per critical behaviour, the test that pins it**

1. `stopOrch` records the run's stop before it removes the strand. This is the bug fix.
   - `TestStop` in `internal/orchcli/cli_test.go:618-680` pins it through a fake `recordStop`. It checks the record runs before the removal (`wantOrder`), that a failed record still removes the strand, and that no record is made when the orch state names no strand.
   - The wiring `c.recordStop = c.runner.RecordInterruptedStop` (`internal/orchcli/cli.go:265`) is pinned by no gated test. Only the tier3 smoke tests run `orch stop` on the real wiring (`smoke_cycle_test.go:187,228`), and no gate runs tier3. See finding 2.
2. `RecordInterruptedStop` records the run as stopped and interrupted and leaves the strand alone. `TestRecordInterruptedStop_KeepsTheRunDirThroughTheSweep` (`internal/shuttleengine/stop_test.go:256`) pins it.
3. A guid with no run record is no error. The same test pins it.
4. The `stopRecorded` split into `recordStop` plus removal must keep record-then-remove, and a failed record write must leave the strand untouched. The existing tests still pin both: `TestStop_RecordsTheStopBeforeRemovingTheStrand` (`stop_test.go:49`) and `TestStopStrand_UnrecordableStopRemovesNothing` (`stop_test.go:154`).
5. A stopped, interrupted record is kept by the sweep. `TestSweepOrphans_AgeGuardAndLiveGuid` already pinned this before the diff, through its `interrupted-run` row (`internal/shuttleengine/rundir_test.go:331,343`). The new test pins it again (finding 1).
6. `start` sets the run `ResumeRunDir` names aside once the resumed session is up. The added assertion in `TestRunner_Start_SweepKeepsTheResumedRunDir` (`run_test.go:1161`) pins it. No test pins that a failed resume leaves that run alone. That is a single branch and nothing critical rides on it, so it is no finding.
7. The `completionsignal_enforcement_test.go` change renames the audited key `stopRecorded [Errorf]` to `recordStop [Errorf]` and keeps the count at 1. The `Errorf` return moved with the record write, so no check is loosened. No finding.
8. The `testmain_integration_test.go` `SeedHome` change is test setup, not an assertion. No finding.

**Findings**

1. **LOW, consistency** – `internal/shuttleengine/stop_test.go:281-287`. The sweep half of `TestRecordInterruptedStop_KeepsTheRunDirThroughTheSweep` duplicates the `interrupted-run` row of `TestSweepOrphans_AgeGuardAndLiveGuid`.
   - That row seeds a stopped, interrupted record with a session and asserts the sweep keeps it (`rundir_test.go:322-345`).
   - The new test's outcome and `Interrupted` assertions (`stop_test.go:274-276`) already pin the record the sweep reads.
   - Fix: drop the `sweepOrphans` call and its assertions from the new test.
2. **LOW, design** – `internal/orchcli/cli.go:265`. Nothing a gate runs catches the loss of the wiring that delivers the fix.
   - `TestStop` replaces `c.recordStop` with a fake.
   - `stopOrch` skips a nil `recordStop` silently (`internal/orchcli/stop.go:118`).
   - So if the wiring line were dropped, the bug would come back with every tier0–tier2 test still green. Only the tier3 smoke tests run `orch stop` on the real wiring, and no gate runs them.
   - Fix: assert in an existing tier1 test that calls `wireCLI` (`moveaccount_integration_test.go:100`) that `c.recordStop` is set. Or drop the nil guard, so `newTestCLI` must supply a recorder and a missing one fails loudly.

Tool calls:
- grep of the test names in `stop_test.go` and `rundir_test.go`, the interrupted sweep rows, the orchcli tests that reach `wireCLI` or `stop`, and the `ResumeRunDir`/`NoResume` assertions. My context had none of the existing test inventory.
- read of `rundir_test.go:300-368` and grep of the tiers of the orchcli smoke and integration tests, to confirm the sweep row's assertion and which tiers exercise the real wiring.

I created no throwaway repositories.
