```yaml
lens: row-validity
outcome: reported
```

Lens row-validity: I checked whether each planned test row reaches the branch it claims and fails when the code is wrong, and whether any new test repeats an existing one. Eight findings: one BLOCKING, three MEDIUM, four LOW.

1. **BLOCKING — Card 12, row `RunsTheWorldsLym`: `t.Setenv` inside a parallel parent panics.**
   - The row sets a decoy `lym` first on `PATH` with `t.Setenv` and says "this row is not parallel".
   - Go's `t.Setenv` panics when the test or any ancestor called `t.Parallel`.
   - The card never says `TestConflictResolved_Replays` itself stays serial, and its sibling rows are written as independent per-hub builds that would normally run in parallel.
   - The card must state that the parent test calls no `t.Parallel`, and name the process-global `PATH` as the reason (PATTERN-test-speed, "Tests run in parallel").

2. **MEDIUM — Cards 10 and 11: the stored startup and signal readings are made by the reader under test, so the `tier3` comparison cannot fail.**
   - Card 11 builds the recording "with `ReadRecording`'s readings". Card 10's `tier0` test then compares `ReadRecording` with those same stored values.
   - D6 says the contract test compares "what lym read" live (startup classifications, event kinds) with the recording. As planned, the stored `Startup`, `Signals` and `Transcript` readings are never what the live runner read.
   - A difference between live classification and offline re-reading therefore never fails. This breaks the testing rule that an expected value is never taken from the code under test.
   - Fix: card 11's `tier3` test should capture the classifications and event kinds the live run produced (from the recording world's runner, or from the events file it wrote), and compare `ReadRecording` against those.

3. **MEDIUM — Card 12, row `ReplaysToTheRecordedOutcome`: the "creel's mail verb did not start" assertion cannot fail.**
   - The row asserts that `Spawned` holds no waiter command. But `ReplayHookCommands` (card 5) leaves the waiter out by construction, so `Spawned` can never hold it.
   - It also asserts that the creel flag directory holds no flag. That is the precondition for the mail step to run, not evidence that it did not run.
   - If the merged Stop command's delivery step wrongly ran `creel hook-read`, nothing in the row would see it.
   - Fix: observe the mail verb directly. One way is the decoy technique `RunsTheWorldsLym` already uses: a world `lym` wrapper that logs its argv.

4. **MEDIUM — Card 3, `TestNewForWorktreeWithSeams_ReachesEveryProviderRead`, transcript row: "a transcript written under the host's `HOME`" writes into the operator's real home.**
   - With the `Home` seam set to a temp dir, the honest contrast is a transcript under the seam `Home`'s `.claude` (`claudeConfigDirName`), or under `claudeHomeDir`'s home redirected with `t.Setenv("HOME", …)`.
   - The second option makes the test non-parallel, which the card does not say.
   - As written, the row either writes outside `t.TempDir()`, or does not show that the `ConfigDir` seam leaves out the home default.
   - Name the temp location, and state the serial run if `HOME` is set.

5. **LOW — Card 4: `TestPrepare_WritesArtifactsAndReturnsConsistentLaunch` has no rows.**
   - The test is one sequential flow over `engineWith` (settings_test.go:913–960).
   - The card adds "a second row" that sets `CaptureDir`, and builds its engine with `NewForWorktreeWithSeams` over `engineWithAnchor`, while the test uses `engineWith(t, claude)`.
   - The card should say the test becomes table-driven, or that the capture case is a subtest with its own engine. It should also list `internal/shuttleengine/claudeengine#engineWith` under `Uses` if that builder is kept.

6. **LOW — Card 5 repeats card 3's and card 4's assertions.** Two rows of `TestNewForWorktreeWithSeams` cover behaviour an earlier card already pins:
   - **Session id and `account.json`:** the `Prepare` row re-asserts that the source's session id is used and that `account.json` names the seam's directory, which card 3's first row already pins.
   - **Stamp variable in the scrub:** `HookStampTimeEnv() ∈ EnvScrub().Names` repeats card 4's `TestEnvScrub_MatchesTmuxkitServerEnviron` row, which asserts `EnvScrub().Apply` drops the variable.
   - What card 5 adds of its own is the mapping from `ProviderSeams` to `claudeengine.Seams`. That needs one field-by-field assertion, for example that the capture command, the lym path and the session id each reach the engine, rather than a repeat of card 3's.

7. **LOW — Card 8, `TestRecorder_Check`: two refusals card 8 prescribes have no row.**
   - Card 8's refusal list names "a commit with more than one parent" and "any other ref change", and no row reaches either.
   - Both can be fed through the scripted `GitView` sequence: a parent count of 2, and an extra ref.
   - The secret rows also need the account variables "set in the recorder's environment". If that is done with `t.Setenv`, the test cannot be parallel, and the card states neither.

8. **LOW — Card 12, row `ReachesAnEffectBetweenCallsBeforeTheNextCall`: the assertion holds only under one reading of card 9.**
   - Card 9 fires an effect "when the replay passes the call it preceded". If that means at the moment that call is matched, before `OnCall`, the assertion passes even with no clock-driven firing.
   - Card 9 should say whether `OnCall` runs before the replay passes the call. Only then does the row test the clock path the D4 criterion names.

Checks with no finding:
- Card 4's `TestRecordEdit` rows reach the stamp: the test builds `New()` and sets `engine.now` (editrecord_test.go:90–92), so a `lookupEnv` field set per row reaches `stampTime`.
- Card 4's `TestRecordingHooks_AppendStampThenPayload` row works: `runHookCommand` takes the environment as a parameter (hookcmd_integration_test.go:116–160).
- Card 7's unknown-key row reaches `configengine.Set`'s "unknown config key(s)" refusal (internal/configengine/set.go:108).

Tool calls:
- One Bash call read four test bodies: `TestRunner_Start_HappyPath` (run_test.go:203–240), `TestPrepare_WritesArtifactsAndReturnsConsistentLaunch` (settings_test.go:913–960), the `TestRecordEdit` loop (editrecord_test.go:90–121) and `TestRecordingHooks_AppendStampThenPayload` (hookcmd_integration_test.go:116–160). It also grepped `configengine.Set`'s refusals. My context held these tests only by name, not by their shape or fixtures.
