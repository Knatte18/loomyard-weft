```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff (every function or branch it adds or changes).

**List (function or branch, case run, result)**

Production:
- `judgeHoldWrite` / `WriteHold`: no holds; another machine's hold after one of ours; same kind and subjects; a former machine name. Correct, same order and early return as before.
- `owedEntryStands`: entry absent, equal, and later `FirstOwed` or `LastAttempt`. Correct.
- `syncStepProgressed`: (false, 0) and (false, 1). Correct.
- `splitStrandListing` / `strandListing`: no open issues (`reads` nil, `waiting` empty); `recordVerdicts` fails. Correct.
- `importNextStep`: recorded and tented (recorded wins); tented with 0 recorded. Correct.
- `closeRefusal` / `intakeClose`: a pull request, a closed issue, an open issue. Correct.
- `judgeRunSettingsCaller` / `refuseRunSettingsCaller`:
  - Inputs: no slug; triage; a task session with and without a profile-only change; sandbox check errors or says no; two links with the second outside the beam; `BeamUnder` or `ParentBeamOf` errors.
  - Result: correct. Read order and errors match the old code, and each loop pass adds one fact, so it ends.
  - The `agentname.Parse` error branch in the parent-beam read cannot fire, because the judge already parsed the same name. It changes no behaviour.
- `judgeSenderTented` / `senderTented`: off Linux; namespace read fails; strand listing fails; no tenting seam; launch record read fails. Correct, same warnings.
- `judgeTentedSend` / `refuseTentedReceiver`: untented sender (no read); `readStrands` fails; untented strand (`wayForward` called only here). Correct.
- `judgeSlackBudget` / `spendSlackBudget`: a new day; an exact fit; first and repeat refusal. Correct.
- `deliveryAction` / `probe`: an inject held back under another sender's hold, with and without hooks; an empty snapshot. Correct.
- `judgeHookWake` / `wakeHookStrand`:
  - Inputs: empty set; belled set; `Idle` fails; a turn in progress after a ring (marked answered, then the waiter-end read on the next pass); waiter end zero.
  - Result: correct. `facts.mark.answered` keeps the second pass equal to the old local variable.
- `checkHoldRequest`, `refuseUnhookedInterrupt`, `interruptRefusalError` and the moved body and line checks: each refusal kind; the wrapped cause is preserved. Correct.
- `pastMachineRetention`: exactly at retention. Correct.
- `failingWindow` / `retryOrGiveUp` / `givenUp`: a new key; the same key at the window's end. Correct.
- `owedAfterFailure` / `attempt`: an API refusal, a rate limit, a transport error. Correct.
- `refusalDrops`: 4 and 5. Correct.
- `relayLockWait`, `firstReadOutcome`, `forwardedToEnsure` / `ensureForwardedChannels`: no recorded state; the accepted sentinel; an unreadable orch name; an archived channel. Correct, error join order unchanged.
- `cmd/lym` ratchet and allowlist entries: nothing to run.

Test code (shared state, order, parallelism):
- `TestSyncFlow`: the steps' carried-over dirty and ahead state. Consistent.
- `TestConcurrentWriterFlow` and `TestPushReplayFlow`: the `t.Setenv` rows run serially under a non-parallel top level. The replayer registration is once per process and never restored. Correct.
- `TestIntakeFlow`: parallel rows share issue slices and seed maps. The fake inbox only reads `issues`, and `store.go` and `board.go` never write into `fields`. No race.
- `runVerbRows`, `newTestBoard` and its options: correct.
- `TestCreelCLI` shared-hub steps: each sets its own strand list and env is scoped to the subtest. Correct.
- `newEnv(withFlagDir)`, and the new tier0 tables: correct by reading.

**Findings:** none. I found no wrong result, swallowed or misreported error, or inconsistent state. I ran the cases by reading the code, not by executing it.

Tool calls:
1. Read `fakeInbox` in `intake_test.go` and `boardkit.InstallReplay`: the diff showed neither, and parallel rows depend on whether they mutate or restore shared state.
2. Grepped `store.go` and `board.go` for writes into the upsert map: rows share seed maps, and the manifest did not cover those functions.
