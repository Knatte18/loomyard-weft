```yaml
lens: affected-set
outcome: reported
```

Lens: affected-set. For each output, string, signature or file shape a card changes, I found what reads or asserts it and checked that some card covers it.

**Per change: the set found, and the cards covering it**

- **Card 1: `inputSleep` removed and three helpers re-signed.**
  - Production callers: the 15 call sites the card names in `internal/shuttleengine`; no test calls the three helpers.
  - `stubInputSleep(t)`: 17 calls across 7 files, enclosed by `TestWait_DeadlineNotice`, `runGateList`, `TestGateList_FinalArrivalAtFailingPassOnCapEntry` (2 calls), `newPendingFixture`, `TestAttachGated_Pending`, `TestGate_FailsOnceThenPassesOnNextTurn`, `TestGate_SendFailsMidLoop_EndsLoopWithAttemptsSoFar`, `TestGate_RepromptToGoneStrand`, `TestGate_DeadlineExpiresBetweenAttempts`, `TestRun_Wait_ReplyHold_ReleaseOfAFailingGateRepromptsOnce`, `TestRun_Interrupt_PlaysEscape`, `TestGuardedPickerClose`, `TestRun_InterruptAndSend_RefuseAgentlessShellPane`, `TestRun_Send_ConcurrentSendsTypeInSequence` (2 calls) and `TestWait_GatedShellNudge`.
  - No `.md` file names `inputSleep`.
  - Covered in full by card 1.
- **Card 2: `createRunDir` re-signed.**
  - Callers: `run.go:714` (`Runner.launch`) and `rundir_test.go:71` (`TestRunState_RoundTrip`).
  - Covered in full by card 2.
- **Card 3: `loadConfigOrRefuse` and `registryHoldsLiveEntry` re-signed; home, config-directory, process and session-id reads.**
  - Every enclosing function of `loadConfigOrRefuse(`, `LoadConfig(`, `claudeHomeDir()`, `proc.IsAlive` and `newSessionID()` is a card 3 target or is excluded with a reason (`UserSetupSource.UserSetup`, `claudeConfigDir`).
  - No test file calls either re-signed helper.
  - Covered in full by card 3.
- **Card 4: the recording command's stamp text.**
  - Readers: `settings.go` (`recordingCommand`, which also feeds `recordHeldStop` and `creelStopHookCommand`), `settings_test.go` (`stampPrintf` at :89, used at :131–137, :176 and :369; `recordingCommand` direct at :292, which follows the change by construction), `testdata/settings-golden.json`, and the corpus `testdata/corpus/hook-capture/transcript.jsonl`, which holds recorded text and stays.
  - Codex's own `recordingCommand` is untouched, so its tests are outside the set (`codexengine/command_test.go:79-82`, `hookrun_test.go:45`).
  - The remaining `date -u` hits are research scripts under `docs/research`, outside the set.
  - Covered in full by card 4.
- **Card 4: `ScrubbedEnv` gains `LYM_HOOK_STAMP_AT`.**
  - Readers: `shuttleengines.go:55` (`claudeScrub`, then `EnvScrub`); `tmuxkit.ServerEnviron` (`tmuxkit.go:468-480`); `TestEnvScrub_MatchesTmuxkitServerEnviron` (`shuttleengines_test.go:225-250`); the variable list at `pattern/PATTERN-test-isolation.md:147`.
  - The sentence at `claudeengine/doc.go:78` stays true.
  - `TestSocket_StartsHermeticNonLoginServer` (`tmuxkit_integration_test.go:110`) checks only that the named variables are absent, so it is unaffected; so is the `tierpurity_test.go:43` allowlist entry.
  - Covered in full by card 4.
- **Card 4: the `lym` path seam.**
  - The `LymBinary()` calls at `claudeengine.go:243` (`Prepare`) and `command.go:507` (`OpenLaunch`).
  - Covered in full by card 4.
- **Card 5: `LaunchSeams` gains `Provider`; the registry's `claude` constructor changes.**
  - Readers: `registry`, `New`, `NewForWorktree`, `NewWithSeams`, `AccountKeeper`, `SessionNamers`, `RecordReaders`, `ToolBoundaryRenderer`, `BatchingNudger` and `EditRecorder` in `shuttleengines.go`. Each passes `LaunchSeams{}` or the caller's seams, so the zero `Provider` keeps them unchanged.
  - The `NewWithSeams` sentence at `PATTERN-shuttle-provider-seam.md:25` stays true and gains its sibling through card 5's Extends.
  - Covered in full by card 5.
- **Card 6: `bind` and `placehold` exported; `placeholdCall` re-signed.**
  - Callers: `bindCall`, `placeholdCall` and `Recorder.Recording` in production; `record_test.go:37` (`TestPlaceholdCall_ReplacesBoundPathsAndFormatPIDs`) and `:59` (`TestPlaceholdCall_HoldsAPastesBufferNameAndHubAndKeepsTheRestOfItsText`) in tests.
  - The package doc's standard-input sentence at `tmuxrec.go:12-13`.
  - Covered in full by card 6.
- **Card 9: the testkit `os/exec` exemption.**
  - Readers: `enforcement_test.go:63`, `internal/testkit/doc.go`, `PATTERN-test-isolation.md:184-198`.
  - `cmd/lym/spawnobservability_test.go`'s allowlist (:36-84) needs no entry, because card 9 logs every spawn.
  - Covered by card 9.
- **Card 11: `mergeresolve`'s new test imports and `TestMain` change.**
  - `TestToldGeometryInvariant_AllowlistOnly` (`mergeresolve/seam_enforcement_test.go`) scans production imports only, so the new test files leave it unaffected.
  - Card 11 adds the hermetic-git requirement the support file's gitkit use raises.
  - Covered by card 11.

**Findings**

None. Every member of every affected set I found is a target of a card or is left out by its card with a stated reason.

**Tool calls**

1. Grepped the stamp text, the scrub names and the test callers of the re-signed helpers, to find their readers outside the files already read.
2. Read `scrub.go`, the `claudeengine/doc.go` account and transcript paragraphs, `tmuxkit.ServerEnviron` and `TestEnvScrub_MatchesTmuxkitServerEnviron`, and grepped `cmd/lym` for guards naming `tmuxkit`; none of these were in the pre-read.
3. Read `mergeresolve/seam_enforcement_test.go` and the allowlist in `spawnobservability_test.go`, grepped test files that pin `CLAUDECODE`, and found the tests enclosing the `placeholdCall` calls, to see which guards the new kit and test files meet.
4. Read the `ServerEnviron` and `CLAUDECODE` assertions in `tmuxkit_integration_test.go` and grepped docs for the scrub list, to rule out a second pin of the scrub set.
5. Grepped `stampPrintf`, `recordingCommand` and `date -u` across Go code, testdata and docs, to complete the set of readers of the stamp text.
