```yaml
lens: code-tests
outcome: reported
```

**Per critical behaviour — the test that pins it**

1. Admit-and-reserve inside one hold of the ledger lock, so interleaved admissions admit no more than the forecast allows — **none**. `ASecondWorktreesReservationCountsTheFirstInItsForecast` (accountreserve_test.go:584) runs the two admissions sequentially, which pins the counting but not the atomicity.
2. A reservation lapses 10 minutes after written/renewed and a lapsed one is never taken — `forecast_test.go:158/163` (5 vs 11 minutes) and `TestPrepare_TakesTheWorktreesReservation/ALapsedReservationIsNotTakenAndTheLaunchPicksAfresh` (accountreserve_test.go:646).
3. The reservation id becomes the first launch's `--launch`, it is renewed, and the first stamp with activity removes it by that id — `TestPrepare_TakesTheWorktreesReservation/AReservationOpenAtTheLaunchIsTakenAndItsIdIsTheLaunch` (accountreserve_test.go:645, asserts `--launch` id, taken, renewed) plus `sessionledger_test.go:141-158` (stamp keyed by launch id drops the reservation).
4. A later fresh launch or a resume never takes an already-taken reservation (so two launches never share one launch id) — **none**. No test asserts a second `Prepare` or a resume `Prepare` after a take; the `Taken` skip in `takeReservation` (accountreserve.go:131) and `mayTakeReservation: !resume` (claudeengine.go:612 in diff) are unpinned.
5. A refusal leaves the task unstarted without backoff, an admission starts it, a seam error backs off — `TestStartReady_AccountAdmission` (starts_test.go:454-545).
6. The overview names a task waiting for account room — `TestDobbyLines` row `acct` (overviewdobby_test.go:268/276).
7. A resume stays on the recorded registered number; a record on `default`/an unregistered number resolves afresh, is rewritten before the copy, and carries the transcript — `TestClaude_ResumeFollowsTheRunDirRecord` (resume_test.go diff lines 320-366); relaunch path passing `ResumeRunDir` into Prepare pinned by `TestClaude_SwitchAccount` resume subtest (accountswitch_test.go:536).
8. Usage-limit switch decides auto from the setting not the row; excludes the blocked account; rewrites the run record; a lone candidate or a letter waits — `TestClaude_SwitchAccount` rows `TheSettingDecidesNotTheRowsValue…`, `ASettingThatResolvesToAutoSwitches…` (accountswitch_test.go:211/218), `:166`/`:435` run-record assertion, `OneRegisteredNumber…` (:256), letter row (:201).
9. A pin-marked row wins over the chain and a row without the marker does not override a changed setting — `ATasksPinWinsOverTheSettingAndStaysPinned` / `ATaskRowThatIsNoPinFollowsTheSetting` (accountrow_test.go:168/172).
10. Worktree creation picks nothing and refuses early — `TestClaude_CheckAccount` (accountkeeper_test.go diff, plus ledger-absence assertion line 315) and `TestCheckWorktreeAccount_RefusesEarlyAndPicksNothing` (accountpick_integration_test.go:181).
11. Crash resume passes the predecessor's run dir — `TestStart_ResumesAnInterruptedRunsSession` (crashresume_test.go:802-808).

**Findings**

- **MEDIUM — design — `internal/shuttleengine/claudeengine/accountreserve_test.go`** — No test pins that two admissions that interleave on one account admit no more than the forecast allows (the one-lock-hold atomicity that keeps two hubs' dobbies from over-admitting; the record's tier1 acceptance criterion names it). The only cross-worktree case, `ASecondWorktreesReservationCountsTheFirstInItsForecast`, calls `ReserveAccount` sequentially, so a regression that judged outside the lock and wrote inside it would still pass. Evidence: accountreserve_test.go:584-602; accountreserve.go:374-408. Fix: add a concurrent case (two goroutines on `fallback_cap: 1`, asserting exactly one admitted).
- **MEDIUM — design — `internal/shuttleengine/claudeengine/accountreserve_test.go` (`TestPrepare_TakesTheWorktreesReservation`)** — No test pins that a taken reservation is not taken again by a later fresh launch, nor by a resume; a break would give two launches the same `--launch` id and merge their ledger entries, corrupting the burn record. Evidence: accountreserve.go:131 (`Taken` skip), claudeengine.go diff line 612 (`mayTakeReservation: !resume`); accountreserve_test.go:645-686 (one Prepare only). Fix: add a second `Prepare` to the open-reservation row asserting its launch id is its own session id and its account a fresh pick.
- **LOW — consistency — `internal/dobbyengine/starts_test.go:493-502`** — The first subtest of `TestStartReady_AccountAdmission` builds a `BuildView` and asserts the waiting task is not `Ready()` and carries the `AccountWait`; the new `TestBuildView` row `ATaskWaitingForAccountRoomIsNotReadyAndTakesNoSlot` (view_test.go:638-651) with its `Ready()` assertion (view_test.go:659-661) already covers that. Fix: drop the view block from the starts test and keep the start record's `AccountWait` assertion, which is the start step's own output.

Tool calls:
1. grep of sessionledger_test.go, forecast_test.go, accountreserve_test.go, accountswitch_test.go and accountrow_test.go case names — needed the reservation-drop, lapse, concurrency, switch rows and pin tests, which the manifest did not read.

No throwaway repositories created.
