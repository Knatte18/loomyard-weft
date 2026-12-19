```yaml
lens: row-validity
outcome: reported
```

Lens row-validity: whether each planned row reaches its branch and fails when the code is wrong, and whether each new test is admitted.

**Findings**

1. **BLOCKING — Card 5 (D5 session flow): the flow cannot get a `*Run` from `Runner.StartSession`.**
   - `Runner.StartSession` returns `(OpenResult, error)`, and `OpenResult` (`internal/shuttleengine/open.go:28`) holds only `StrandGUID`, `StrandName`, `SessionID`, `Engine` and `RunDir`.
   - So the card's chain of `Run.Send`, `Run.Wait`, `Run.SessionState` and `Run.Stop` has no receiver.
   - Fix: start with `Runner.Start` (`run.go:570`, which returns `*Run`), or name how the session flow gets its run, and list that member under `**Uses:**`.

2. **MEDIUM — Card 6 (D5 gated flow): the "respawn answer" names no exported value to assert.**
   - `AttachGated` returns `(Result, bool, error)` (`attach.go:57`), and the respawn-eligible verdict is unexported.
   - The doc at `attach.go:50-54` says a respawn-eligible earlier run gets the not-found answer, and its strand is removed.
   - As written, the row can pass with the wrong branch. It should assert that the bool is false and that `fakeReed` records the `RemoveStrandCalls` entry.

3. **MEDIUM — Card 11 (D2, claudeengine slice rule): four of the slice rows it moves cannot reach `sliceReason`.**
   - `ReadSliceSwitchedOffIsSilent`, `LookupChainOutranksReadSlice`, `SlicedReadByLimitAloneFires` and `SlicedReadByOffsetPastTheFirstLineAloneFires` are decided in `judgeBatching`, by `settings.ReadSlice && input.sliced()` and the order of its checks (`claudeengine/batchingnudge.go:483`), not in `sliceBreach`.
   - `sliceFacts` cannot express them, so "its other slice rows become rows of `TestSliceReason`" loses those branches.
   - Fix: keep them as rows of `internal/shuttleengine/claudeengine#TestBatchingNudge`.

4. **MEDIUM — Card 16 (D2, codexengine slice rule): the same problem.**
   - The switch is decided in the hook entry (`codexengine/batchingnudge.go:432`, where `ReadSlice && !current.patch` gates `LineRangeFile`).
   - The wait for the item is `awaitRollout`'s (`:435`, `:493`).
   - So `ReadSliceSwitchedOffIsSilent` and `LineRangeReadWaitsForItsItem` cannot become `sliceFacts` rows. They must stay in `internal/shuttleengine/codexengine#TestBatchingNudge` beside the rows the card keeps.

5. **MEDIUM — Card 13 (D5, claudeengine hook table): the moved helper breaks the Windows build of the test binary.**
   - `requireProcessGone` calls `syscall.Kill` and `syscall.ESRCH` (`claudeengine/pluginhook_integration_test.go:104`). That file builds only `//go:build !windows` (line 1).
   - `hookcmd_integration_test.go` has no constraint, so moving the helper there fails to compile on Windows. Skipping the rows in the loop does not help compilation.
   - Fix: keep the plugin-hook rows' helper in a `!windows` file, or add the constraint to the receiving file.

6. **LOW — Card 4 (D2, usage-limit rule): two of its rows are the same row.**
   - `limitFacts` takes one "can switch" fact, which the load-turn caller fills from both `AccountSwitcher` and `ActivityReader`.
   - So the rows "no switcher" and "no activity reader on a load turn" give the pure function the same input.
   - The both-capability check stays in `Run.switchAtLoadLimit`, and no row tests it. Drop one row, or name the flow or kept test that reaches the check.

7. **LOW — Card 8 (D5 startup flow): the dying-start row states no single expected outcome.**
   - It asserts "the start's error or relaunch as `Runner.Start` reports it", which passes either way.
   - It should name the outcome, such as the relaunch `TestStartup_DiedStartLaunchesAgain` asserts, so that it fails if the code is wrong.

8. **LOW — Cards 12 and 18 (test economy): the Prepare flows repeat existing tests the cards do not name.**
   - The widened assertions on the manifest, the home and the instruction files repeat `internal/shuttleengine/codexengine#TestPrepare_WritesTheManifest`, `#TestPrepare_ReadiesHome` and `#TestPrepare_InstructionFiles`.
   - The claudeengine flow repeats the manifest and settings tests in `manifest_test.go` and `settings_test.go`.
   - Neither card names the tests it supersedes for its cut card (14 or 20) to delete. Until they go, each assertion is a repeat.

9. **LOW — Card 19 (PATTERN-test-speed, parallelism): one env-setting kind serialises the whole table.**
   - Folding `TestWakeIdle`'s env-setting rows into `TestHookCommands_RunUnderSh` drops `t.Parallel` for every row, including the parallel guard and hook rows.
   - D5's one-table rule still allows the table to run its non-env rows in parallel subtests and only the `WakeIdle` rows serially. Otherwise the table runs slower than the tests it replaces.

**Tool calls**
- `lym quarry resolve` on the exported `Runner` and `Run` members, fakes and helpers the flow cards name: their return types were not in my context.
- Read `OpenResult`, `AttachGated`'s doc, `requireProcessGone` and the build lines of both claudeengine hook test files: needed to judge cards 5, 6 and 13.
- Read the rest of `requireProcessGone`'s body, the `Runner` methods that return a `*Run`, and the read-slice switch sites in both engines: needed to judge cards 5, 11, 13 and 16.
