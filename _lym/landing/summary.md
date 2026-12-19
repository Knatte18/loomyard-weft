# Cut the shuttle engine's narrow tests to rule tables and broad flows

The tests of the four packages under `internal/shuttleengine/` had outgrown the code they cover.
This change follows the fabric engine's cut:
rules are tested in tables over pure functions, a few flow tests prove the wiring,
and narrow tests those cover are gone, as are wording pins and most one-finding tests.

## What changes in the code

No behaviour change is intended.
Decisions that tests could only reach through a run loop, a file read or an exec are now unexported pure functions in new files,
each called by the function that held it:

- `internal/shuttleengine/turnendrule.go`: the gated, ungated or held choice for a waiting turn end (`TestChooseTurnEnd`).
- `internal/shuttleengine/gaterules.go`: the gated boundary step, busy-pane count, entry state and recheck spacing (`TestGateRules`).
- `internal/shuttleengine/limitrule.go`: what to do at a usage limit (`TestLimitRules`).
- `claudeengine/slicerule.go` and `codexengine/slicerule.go`: the batching nudge's read-slice rule (`TestSliceReason`).
- `codexengine/sandboxanswer.go`: the sandbox probe's exit-status mapping (`TestSandboxProbeAnswer`).

The completion-signal sites and `completionsignal_enforcement_test.go` are unchanged.

The root package and the two engines each have one test rig and drive their public surface through flows:
session, gated run, usage limit and startup flows in the root package (`flow_test.go`),
and in each engine a `Prepare` flow and one table that runs rendered hook commands under a real shell
(`TestHookCommands_RunUnderTheirShell`, `TestHookCommands_RunUnderSh`).

The file-length entry in `cmd/lym/filelength_test.go` follows the shrunk file,
and `docs/research/no-fake-other-modules/shuttle-reed.md` names the new homes of the removed helpers.

## Figures

Test lines and top-level tests (without `TestMain`) are counted over each package's `*_test.go`.
Git calls and processes are `tier1` costs.

| Package | Test lines before / after | Top-level tests before / after | `tier1` git calls before / after | `tier1` processes before / after |
|---|---|---|---|---|
| `shuttleengine` | 32701 / 32610 | 277 / 267 | 0 / 0 | 0 / 0 |
| `claudeengine` | 18657 / 17890 | 213 / 169 | 0 / 0 | 82 / 76 |
| `codexengine` | 4808 / 4553 | 63 / 48 | 0 / 0 | 26 / 26 |
| `bashlookup` | 165 / 165 | 2 / 2 | 0 / 0 | 0 / 0 |

Both measurements ran `tier1` over the four packages on host `neve`, as recorded in `tier_runs` of `lym gate report`:

- before: call `1797692454523802963-722707`, started 2026-12-19T16:00:54+01:00, 3604 passed, 0 failed, 1 skipped;
- after: call `1797709519697476528-1405882`, started 2026-12-19T20:46:28+01:00, 3555 passed, 0 failed, 1 skipped.

The `tier1` process counts cover commands started through `execkit`; the plugin-hook rows use `os/exec` and are not counted.

## Removed tests and what holds each rule

`bashlookup` is unchanged.

### `shuttleengine`

| Removed test | Now held by, and the assertion that fails on a break |
|---|---|
| `TestStartup_TrustPromptThenReady` | `TestStartupFlow_TrustPromptReadyAndDeath`: keys sent, dismissed capture, running record. Its log line is wording. |
| `TestGate_FailsOnceThenPassesOnNextTurn` | `TestGatedRunFlow_RepromptPassAndAttach`: findings file content. `TestGatePending_RejectAfterPendingRepromptsOnce`: the default line names the findings file and has no newline. |
| `TestGate_EndedEarlyStaysEmpty` | Gated flow: `EndedEarly` empty on a pass. The terminal and spent-budget cases were a past finding about report text. |
| `TestGateTerminal_TerminalOnPassedOrPendingOrPassOnCapIsGateError` | `TestGateRules` `state_from_result` rows, and `TestGateTerminal_NonMayHoldEntryStillCannotPendOrSetFinal`: the result becomes a gate error. |
| `TestPollEventsTick_GatedWaitingWithOutputFilesIsNotAnArrival` | `TestChooseTurnEnd`: a gated turn end with output files keeps waiting. |
| `TestRun_Wait_ForkAudit`, `TestRun_Wait_ForkAuditFailure_KeepsTheClassifiedOutcome` | `TestSessionFlow_StartSendWaitReadStop` rows: audit attached and read at the pane directory, none unauthorized, audit error, engine without audit. |
| `TestRun_Send_RejectsNewlines` | A row of `TestRun_Send_RejectsEmptyOrWhitespace`. |
| `TestRun_Send_RecordsTheSentText` | Session flow: the sent-texts file content. |
| `TestRunner_StartGated_CarriesNoDoneWhen` | Gated flow: no done-when on the gated strand. |
| `TestRunner_ClearSession_UnknownGUID` | An assertion in `TestRunner_ClearSession_PlaysScriptedSequence`. |
| `TestAttach_OutputFilesMismatch` | Gated flow: an unrecorded output set attaches to nothing, with no reed call. |
| `TestLoadConfig_BackgroundShellWaitMin` | Rows of `TestLoadConfig_SubmitSettleKeys`. |
| `TestLoadConfig_UninitializedFallsBackToTemplate` | The config module's own layering; `TestLoadConfig_TemplateDefaultsResolve` pins the defaults. |
| `TestWait_PayloadShellLogsPastWaitMinOnceAndFinishesAtTheNextTurnEnd` | `TestPollEventsTick_OutstandingBackgroundWork`: the shell expires into a held turn end. The log-once count was a past finding. |
| `TestWait_ClearsAStaleWaitMarkOnEntry` | Past finding about a pane mark; nothing critical, no longer asserted. |
| `TestLoopAgreesWithState_APIError` | A log-only cross-check; nothing critical. |

