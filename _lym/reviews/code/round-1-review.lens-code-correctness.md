```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over `74737dc46..HEAD`. I read the code and traced it by hand; I ran no tests.

**List: branch or test, case run, result**

*Production: `runQueueUpkeep` (finalize_queue.go:21-34)*
- Nil `Queue`: returns nil. Correct.
- No move mark: `Backstop` returns `0, nil`, then `Prune` runs. Correct.
- `Backstop` fails (`ParentHolds` errors): the error is wrapped with `%w`, `Prune` is skipped and the mark is kept for a retry. Correct.
- `Prune` fails after `Backstop` succeeded: the error is wrapped, and landed outcomes already written stay. Correct.
- A dead run's entry that a dead mover had landed: `Backstop` sets it landed first, so `Prune` keeps it. The order is right.
- Both callers (finalize.go:547, finalize_mergedbeam.go:46) hold the lock, and their defers free it on the error. Correct.

*Rewritten or added tests*
- `TestVerifyGate_PassesOnlyATreeTheVerifyPassed`: ran a pass, a skip, a rerun that passes, repeats or errors, a config refused twice, budget beside a flaky failure, an unknown status and an unreadable command (no verify call). Each row reaches its branch. Correct.
- `TestLeadBatch`, row `PrefixRunsTheWholeGateWhenTheProbeFailsOnAnotherTest`: `TestOther` is not a probed test, so `repeatsFailure` answers false and the whole gate runs. Correct.
- `TestTakeBatchEntries` and `TestLeadDecision`, remaining rows: correct.
- `TestFinalize_StaysOutOfBatchesWhileItWaitsBehindQueuedRuns`: the unjudged change stands behind `other`, sleeps once, then lands alone. It fails if the wait is removed. Correct.
- `TestFinalize_PreVerifies…`, 4 rows, including the refused gate: correct.
- `TestFinalize_MergesWithNoLock…`, 2 rows: correct.
- `TestFinalizeVerify_DirtyTreeHalts`: check 6 is the check after the retry's merge-in (2 lock-free checks, 3 in the first pass, then the retry's second). Correct.
- `TestFinalizeVerify_FailureRecord`: both rows reach the record write. Correct.
- `TestFixerRun_Outcomes`, 9 rows and the ancestry error: correct.
- `TestParentGuard_Ensure…`, free lock and held lock: correct.
- `TestFinalize_NarrowsTheGateToTheDiff`, nil `changed` and beam rows: correct. Narrowing is refused whenever `BeamRecord` is wired, so returning `false` from it does not matter.
- `TestFinalize_GateAndFixer`, remaining subtests: correct.
- `TestRunAheadAlign`, remaining subtests: correct.
- `TestFinalize_LockRecheckAndLanding`, new subtest "a landing that ends in an error frees the lock": **not correct**, see finding 1.

**Findings**

1. **MEDIUM, class `design`**, `internal/landingshed/finalize_recheck_test.go:74`
   - **Summary:** the new subtest never takes the parent lock, so it cannot fail when an errored landing leaves the lock held.
   - **Trace:**
     - `Deps.Reconcile` fails on every call.
     - `Call` reaches `mergeUnlocked` before `landUnderLock`, and `mergeUnlocked` runs `ownerChecks` with no lock held.
     - `ownerChecks` calls the reconcile and returns `&ending{err: err}` (finalize_owner.go:61-65), which ends the call.
     - `guard.ensure` in `landUnderLock` is never reached, so `requireNoLock` passes on a lock nobody took. Deleting the deferred `guard.release` would leave the subtest green.
   - **Effect:** the change description's claim that this test "now also checks that a landing that ends in an error frees the lock" is not true. The deleted `guardedrows_test.go` row used the same always-failing reconcile, so it had the same gap.
   - **Fix:** let the first reconcile succeed and fail the second, which is the owner check under the lock. Also assert that the lock was held when the failing call ran.
   - **Evidence:** finalize_recheck_test.go:74-85; finalize.go `Call` (the `mergeUnlocked` step precedes `landUnderLock`) and `mergeUnlocked`'s `ownerChecks` call; finalize_owner.go:53-65. The row "a run origin ended" in finalize_unlocked_test.go:146-151 shows the same early stop, with no merge made.

No other finding.

**Tool calls (6)**
1. `verifygate_test.go`, `parentguard_test.go`: the context held only a summary of the rewritten tables.
2. `finalize_stand_test.go`, `finalize_preverify_test.go`, start of `landing_fixture_test.go`: same reason.
3. `landingqueue` `Backstop` and `Prune`, and the caller in `finalize_mergedbeam.go`: callees and second caller of the changed function, not read before.
4. `mergeUnlocked`, `ownerChecks`, the old reconcile row and the rest of the fixture: needed to trace the new recheck subtest.
5. `finalize_gate_test.go` lines 1-420: the context held only a summary.
6. `finalize_gate_test.go` from line 421: same reason.

I created no throwaway repository.
