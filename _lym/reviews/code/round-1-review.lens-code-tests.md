```yaml
lens: code-tests
outcome: reported
```

Task: review the tests of the diff (code-tests lens). For each critical behaviour, find the test that would catch its break, and flag narrow tests that one broad test could hold.

**Critical behaviour → test that pins it**
- A timeout, process cap or memory stop forces a failing exit, so a stopped run never reads as a pass: `gatecore.TestForcedExit` (run_test.go:132). The rows cover timeout over 0 and over 137, cap and memory over 0 and over a failing code.
- A pass is recorded only for a clean, finished run, and partial or never-carried passes are not recorded (green record integrity): `TestRecordsPass` (green_test.go:135) and `TestEntryForPass` (green_test.go:184), which has rows for NoCarry, Partial, guard step, carried-package cover and a non-Go scoper. The live round trip is in `TestGateTest_ScopeFlows`.
- An inert-only change carries over a whole ancestor's pass: `TestCarriesOverInert` (green_test.go:97), plus the inert-carry step of `TestGateTest_ScopeFlows`.
- The Finalize key stands only on a pass of its exact tree, and a key that opts out reuses nothing: `TestOpenGreen` (green_test.go:59).
- The runner's exit: a signal or passed lease marks the run abandoned, and a signal outranks a passed lease: `TestCallExit` (detachrun_test.go:67).
- A replay marks the run delivered only after a full copy, and a run's own 75 exits 1: `TestDecideReplay` (detach_test.go:263) and `gatecli.TestFrontReplay_DeliveredMark`, including its StdoutWriterFails and RunsOwn75 rows.
- The stray-line kill hits only a dead card-verify runner's recorded group: `TestEndsStrayLine` (detach_test.go:165), plus the card-line kill step of `TestGateTest_DetachedRun_FrontLifeCycle`.
- The lease keeps the latest deadline, and an absent or reached lease has lapsed: `TestLeaseDeadline` and `TestLeaseLapsed` (detachrun_test.go:13 and :41), plus `gatecli.TestDetachRun_LeaseFile`.
- The scope fold, its guard merge, and the whole versus narrowed decision (a wrong scope lands untested code): `TestFoldGroup` and `TestFoldGoScope` (scope_test.go:363 and :433), `TestGroupTiersByBase`, `TestNoneScopeShares`, `TestTier0BaseShares` and `TestDiffOnlyShare`.
- The `//lym:only` partition and marked-scope narrowing and refusals: `TestPartitionOnlyTests` and `TestPlanMarkedScope` (marked_test.go:16 and :109). The target-form rows of the deleted `TestMarkedTargets` all moved here.
- The guard step's packages and `-run` words: `TestGuardStepArgs` (run_test.go:264).
- A failed shared build blocks the tiers that opt in: `TestPlanBuild` (run_test.go:180), plus the blocked-record step in `TestGateTest_FailureAndObserverFlows`.
- A killed test binary counts as a failure: the new `TestCounters` row (counters_test.go:310).

No critical behaviour lacks a test.

**Findings**

1. **LOW, consistency.** Location: `internal/gatecore/status_test.go:15`, `:52`, `:83`. `TestStatusHeld`, `TestStatusWaits` and `TestStatusEnvelopes` are three narrow tests over one status rendering. One table test of the `lym gate status` objects could hold them, as rows over the holder, wait and envelope cases. Evidence: status_test.go:15–117, three top-level tests with two or three rows each.
2. **LOW, consistency.** Location: `internal/gatecore/detach_test.go:295`. `TestPhaseText` is a per-helper test that the public-surface `TestDecideGoing` (detach_test.go:319) already covers. Its rows pin the same phase texts: "starting", "running tier0", "slots tier0" and the card-line "slots true". Only the state + tier + line and all-empty rows are its own, and they fit as rows of `TestDecideGoing`. Evidence: detach_test.go:295–317 against :319–403.

Tool calls:
1. Grepped the gatecore and the remaining integration test function names and the decision-test sites: the manifest had file sizes but not the test lists.
2. Read the bodies of `TestPlanMarkedScope`, the status tests, `TestDecideReply`/`TestDecideReplay`/`TestPhaseText`/`TestDecideGoing`, `TestForcedExit`, `TestEndsStrayLine`, `TestEntryForPass` and the lease tests: the manifest read the gatecore production files, not their tests.

I created no throwaway repository.