### `claudeengine`

| Removed test | Now held by, and the assertion that fails on a break |
|---|---|
| `TestAuditForksIncremental_NilMapEquivalentToAuditForks` | `TestAuditForks_FreshSubagentReadFromMeta`: fork count. |
| `TestAuditForksIncremental_ParentFactsUnaffectedBySeenSet` | `TestAuditForksIncremental_SeenSetFiltering`: parent write and bash facts. |
| `TestAuditForks_NamedForkSpawnsCountOnlyNamedForks`, `TestAuditForks_ParentWriteMissingPathKeyCountedNotPanicked`, `TestAuditForks_MissingSubagentsDirYieldsZeroForks` | `TestAuditForks_ParentWritesAndBashInOrder`: spawn counts, the path-less write counted, empty non-nil `Forks`. |
| `TestAuditForks_ExistingZeroForkAndForkFactsUnchanged` | Nothing further guarded: empty write facts of a session with no writes. |
| `TestAuditForkTranscript_UnterminatedFinalLineStillCounted` | `TestForEachTranscriptLine_EdgeCases`: the line without a trailing newline is counted. |
| `TestForEachTranscriptLine_StreamsRatherThanMaterialising` | Memory use only; nothing critical, no longer asserted. |
| `TestParseEvents_StopWithRunningBackgroundTaskIsWaiting`, `_RunningForkEntryCarriesDescriptionAsLabel`, `_RunningShellEntryYieldsShellTask`, `_ShellEntryLabelFallsBackToDescriptionThenID`, `_PayloadListIsTheWholeOutstandingListAndTranscriptIsUnread`, `_TranscriptOnlyBashYieldsShellTask`, `_StopWithoutTaskListReadsBareForkLaunchAsWaiting`, `_StopWithCompletedTasksAndCleanTranscriptIsStop`, `_MatchingTaskNotificationIsStop`, `_MissingTranscriptIsStop`, `_StopWithNothingOutstandingCarriesNoList` | Rows of `TestParseEvents_BackgroundTasksKeyIsAuthoritativeOverTranscript`: kind, message and `Outstanding`. |
| `TestParseEvents_RawPreservesSurroundingWhitespace` | `TestParseEvents_LenientFixture`: exact `Raw` of a padded line. |
| `TestParseEvents_EmptyInput` | Nothing further guarded; `TestParseEvents_LenientFixture` skips blank lines. |
| `TestContextTokens_LastMainChainAssistantEntry`, `_FollowsTranscriptNamedByEachStop`, `_BoundaryAfterLastAssistantIsTheReading`, `_AssistantAfterBoundaryWins` | Rows of `TestContextTokens_IgnoresSidechainAndZeroUsage`: the whole reading. |
| `TestReadContext_NoQualifyingEntryIsUnknown` | A row of `TestContextTokens_Unknown`. |
| `TestCompactedSince_NoBoundaryInTranscript` | A row of `TestCompactedSince_DegradesToNotFound`. |
| `TestCompactedSince_ReadsTheTranscriptNamedByTheTurnEnd` | `TestCompactedSince_CountsTurnEndsAfterTheBoundary`: boundary time. |
| `TestPrepare_SkipSkillLoadTurn` | A row of `TestPrepare_SkillsDeferPromptPointer`. |
| `TestSessionNameDrift` | `TestSessionNameDrift_FollowsAGrowingTranscript` (latest title wins) and `TestSessionNameDrift_ChecksTheWholeHeadOfATranscriptThatStartedShort` (no title). |
| `TestEngineConstructorsSetTheTranscriptWait` | Timing of an advisory nudge only; no longer asserted. |
| `TestValidateBatchingNudge` | `TestPrepare_BatchingNudgeHook`: the refusal path. The other bounds guard an advisory nudge and are no longer asserted. |
| `TestSkillLoadMessage_IsOneSlashlessLineNamingEverySkillInOrder` | `TestClassifySkillLoad`: the message matched against a transcript. The one-line, no-slash shape is no longer asserted. |
| `TestBuildSettings_MatchesGolden` (and `settings-golden.json`) | Wording pin. Installed denies are held by `TestBuildDenyNotice_MatchesInstalledDenies`, `TestBuildSettings_DenyToggleMatrix` and `TestBuildSettings_RecordingHooks`. |
| `TestBuildDenyNotice_SentenceContent` | Wording pin; its foreign-script rule moved to `TestBuildDenyNotice_MatchesInstalledDenies`. |

