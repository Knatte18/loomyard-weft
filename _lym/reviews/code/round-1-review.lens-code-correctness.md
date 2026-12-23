```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the code the diff changes.

**List: what I ran, and the result**

Production
- `removeThrough` (`removal.go`)
  - `Local: true, Remote: true` goes to `RemoveLocal`: correct.
  - `Remote && DiscardTaskBranch` goes to `RemoveDiscardingTaskBranch`, with an empty `Rerun` passed through: correct.
  - `DiscardTaskBranch` without `Remote`, and the zero request, go to `Remove`: correct.
  - An error from any call comes back unchanged, as before: correct.
  - A nil topology cannot reach it, because `New`'s closure returns the config error first (`teardown.go:278-284`): correct.

Test code
- `fakeSubstrates.teardown`: correct.
  - `writeClaim` dereferences `*status`, but `settleBoardClaim` never writes nil.
  - `quiet` indexes `quiets[0]`; every row that reaches it scripts one.
- `TestTeardown_CallSequence`: correct.
  - The zero wait gives one probe, and 3 s at a 1 s interval gives four.
  - The failed skip reading, survivors, held driver lock, seize failure, run-lock failure, session-end failure, clear failure and snapshot failure rows all end at the right call.
- `TestRemovePair_ClearStray`: correct. Without the flag the kept-path error returns; a scripted removal error skips `removeStray`.
- `TestEndForCancel`: correct for keep and remove, a busy write lock, survivors, an unreadable record, the driver lock, a hook busy twice, a failed hook and a held run lock.
- `TestEndBeforeSessionDown`: correct for paused, parked with a batten, parked with a strand, landed with a batten, loop, Go driver, wait failure and survivors.
- `TestTeardown_OriginSeams`, with `removeRecorder`: correct for the pause toggle, three owner errors, busy driver, failed removal, wake hold and earlier snapshot.
- `TestSettleClaim`: correct. Every branch of `settleClaim` is reached except the nil status, which `IsRunStatus` handles with the other non-run statuses.
- `TestClaimReads`: correct for Done and Stuck.
- `runFakes.reader` and `TestReadRun`: correct. The unset `taskBranchOnOrigin` is not reached, since batten is never cancelled. The unset `restepped` is passed only in a closure; I did not trace `battenshed.FinalizePastMerge` for when it is called.
- `TestAllAtQuestion`, `TestRunLockHolderPasses`, `TestAwaitRunLockOrPass`, `TestClearWorktreeSandbox`, `TestBattenFollowUp`, `TestHoldRecordsWriteLocks`: correct. The unset `driverPID` in `TestAwaitRunLockOrPass` is not reached, because the step record names the holder.
- Refusal flow
  - Live strand: correct.
  - Run lock held, in both the waiting and the skipped order: correct. Without the early read, a later failure would not wrap `ErrDriverBusy`, so the step would fail.
  - Loop lock held: correct, for the same reason.
  - Driver lock held: **not correct**, see finding 1.
  - Owed landing over both keys and three verbs: correct.
- Removal flow: correct. The draft claim and kept running record, the done claim, the ledger entry, the account row, and the deleted and committed cancelled record each fail if their effect is lost.
- EndSession flow: correct for the teardown's mark, and for the kept claim and dropped record of the gone worktree.

**Findings**

1. **MEDIUM, `design`**, `internal/pairteardown/teardown_integration_test.go:322-334` (`EachHeldLockRefusesAParkedPair`, driver-lock iteration)
   - **Summary:** the step passes even when `probeQuiet` stops reading the Go driver's lock, so nothing in the package's tests guards that reading any more.
   - **Trace with the read at `teardown.go:874` broken to always free:**
     - `waitQuiet` returns quiet.
     - The refusal probe passes and `endOwned` runs; no process is registered in the test.
     - `endOwnedBeforeSession` finds the held lock (`teardown.go:409-417`) and returns `driverLockBusyError`, which also wraps `ErrDriverBusy`.
     - The step checks only `errors.Is(err, ErrDriverBusy)` (line 319) and an untouched session, so it passes.
   - **Consequence in production:** a registered Go driver at work would be ended by `endOwned`, its lock would then be free, and a `RefuseWhenBusy` removal would go on. That is the risk of removing a pair in use.
   - **What guarded it before:** the deleted `TestProbeQuietSeesTheGoDriverLock` asserted `goDriver` and the text "Go driver" (`git show 50dcbeaf6:internal/pairteardown/probequiet_integration_test.go`).
   - **What does not cover it now:**
     - The `goDriver` row in `sessiondown_test.go` scripts the reading through the fake.
     - `BusyRefusalsNameThePairsOwnAnchor` has a live, unparked strand, so its first refusal names the strand.
   - **Fix:** in the driver-lock iteration, also require the message to contain "the Go driver is live" (`teardown.go:676`).
   - I traced this by reading and did not break the line and run the test.

**Tool calls** (6, no throwaway repository created)
1. `removal.go`, `claim.go` and the diff of `removal.go`: my context held only a summary of their bodies.
2. `teardown_integration_test.go`: summarized only, and I needed the exact assertions.
3. `cancel_test.go`, `sessiondown_test.go`, `originseams_test.go` and the rest of `teardown_test.go`: summarized only.
4. `claim_test.go`, `runread_test.go`, `cancel.go`, `busy.go`: summarized only. The output was cut in the middle.
5. The rest of `runread_test.go`, plus the deleted `probequiet` and `removalseams` tests at the base: cut off or absent from context.
6. The remaining changed test files, the first part of `cancel.go` and the `runread_integration_test.go` diff: cut off or summarized only.
