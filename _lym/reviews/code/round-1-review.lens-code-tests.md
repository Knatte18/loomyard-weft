```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. I checked which test pins each critical behaviour the diff adds or moves, and looked for narrow or tautological tests among the new ones.

**Critical behaviours and the test that pins each**

1. **A call's exit code and its failed-run labels, built from its run ends** (`callFailures.addRun` and `addLint`). A wrong code would report a red call as green.
   - Pinned by `TestCallFailures_NameTheFailedRunsAndKeepTheFirstFailuresCode` (`run_test.go`). Its rows cover the first failure's code, the build named once, a lint step alone exiting 1, and the crash closing line.
2. **A halted call is never green** (`haltExitCode`).
   - Pinned by `TestHaltedAndStoppedCalls_ExitAndSayWhatDidNotRun/HaltExitCode`, row `ARunThatPassedStillExitsOne`.
3. **A runner's call ended by a signal or a lapsed lease is recorded as abandoned and non-zero** (`callExit`).
   - Pinned by `TestDetachRun_CallExit` (`detachrun_test.go`), including the row where the signal outranks a lapsed lease.
4. **The lease keeps the latest deadline, so a short call cannot abandon a long call's run**, which would lose run state (`writeLease`).
   - Pinned by `TestDetachRun_WriteLeaseKeepsTheLatestDeadline` (`detachrun_test.go`).
5. **The guard step drops only the watched guard tests that the changes leave alone.** A wrong drop would skip a guard and let wrong code land (`dropUnconcernedWatched`).
   - Pinned by `TestDropUnconcernedWatched` (`scope_test.go`), with rows for the root module, a nested module and unread changes.
6. **A tier that leaves a stray file fails with exit 1.** The deleted tier-0 test's assertions survive verbatim.
   - Pinned by `TestRunTierStrayFiles`'s `runGreenAware` step (`strayfiles_integration_test.go:197-203`). That step now runs inside a flow rather than at tier 0, but the assertion is unchanged.
7. **The green record and carry, which must never carry over a red tree.**
   - Pinned by `TestGreenRunRecordPass` (`green_integration_test.go:17`) and the green-carry flows that the change description lists.
8. **The front's exit poll through `AwaitAnyEvery` and the slot-poll seam.** A break would leave a call hanging or with the wrong exit.
   - Exercised by the detached-run flows that set `helperSlotPollEnv` and `helperPollEnv` (`detachfront_integration_test.go:52-59`, `test_integration_test.go:201-203,1578,2615`). Production keeps 1 s and the pool's default of 2 s, so neither seam changes behaviour outside tests.

No critical behaviour lacks a pinning test.

**Findings**

1. **LOW, consistency, `internal/gatecli/run_test.go` (row `ACrashAloneClosesWithTheRunnerCrashLine`): one row's expected value comes from the helper the code under test calls.**
   - The row's `wantClosing` is `gateslot.RunnerCrashLine("tier6 (exit 134, SIGABRT)")`, and `unjudgedRuns.closingLine` builds its output through that same helper (`closing.go`, the `closingLine` switch). So the row checks only the joined argument, never the line's wording.
   - Fix: write the expected crash line as a literal.
2. **LOW, consistency, `internal/gatecli/farm_test.go` (`TestFarmStatusNamesTheHoldOfTheFarmsQueue`, about lines 131-178): a real listener starts per row to check one field the new pure function now owns.**
   - That test starts a listener for each row only to check the `hold` field.
   - The diff adds `farmStatusOf` and the tier-0 table `TestFarmStatusOfARecord`, which builds the same answer from a `farmlisten.State` with no listener, yet has no hold rows.
   - Fix: make the two hold cases (present and absent) rows of `TestFarmStatusOfARecord`, and drop the listener-per-row test.

Tool calls:
1. I read the deleted `strayfiles_test.go` at the base, searched `gaterun` for stray-line rows, and searched the tests for the poll seams. My context lacked the deleted file's body and the integration pieces that wire those seams.
2. I searched `strayfiles_integration_test.go` and `green_integration_test.go` for the surviving stray-file and green-record assertions. Those integration pieces were not in my context.
3. I read `farm_test.go` lines 100-180 and searched for the `gateEnv` tests. My context did not hold the existing farm status test that the new tier-0 test could absorb.

I created no throwaway repository.