These are now rows of `TestHookCommands_RunUnderTheirShell`, each asserting its command's output, exit and recorded events:

| Removed test | Rows |
|---|---|
| `TestRecordingHooks_AppendStampThenPayload` | recording-hook rows |
| `TestTurnHook_GetsThePayloadAndTheEngineNameWithoutPrinting`, `TestTurnHook_LeavesTheCommandsExitStatusToTheRecording` | turn-hook rows. Exit status is now checked as zero or non-zero, not compared with a run without a turn hook. |
| `TestTurnHook_MergedCreelStopRunsItOnEveryTurnEnd`, `TestCreelStopHook_RecordsATurnEndOnlyWithoutABlock` | creel-stop rows |
| `TestCreelMailHook_RunsLymOnlyWhenTheStrandsFlagStands` | creel-mail rows |
| `TestStandingDenies_RenderedCommandsGrepThePayload` | standing-deny rows |
| `TestShellGuardDenies_PythonRowAsksTheHubOnAMatch` | python-deny rows |
| `TestStatusLineCommand_PrintsTheCachedLineUntilItFallsDue` | status-line rows |
| `TestRunPluginHook` | plugin-hook rows, which drive `RunPluginHook` |
| `TestEnvFile_DefaultStdinIsDevNull` | env-file rows |

### `codexengine`

| Removed test | Now held by, and the assertion that fails on a break |
|---|---|
| `TestCreelHookCommands`, `TestHookCommands_RecordAndStamp`, `TestGuardCommand_DeniesAMatchingCommand`, `TestGuardCommand_PythonRowAsksTheHubOnAMatch`, `TestQuestionDenyCommand_DeniesAQuestionTool`, `TestWakeIdle` | `Creel_`, `Record_`, `Activity`, `Guard_`, `Python_`, `QuestionDeny_` and `WakeIdle_` rows of `TestHookCommands_RunUnderSh`: output, recorded events and the stand-in's call. |
| `TestLocalPath` | `TestBatchingNudge` read rows resolve a `file://` directory. The Windows drive path is no longer asserted; a break costs one nudge. |
| `TestRecordEditAppendsAcrossCalls` | A `TestRecordEdit` row wants both calls' records. |
| `TestPrepare_ReadiesHome` | `TestPrepare_Launch`: links, trust record and whole `config.toml`. |
| `TestRenderConfigTOML` | The same `config.toml` comparison. Quoting a root that holds a quote is no longer asserted. |
| `TestLoadConfig_SandboxModeLayers` | `TestPrepare_RefusesBeforeWriting` refuses the key in the local layer. Precedence is the config module's own. |
| `TestLoadConfig_AcceptsBatchingNudgeEdges` | `TestPrepare_SwitchedToolHooks` loads a zero `lookup_run`. Nothing asserts that a zero `context_tokens` loads; a break that refused it would name the key. |
| `TestExpandHomePath` | `TestPrepare_RefusesBeforeWriting` (relative home) and `TestPrepare_ExpandsHomeInWritableRoots`. |
| `TestSkillLoadMessage`, `TestSkillLoadMessage_ExpandsAHomeRoot` | `TestClassifySkillLoad`: the load line's paths, order and omitted skill. `TestPrepare_ExpandsHomeInWritableRoots`: a tilde skill root. |
| `TestClassifySkillLoad_NewerVersionAfterTheLine` | `TestClassifySkillLoad`'s check after a newer version. |
| `TestPrepare_SkillsLoadFirst`, `TestPrepare_SkipSkillLoadTurn` | `TestPrepare_SubagentTerms`: first turn and prompt line of every row. |

One sandbox probe case that started a real exit-0 process is also gone;
`TestSandboxProbeAnswer` asserts the answer for that status without a process.

## To check

- **Windows coverage** of `claudeengine/hookcmd_integration_test.go`:
  the file is `!windows`, so none of its assertions compile there.
  That covers the env-file, status-line, recording-hook, turn-hook, creel-stop, creel-mail, standing-deny
  and python-deny rows, whose replaced tests had no build constraint.
  Each replaced rule has a row on every other host, the Windows-rendered env-file rows included.
- **After figures**: confirm they match the tree being merged, `internal/shuttleengine/limitrule_test.go` included.
- **"Text file busy"** in `codexengine/hookcmd_test.go` `creelCases`:
  the parallel rows run a stand-in `lym` written once before them.
  Check that no row writes an executable of its own; one passing run does not rule out this race.
- **Default re-prompt line** in `internal/shuttleengine/gate_pending_test.go`:
  the newline half of the assertion has not been shown to fail on a break,
  since a newline in the text stops the test before it.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
