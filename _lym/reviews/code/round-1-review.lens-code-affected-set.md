```yaml
lens: code-affected-set
outcome: reported
```

I owned the code-affected-set lens: what the diff's changes force outside the lines it touches.

**List, per change: what it affects, and whether that is covered**

1. **`holdSetterBeforePushHook` renamed to `holdSetterBeforePushHooks` (a `sync.Map`), with `takeHoldSetterHook` added.**
   - The `FixHold` and `ClearHold` call sites use the new name.
   - The one test that plants a hook moved to `holdwrite_integration_test.go` `planted`.
   - A search for the old name finds no other Go, md or yaml file. Covered.
2. **Decisions moved into `ownerplan.go`.** The moved symbols are `planOwnerWrite`, `refuseBeamFlagOverEntrySettings`, `heldBeamColors`, `Registry.sameMachine`, `holdSubjectNames`, `sameSubjectSet`, `otherMachineRefusal`, `adoptAgainWayForward`, `holdWaitWayForward`, `adoptSubjects` and `planAdoptHold`.
   - Remaining callers: `writeOwners` (`ownerset.go:154`, `:199`) and `replay.go:355`, which calls `r.store.machines.sameMachine`. That method is still on `Registry`, so it is covered.
   - `readHoldsAfterPush` was deleted and has no caller left. Covered.
3. **Error text built by `boltSkipError` in `PullBolt`, `SetOwners` and `commitBoardWriteAndPush`.** All three produce the same text as before. Covered.
4. **Commit message built by `ownerWriteMessage`.** Same text as before; `TestSetOwners` and the tier0 rows assert it. Covered.
5. **File headers and package doc.** The `holdwrite.go` and `ownerset.go` headers and the `doc.go` lines on owner and beam (46–47, 92–95) still describe the code accurately. Covered.
6. **Renamed or removed tests (`TestWriteAdopt`, `TestWriteHold`, `ownerset_test.go`).** The only mentions left are in the measurement reports `test-time-measure-2026-11-27/report.md` and `test-time-remeasure-2026-12-06/report.md:258,357`. Those are exempt as measurement reports. Covered.
7. **PATTERN-file-length ratchet.** None of `ownerset.go`, `holdwrite.go`, `registrysetter.go` or `ownerplan.go` is on the ratchet list, and `ownerplan.go` is 547 lines, under the cap. Covered.
8. **Declared PATTERN changes.** None are declared, so there is nothing to land. Covered.
9. **Commit-message trailers.** No commit in the range carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer. That matters for finding 1 below.
10. **Process-global state in tests that now run in parallel.**
    - The replayer registrations go through `installReplayers` and `boardkit.InstallReplay`. Both are once-guarded and never restored. `TestBoltReplay_UnderAReplacedBoardReplayer` is the one test that swaps a replayer, and it is serial, so it finishes before any parallel test resumes. Covered.
    - The process-wide logger is the exception: see finding 1.
    - `spawn_linux_test.go:25` is serial, and its own comment gives capturing the logger as the reason. It finishes before parallel tests resume, so it does not race with `TestBoltReplayByEntry`. Covered.

**Findings**

1. **BLOCKING, class `consistency`, `internal/boardengine/boltreplay_integration_test.go`, `TestBoltReplayByEntry`.**
   - The test now calls `t.Parallel()` although it points the process-wide logger at a buffer through `logcapture.Capture`.
   - `PATTERN-test-speed`, "Tests run in parallel", says a test calls `t.Parallel` unless it touches process-global state.
   - The sibling `spawn_linux_test.go:25` stays serial for exactly that reason ("captures the process-wide logger").
   - No `Pattern-Departure:` trailer explains the change.
   - Evidence: diff piece 003, lines 116–121; `pattern/PATTERN-test-speed.md:242–245`; `logcapture.go:44–53`, which calls `logger.SetOutput` process-wide; `spawn_linux_test.go:25`.

Throwaway repositories created: none.

Tool calls:
1. Searched the repo for the old hook name, the deleted helpers and the removed test names, and for ratchet entries. My context lacked the repo-wide references.
2. Read the study lines naming `TestWriteAdopt`, the remaining callers of the moved symbols, and the docs naming `ownerset.go` and `holdwrite.go`. My context lacked the callers beyond the diff.
3. Read the parallelism and logger capture in `spawn_linux_test.go`, and the owner and hold lines in `doc.go`. My context lacked the package's other logger user and its doc.
