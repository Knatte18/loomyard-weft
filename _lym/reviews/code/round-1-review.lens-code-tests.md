```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens. For each behaviour the diff adds or changes, name the test row that would fail if it broke.

**Per behaviour, the test that pins it**

1. Parked is ordered above Running and Halted, and below Paused and Cancelling: the `TestDerive` rows `ParkedOverRunning`, `ParkedOverHalted`, `PausedOverParked` and `CancellingOverParked`. Parked above Landing has no row.
2. `Act` waits on Parked under `ReasonParked`, and a covering pause comes first: the `TestAct`/Act row `CoveringPauseWaitsBeforeThePark` and the Judge row `ParkedWaitsNamingItsRowAndWayForward`.
3. The refusal text, `ParkedAt` and `ParkedWayForward`: the exact string in `parked` (`TestAct`).
4. `Aside.Park` reads the run as not parked, and the shed-pause aside keeps the park: `ParkAsideReadsItAsNotParked` and `ShedPauseAsideKeepsThePark`.
5. `ReadRun` reads the mark from the pair here, from origin, never for a blocked child, and wraps a read error: the four new `TestReadRun` rows. A failed read from origin has no row, because the fake always returns nil.
6. The wiring of `hubRunReader`'s `parkedHere` and `parkedOnOrigin`: none, since the fakes replace both.
7. `OriginRunRecordsFile` for a present file, an absent path and a slug never pushed: `TestOriginRunReads`/`RunRecordsFileIsReadFromTheRecordsBranchWithNoPairOnThisMachine`.
8. `shedengine.Goto`'s `AdmitRunning` admitting, declining and failing to decide: the `AdmitRunning_*` rows of `TestGoto_RunningRunRefusedUntilPaused`.
9. `parkedGotoAdmission`:
   - No mark refuses: `TestParkedGoto_OverRealHub`/"a running run with no park mark is refused as running".
   - A held driver lock refuses: "a parked run whose driver lock is held is refused as running".
   - A held batten run lock refuses: **none**.
10. The `GotoAdmitted` clear:
    - The working mark cleared and committed: the "moves to its own row" row.
    - The settle on a goto to Plan-Write: "a goto to Plan-Write settles…".
    - A failed clear fails the goto after the move: "a clear that fails…".
    - A record with no plan-ahead file is a no-op: the existing `gotoresume_test.go` and `gotowiring_test.go`.
    - A goto to a target other than Plan-Write, with a merged tip, does not settle: none.
    - The crash branch (working record cleared, committed mark present, so commit): **none**.
11. Cancel clears the mark, keep and remove, and a failed clear warns: the three new `TestCancelRun` rows, through a fake.
    - Cancelling a run whose records derive Parked, through `cancelVerdict`/`cancelAside`: **none**.
    - The `hubCancelDeps.ClearParkMark` wiring when the task worktree is absent: none.
12. Batten `--resume-parked`:
    - Refuses before catch-up for an undriven run, and passes for a driven one: `TestBattenPreRun_ResumeParked`.
    - `actAside`: `TestBattenCLI_ActAsideSetsThePauseAsideAndParkOnlyUnderResumeParked`.
    - `armAt` handing `actAside()` to `hubRunVerdict`: none.
13. `judgeAfterCodeTipFetch` takes the aside: the existing `TestJudgeAfterCodeTipFetch`, which passes `ShedPause`.
14. Batten without the flag refuses a parked run: `TestBattenRun_RefusesWhileAPauseCoversTheSlug`/"a parked verdict refuses…" (a preset verdict).
15. `childStartArgs` passes the flag on: `TestChildStartArgs`/`ResumeParkedPassesItsFlagOn`.
16. `InnerRunDeps.ResumeParked` wired from `c.resumeParked` in `wire.go`: none.
17. Run-Shed resets the respawn count under the flag: `AResumeParkedPassSpawnsAChildAlreadyAtTheCap`.
    - The reset happening only once per process (`parkResumeSpent`): **none**.
18. Loom start `--resume-parked`:
    - Refused for an undriven run: `TestStart_RefusesResumeParkedForARunTheDobbyDoesNotDrive`.
    - An admitted flag setting `c.resumeParked`: none. The aside row sets the field directly.
    - The prime failing to resolve in `refuseUndrivenResume`: none.
19. `restartAside` for start and resume, and the plain receiver refusing a parked run: the `TestStartAndResume_RefuseARunOwnedElsewhere` rows `PlainReceiverSetsOnlyTheShedPauseAside`, `ResumeParkedReceiverSetsTheParkAsideToo` and `ParkedRunRefusesWithTheParkedWayForward`.
20. `lockHeldAt` refactor: existing resume and driver-lock tests.

**Findings**

- **MEDIUM**, design.
  - Location: `internal/battencli/cancel_test.go`, the `TestCancelRun` park rows.
  - Summary: no test cancels a run whose records derive Parked.
    `cancelAside` (`internal/battencli/cancelcmd.go:510`) lacks `Park`, so `cancelVerdict` answers wait/parked and `cancel.go:354` refuses the cancel.
    The fake `Verdict` hides this, so the new park-mark rows never meet the real verdict.
  - Evidence: `internal/battencli/cancelcmd.go:510-516`, `internal/battencli/cancel.go:350-355`.
  - The defect itself belongs to the correctness lens and the handler. This finding is the missing test.
- **MEDIUM**, design.
  - Location: `internal/loomcli/aheadawait_integration_test.go`, `TestParkedGoto_OverRealHub`.
  - Summary: the batten-run-lock half of the goto admission has no row.
    Removing the `battenHeld` check in `parkedGotoAdmission` would leave every test green, though the Goal names "driver lock and batten run lock are free".
  - Evidence: `internal/loomcli/aheadwiring.go` (`parkedGotoAdmission`, `lockHeldAt(shedrun.RunLock(prime, …))`), and the test rows in the 004 diff, lines 133–182.
- **MEDIUM**, design.
  - Location: `internal/battenshed/innerrun_respawncap_test.go`, `AResumeParkedPassSpawnsAChildAlreadyAtTheCap`.
  - Summary: the "reset once in the process" behaviour (`parkResumeSpent`) is unpinned.
    The test runs only one pass under the flag, so dropping the guard would give unbounded respawns under `--resume-parked` and still pass.
  - Evidence: the 002 diff, `innerrun.go`'s `if p.deps.ResumeParked && !p.parkResumeSpent`, and the test lines 778–795.
- **MEDIUM**, design.
  - Location: `internal/pairteardown/parkmark.go`, `ClearParkMark`.
  - Summary: the crash-recovery branch has no test.
    That branch runs when the working record holds no mark but the committed one does, and it commits the clear. Removing it leaves every test green.
  - Evidence: `parkmark.go` lines 258–263 of the 005 diff, and `TestParkedGoto_OverRealHub`'s rows, none of which leave the working record cleared with the mark still committed.
- **LOW**, design.
  - Location: `internal/battencli/arm.go:342` and `internal/battencli/wire.go:1293`.
  - Summary: the flag-to-seam wiring is unpinned at three sites.
    - `armAt` passing `c.actAside()` to `hubRunVerdict`.
    - `InnerRun.ResumeParked: c.resumeParked`.
    - `startCmd` setting `c.resumeParked` once admitted.
  - Each test exercises a helper or sets the field directly, so a dropped wiring passes every test.
  - Evidence: the 001 diff, lines 10 and 482; the 004 diff, lines 641–646; and the tests `TestBattenCLI_ActAside…` and `ResumeParkedReceiverSetsTheParkAsideToo`.
- **LOW**, design.
  - Location: `internal/runfsm/state_test.go`, `TestDerive`.
  - Summary: Parked's order above Landing, which D6 names, has no row.
  - Evidence: the new `TestDerive` rows in the 006 diff, lines 186–189.
- **LOW**, design.
  - Location: `internal/pairteardown/runread_test.go`.
  - Summary: a failed park-mark read from origin has no row. `parkedOnOrigin` always returns nil.
  - Evidence: the 005 diff, line 359.

Tool calls:
1. A grep in `internal/loomcli` tests for goto-hook callers, and in `internal/battenshed` tests for `ResumeParked` uses. My context lacked whether existing tests run `gotoAdmitted` with no plan-ahead record, and whether any other test covers `parkResumeSpent`.
