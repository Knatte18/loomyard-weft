# Card 1 — cmd-wiring-table

**Create:**
- `plan:cmd/lym#TestRootWiring` -> `func TestRootWiring(t *testing.T)`

**Delete:**
- `cmd/lym#TestRunDispatchesToUninitializedRepoModules`
- `cmd/lym#TestRootHookSuppressedUnderTest`
- `cmd/lym#TestRootHook_NoVerboseFlagKeepsTheLevelSetAtInit`
- `cmd/lym#TestPauseSlugOverride`
- `cmd/lym#TestDetachedChild`
- `cmd/lym#TestRunCommand_MarksOnlyARunsOwnVerbs`
- `cmd/lym#TestRunTenter_MountsTenterUnderLymsName`
- `cmd/lym/exitcode_test.go`
- `cmd/lym/jsonhelp_test.go`
- `cmd/lym/shortcuts_test.go`
- `cmd/lym/prerunlogging_test.go`
- `cmd/lym/prerunseams_test.go`

**Uses:**
- `cmd/lym#ptr`
- `cmd/lym#walkCommands`
- `cmd/lym#TestRunDispatchesToBoard`
- `cmd/lym#TestCLITree_EveryCommand`

**Intent:**
Fold `cmd/lym`'s root wiring tests into one `tier0` table over the command tree (D6), the whole cut of `cmd/lym` (D1).

1. First, before anything is deleted, run `go run ./cmd/testtiming -redundancy -tags tier0,tier1 -pkg ./cmd/lym -out .scratch/test-redundancy-test-cut-cli-misc.md` from the repository root, the overview's `## Shared Decisions` command.
   Its stderr line `redundancy: github.com/Knatte18/loomyard/cmd/lym (<n> tests)` and the report's candidate list are this package's evidence.
   No guard, scanner self-test, guard rule table or stand-in contract test goes, whatever the list says (D6); the only tests this card deletes are the wiring tests below.
   A candidate outside the fold set is named in the change description's `cmd/lym` list as kept, with its D6 or D5 reason.
   Five tests a `pattern/` background cites stay whatever the list says (D5): `TestBrowserServer_OnlyTheHubViewStartsOne`, `TestFarmLanguageFacts_MatchTheShippedTable`, and the stand-in contract tests `TestFarmJobs_TheStandInAnswersAsTheGateDoes`, `TestHubFacts_TheStandInAnswersAsTheReaderDoes` and `TestMachineMail_TheStandInAnswersAsTheCarrierDoes` (D6).
   When the command fails or is refused, the card names the failure in its report and folds the wiring set below by D6 and D5's criteria alone.
2. `TestRootWiring` goes in `cmd/lym/main_test.go`, a `tier0` file, with no `//lym:` marker, since none of the folded tests carries one.
   It runs its rows serially, since rows set the environment (`LYM_TRACE_ID`, `BOARD_SKIP_GIT`), change the working directory (`t.Chdir`) or swap the global logger.
   Its rows hold, each with the assertion the folded test makes today:
   - dispatch to a module of an uninitialized repository exits 1 with `"ok":false` (`TestRunDispatchesToUninitializedRepoModules`);
   - the root hook mints no trace id and opens no durable sink under test (`TestRootHookSuppressedUnderTest`), and keeps the level set at init with no `-v` (`TestRootHook_NoVerboseFlagKeepsTheLevelSetAtInit`);
   - `pauseSlugOverride` and `detachedChild` read their hidden flags, and `runCommand` marks only a run's own verbs (the three parallel tables of `main_test.go`, each row kept);
   - `runTenter` with no program exits 125 naming the usage;
   - each help path exits 0 with no error envelope, an unknown module exits 1 with the envelope on stdout alone, and a handler failure's envelope decodes whole (`TestExitCode_HelpPaths`, `TestExitCode_UnknownModule`, `TestExitCode_HandlerFailure`);
   - the `--json` help schema at every level, and the commands that declare their own `--json` (`TestJSONHelp_Schema`, `TestOwnJSONFlags`);
   - the shortcut file against the root and the help index's shortcut rows (`TestShortcuts_FileAndRootListing`, its synthetic negatives as rows);
   - no Info or Warn log ahead of `seedStencils` in the root pre-run, and the pre-run's seam installs and its `RegisterBoltReplayer` calls (`TestPersistentPreRunE_NoInfoOrWarnLoggingAheadOfSeedStencils`, `TestPersistentPreRunE_InstallsSeams`).
3. It carries one `//testtiming:keep` line, whose reason names what each keep-marked folded test pins:
   the root hook's suppressed trace id and sink under test, exit 0 with no envelope on help paths, the unknown-command envelope on stdout alone, a handler failure's whole envelope, the JSON help schema fields, the shortcut rows against the root, and no Info or Warn log ahead of `seedStencils`.
4. The helpers of the five deleted files move into `main_test.go` unchanged in name: `setupBoardConfig`, `helpJSON`, `helpJSONCmd`, `helpJSONFlag`, `decodeHelpJSON`, `flagNames`, `commandNames`, `shortcutProblems`, `findPersistentPreRunELit`, `stmtCallsFunction`, `stmtCallsLoggerInfoOrWarn` and `selectorName`; `ptr` stays.
   No test outside the six files calls any of them, so no other caller changes.
5. `main_test.go`'s header comment names the rows it now holds and drops its mention of `exitcode_test.go` (D8); it keeps naming `main_integration_test.go`, whose `TestRunDispatchesToBoard` stays the dispatch flow beside the table.

`TestCLITree_EveryCommand` stays a serial test in `cmd/lym/clitree_test.go`, and `TestCLIForm_EveryCommand` stays apart with its `//lym:only` marker; this card touches neither.
`internal/gaterun/prebuild_integration_test.go` names `cmd/lym/main_test.go` only as a path in a temporary fixture tree, and the file stays, so nothing there changes.
The table runs in about three seconds of one `tier0` run, the time its folded tests take today.

Line budget (D1), with estimates from the test sizes on the unchanged tree: the seven tests and five files hold about 915 lines, of which the helpers that move are about 350.
`TestRootWiring` and its comments stay under 550 lines, so the package ends with no more test lines than its before figure in the overview.
The card adds one top-level test and removes fifteen.

**ImpactSummary:** Test-only inside `cmd/lym`: seven tests and five files fold into one table in `main_test.go`, helpers keep their names, no guard, production file or other package changes.
