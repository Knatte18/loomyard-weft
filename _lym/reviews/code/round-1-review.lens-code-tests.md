```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens. For each behaviour the diff adds or changes, I looked for a test row that would fail if it broke.

**Behaviour → the test that pins it**

- Lift resumes a hand-back made while covered, for a failed run and a shed-paused run: `TestDrivePasses_PauseLiftResumesTheHandBack` rows `FailedWhileCovered` and `ShedPausedWhileCovered`.
- A stop made after the pause began but before the dobby's first tick (`stoppedWhileCovered`): row `StoppedAfterThePauseBeganBeforeTheDobbySawIt`.
- A restarted dobby answers a lift from `RunState.Pause`: row `RestartedDobbyAfterTheHandBack`.
- The lift pass is full, goes at the lift, is not given on a tick with no trigger, is retried on a probe tick, and the episode drops once the run runs: the shared body of `TestDrivePasses_PauseLiftResumesTheHandBack`, where `h.fake.hold` keeps the pass in flight.
- The no-wait clause, a resume refused because the driver has not parked: none. The fake exits code 0. No row drives the exit a not-parked refusal produces and then shows the run still retried. The child's `--no-wait` comes from `childStartArgs`, which predates the range.
- Left alone, halted before the pause: `TestDrivePasses_PauseLiftLeavesAlone/ARunHaltedBeforeThePauseCoveredIt`.
- Left alone, still covered: row `ARunAnotherPauseStillCovers`. Moved on: row `ARunThatMovedOnAtTheLift`.
- Left alone, held (both orders): rows `ARunUnderAHold` and `ARunWhosePauseBecameAHoldAfterTheHandBack`. Pause intent: row `ARunAPauseIntentStillHolds`.
- `liftResumable` refusing `ReachedParent`, `CancelMarker`, `DriverLockHeld`, and a wait other than paused (adopt-held, for one): none.
- `nextPauseEpisode` dropping a done run's episode: none.
- A new pause keeps an unanswered hand-back: `TestNextPauseEpisode_KeepsAnUnresumedHandBackAcrossANewPause`.
- `RunView.PausedSince`, `PauseHold` and `StoppedAt` filled by `DobbyRuns`, and `newestEntryAt` (`LastAt`, else `At`; zero on a parse failure): none. `dobbyruns_integration_test.go` asserts none of them.
- `Coverage.HoldReason`: the new loop in `TestCoverageOf` (`record_test.go:351-364`).
- The `heldLine` hold branch: none.
- The `CoveredError` hold branch, with its way forward `lym tender resume <slug>`: none. No `record_test.go` row carries `HoldReason` on a `CoveredError` call.
- `Pause` with a hold on a new entry, over a live operator or bolt-hold entry, and with no slug: three new rows of `TestPause` (`pause_test.go:991-1036`).
- `Resume` with no slug keeps a hold, and the slug resume lifts it: the new `TestResume` row (`resume_test.go:1069-1092`).
- `SyncBoltHold` turning an entry into a hold (hold cleared, or the slug left the hold), `Report.Holds`, and the replacement keeping the reason: three new `TestSyncBoltHold` rows (`bolthold_test.go:818-849`).
- The `tender pause --hold` flag wired into `PauseRequest.HoldReason`: none. `tendercli/cli_test.go` has no hold row.

**Findings**

1. MEDIUM, design, `internal/battencli/dobbyreads.go:244-246,347-363`: no test pins that `DobbyRuns` fills `PausedSince`, `PauseHold` and `StoppedAt`, nor `newestEntryAt`'s choice of `LastAt` over `At` and its zero on a parse failure. A hand-back the dobby did not see happen hangs on these fields; every dobby test sets them by hand on fake views (`pauselift_test.go:309-328`). Evidence: `TestDobbyRuns_ReadsTheKeptCancelTheHandOverMarkTheOwnerAndTheBoltHold` (`dobbyruns_integration_test.go:26`) asserts none of them, and a grep for `StoppedAt|PausedSince|PauseHold` in tests outside `pauselift_test.go` finds nothing.
2. MEDIUM, design, `internal/pauserecord/record.go:314-317` and `internal/pauserecord/hold.go:540-543`: the hold branches of `CoveredError` and `heldLine` are not tested. These carry the reason and the slug's resume, and that resume is the hold's one way forward (PATTERN-refusal-way-forward: "a test reaches it"). Evidence: the only `HoldReason` rows in `record_test.go` are the `CoverageOf` loop at lines 351-364.
3. MEDIUM, design, `internal/dobbyengine/pauselift_test.go:385-408`: the D4 criterion "the lift resume of a run whose driver has not parked passes the no-wait option, does not block the tick and resumes the run on a later tick" is pinned only by a fake pass held in flight that then exits code 0 (`passes_test.go:166-179`). No row drives the exit a not-parked refusal produces and then shows the retry on the next probe tick, and none checks that the lift's pass carries the no-wait option.
4. MEDIUM, design, `internal/tendercli/cli.go:657,665`: no test pins that `lym tender pause <slug> --hold <reason>` reaches `PauseRequest.HoldReason`. The decision record's Exports line fixes this option for its consumers (the orch's hold). Evidence: `tendercli/cli_test.go` has no hold row, and a grep for `--hold` and `"hold"` in tests finds none in `tendercli`.
5. LOW, design, `internal/dobbyengine/pauselift.go:246-256`: the refusals in `liftResumable` for `ReachedParent`, `CancelMarker`, `DriverLockHeld` and a non-paused wait verdict have no row. The summary claims "a paused run whose work already reached its parent" is left alone, but `TestDrivePasses_PauseLiftLeavesAlone` (`pauselift_test.go:418-481`) has no such row.
6. LOW, design, `internal/dobbyengine/pauselift.go:201-203`: no test pins that a done run's episode is dropped.

**Tool calls**

1. A grep for tests of the new fields and the `--hold` flag, and a read of the `passFake.spawn` and harness tick: the manifest held only the harness index lines, not the fake's exit behaviour.
2. A grep for tests of `heldLine` and `CoveredError`, the `tendercli` test files, and the `DobbyRuns` test: the manifest listed none of these test files.
