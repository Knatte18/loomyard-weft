```yaml
lens: code-correctness
outcome: reported
```

**Lens: code-correctness.** I ran each changed function and branch on a concrete input:

1. `landingHalt` (`internal/landingshed/stuck.go:63`): a cancelled ctx gives `end.err` set and `Halt` false, so no kind is set. A live ctx with kind `""` halts with no kind. Correct.
2. `gateHaltKind` (`internal/landingshed/verifygate.go:659`):
   - With `MemoryPressure` and `RunnerCrash` both set, it returns memory-pressure. That is the same precedence `UnjudgedStop` uses (`internal/verifytree/verify.go:132-140`), so the kind and the reason text agree.
   - `BudgetFindings` with `OtherFailuresStand` returns `""`, but `checkResult` does not halt on that result (`verifygate.go:398`), so no halt reaches it.
   - `CarriedBudget()` after a flaky pass is `BudgetOnly`, which gives budget-only.
   - Correct.
3. `checkResult` halting paths in Parent-Align (`parentalign.go:203-204`), Finalize `gateAndFix` (`finalize.go:1271-1272`) and the batch's lead and bisect (`finalize_batch.go:346`, `397`): every halting result is `Unjudged` or `BudgetOnly`, so the kind is never empty. When `checkGate` skips on an up-to-date merge, it returns a zero result that does not halt. Correct.
4. `fixerOutcome.haltKind` (`fixerrun.go:301`): every `fixerEnd` maps to a kind. Escalate with `escalateJudgedFirst` maps to `""`. Gate-halt maps to the gate result's kind, which `judge` sets at `fixerrun.go:441`. Fixed maps to `""`. Correct.
5. `parentGuard.stillHeld` (`parentguard.go:159`): a nil store and the error paths return `""` with no kind. An unreadable record returns `HaltLockUnreadable` and a record not naming the run returns `HaltLockNotOwned`. The `ensure` reasons do not open with `LandingStopPrefix` (`parentguard.go:111-114`), so they are rightly left without a kind. Correct.
6. `githubFailure` and `pushTask` with kind `""` from PR-Review (`prreview.go:596`, `623`): they halt with no kind, as before. Correct.
7. `stepLocked` and `persistHalt` (`shedengine/run.go:419-427`):
   - With `Halt` false and `OnStuck` `""`, the kind is `""`.
   - With `Halt` true, the producer's kind is written.
   - Every other `persistMarked` caller passes `""`, so the kind is cleared.
   - Correct.
8. Status writes outside `persistMarked`:
   - `Goto`, `Relaunch` and `WriteFailedStop` clear the kind.
   - `markEntered`, `RecordResumer`, `RecordHaltFacts` and pause requests keep it, but none of them changes the state.
   - `shedrun.FinishCancel` (`intents.go:54-62`) sets the state to cancelled and keeps `halt_kind`, as it already keeps `refusal` and `error`. The driver reads the kind only on a blocked status whose key matches, so nothing reads the stale value. Correct in effect (see the NIT below).
9. `landingRerunDue` (`sheddriver/landingrerun.go:19`):
   - A nil `TransientLandingHalt` returns false.
   - A status not found, or at another key, returns false.
   - Unread autonomy goes to the unread column, which is none, and returns false.
   - At `halts`, the row answers none and it returns false.
   - At `full` on the first halt, the halt count is 1, so the verdict is not operator and it returns true.
   - On the third halt the count is 3, the verdict is operator and it returns false.
   - Correct.
10. `rerunInVisit` (`landingrerun.go:166`):
    - A halt index outside the history gives `start=0`, so any re-run at the row counts. That fails safe toward handing back.
    - Goto just before the halt: `start` stops at the goto index. The earlier visit's record has `HistoryLength` ≤ `start`, so it is not counted.
    - Another row between visits: `start` is the visit's first entry. A record from an earlier visit has `HistoryLength` ≤ `start`.
    - The second halt is either folded (same length) or appended (longer). Both give a record `HistoryLength` &gt; `start`.
    - Correct.
11. The `settleStop` `driveActionLandingRerun` branch (`drive.go:424-426`):
    - The pause hold and the recheck run first. A moved run is decided afresh.
    - The settle record is stamped with the open stop's identity, class landing from `classOf` (`stopidentity.go:53`).
    - It then returns with no attempt, so the loop closes the stop and steps the blocked run, the same path the existing re-step takes.
    - The re-run record carries `HistoryIndex`, so `CountAtRow` does not count it a second time as an entry-less stop.
    - Correct.
12. A crash between appending the re-run record and the step means the restarted driver finds the re-run already recorded and hands the halt back. That fails toward waking the orch, and the window matches the existing re-step's. Not a defect.
13. `SettlementEventDraft` with `SettleLandingRerun` (`loomengine/arbiter.go:70-75`): actor lym, class lym-settle. The arbiter's re-step and any other settle keep their earlier results. Correct.

**Findings**

- **NIT · consistency · `internal/shedengine/status.go:223-226`**: The `HaltKind` field doc says it "is empty on every other write", and `shedengine/doc.go:67` says "every other write clears it". `shedrun.FinishCancel` (`internal/shedrun/intents.go:59-60`) moves a blocked run to cancelled and leaves `halt_kind` in place. It already does the same with `refusal`, and nothing reads the stale value.

No other wrong result, swallowed error or inconsistent failure-path state was found in the changed code.

Tool calls:
1. Read `internal/verifytree/verify.go` 100–180, the `battencli` `HandsBack` uses, the `stopFromStatus` callers and `shedrun.FinishCancel`. The manifest lacked the `Result` predicate order (for the kind precedence), the `HandsBack` wiring for status-built stops, and the one status write outside shedengine that changes the state.

No throwaway repositories were created.
