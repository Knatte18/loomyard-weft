```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens. For each behaviour the diff adds or changes, find the test row that would fail if it broke.

**Behaviour → pinning test**

1. A parked run with a dependency pending takes no slot, gets no pass, gets no run notice and is closed once → `TestParkedRuns/"a parked run with a dependency pending takes no slot…"` (parked_test.go:359). The run notices' skip is pinned through `childReads`.
2. A run read unparked before its mark's commit is driven and never closed → `TestParkedRuns/"a parked run read unparked…"` (parked_test.go:389).
3. No close while the batten driver lock is held, and a failed close is retried → parked_test.go:403.
4. No close while a pass of the run is in flight (the `inFlight` guard at parked.go:150) → **none**.
5. No close while a cancel is under way (the `CancelMarker` guard at parked.go:150) → **none**.
6. A run that reads unparked drops its park memory (the `!parked(run)` case at parked.go:145) → **none**. Only the reset by a pending dependency is pinned, at parked_test.go:506.
7. A parked run with nothing pending resumes before a released task, and `awaitingResume` frees its slot → parked_test.go:424.
8. No resume while a dependency is pending, a pause covers the run, its verdict waits on more, or a cancel is under way → parked_test.go:439.
9. No resume for a run recorded `OwnedElsewhere` (parked.go:201) or while the catch-up is owed (parked.go:186) → **none**.
10. A tick between the resume and the clear ends nothing, keeps the slot and resumes once, with the pass in flight and then with the child's driver lock held → parked_test.go:456.
11. With more ready runs than free slots, only as many as are free resume → parked_test.go:476.
12. At the cap: no more resumes, and one notice with the exact text → parked_test.go:490.
13. A failed post of the cap notice is retried, and `CapNoticed` is recorded only on success → **none**.
14. A pending dependency resets the resume count → parked_test.go:506.
15. A failed resume spawn goes through `passExited(full=true)` (parked.go:226) → **none**.
16. The severe-halt stall chase skips a parked run (severe.go:182) → **none**. The severe tests hold no parked row.
17. `slotsTaken` in `BuildView` with no flights, where the driver locks stand in for flights (view.go:141) → **none**. view_test.go has no parked row.
18. `DobbyRuns` sets `DependencyPending` over the current `depends_on`, sets `NoSlot` on a parked pending run, and reads `ChildDriverLockHeld` for a parked run only (dobbyreads.go:336-366) → **none**. No battencli test references these fields. The engine tests hand-build `NoSlot: pending` in `parkedRun`, so the wiring the slot rule rests on is unpinned. That includes a dependency added to `depends_on` after Ahead-Check.
19. The session down lets a parked run through when no batten is alive, and refuses it when one is → `TestEndBeforeSessionDown` rows `ParkedRunWithALiveDriverStrandWaitsThenEnds` and `ParkedRunWithALiveBattenRefuses` (sessiondown_test.go). An error from the `parked` read has no row.
20. The real `t.parked` reads the committed mark through `ReadRun` and `Judge`: an uncommitted mark is refused, a committed one is let through → `TestIntegrationParkedReedDown_ClosesTheSessionOnlyOnceTheMarkIsCommitted` (tier2).
21. `passArgs` and the `--resume-parked` argument → `TestPassArgs`.
22. The `CloseParked` wiring through `pairLocation` and `DownWorktree`, and the `ResumePass` and `ParkResumeCap` wiring (dobbydeps.go:458-469) → **none** directly. The tier2 test drives `DownWorktree`, not the seam.
23. Tier2 criterion "a resume reopens the session" → **none**. The change description admits this under "To check by hand".
24. Tier2 criterion "a crash after the commit leaves a parked run whose session the next pass closes while a dependency is pending" → only tier0, at parked_test.go:359. No tier2 test drives the dobby's close.
25. Tier2 criteria "a later yield commits no second mark" and "a written but uncommitted mark reads as running" → the existing `TestDependencyAwait_Call_ParksOnAPendingDependency` (loomshed/dependencyawait_test.go:157) and `TestReadRun` (runread_test.go:118). Both are outside this diff and exist.
26. The glossary line → static prose, exempt.

**Findings**

- **MEDIUM**, design. Location: `internal/battencli/dobbyreads.go:336-366`. `DobbyRuns`' new readings have no test: `DependencyPending` over the current `depends_on`, `NoSlot` for a parked pending run, and `ChildDriverLockHeld` read only when parked. Every engine test supplies these fields by hand (`parkedRun` at parked_test.go:299-305). Breaking the wiring fails no test, including the acceptance row for a dependency added to `depends_on` after Ahead-Check. Evidence: the grep finds no battencli test naming `DependencyPending` or `ChildDriverLockHeld`.
- **MEDIUM**, design. Location: `internal/dobbyengine/parked.go:150`. The close's guards for a pass in flight and for a cancel under way have no test row. Removing either leaves `TestParkedRuns` green. Evidence: parked_test.go:403 covers only `DriverLockHeld`.
- **MEDIUM**, design. Location: `internal/loomcli/integration_parkedreeddown_test.go`. Two tier2 acceptance criteria have no tier2 test: "a resume reopens the session", and "a crash after [the commit] leaves a parked run whose session the next pass closes while a dependency is pending". The tier2 test drives `reedcli.DownWorktree` by hand, never the dobby's `CloseParked` or resume path. Evidence: decision-record.md:207 and :210; summary.md "To check by hand".
- **LOW**, design. Location: `internal/dobbyengine/severe.go:182`. The stall chase's skip of a parked run has no test. Evidence: the grep finds no parked reference in severe_test.go.
- **LOW**, design. Location: `internal/dobbyengine/parked.go:145`. Dropping the park memory when a run reads unparked is unpinned. A later park would then inherit `Closed` or `Resumes` with no test failing. Evidence: parked_test.go has no row with a run turning from parked to unparked.
- **LOW**, design. Location: `internal/dobbyengine/parked.go:186` and `:201`. The `catchUpOwed` and `OwnedElsewhere` gates on resume have no row. Evidence: parked_test.go:439 covers pending, pause, verdict and cancel only.
- **LOW**, design. Location: `internal/dobbyengine/parked.go:225-228`. A failed resume spawn is unpinned: it should count as a failing full pass and still spend a resume. Evidence: `withParkSeams` never returns an error from `ResumePass` (parked_test.go:325-334).
- **LOW**, design. Location: `internal/dobbyengine/parked.go:252-258`. A failed cap-notice post should be retried and `CapNoticed` left unset; no row pins this. Evidence: the fake `Post` always succeeds (parked_test.go:344-347).
- **NIT**, design. Location: `internal/dobbyengine/view.go:141`. `BuildView`'s slot count for a parked run, with no flights visible, has no row. Evidence: the grep finds no parked reference in view_test.go.

Tool calls:
1. Grep of test files for `DependencyPending`, `ChildDriverLockHeld` and `runfsm.Parked`, for the claimed `TestReadRun` and `TestDependencyAwait_Call_ParksOnAPendingDependency`, and for parked rows in the view and severe tests. My context did not show which tests reference the new fields, or whether the tests the change description names exist.
