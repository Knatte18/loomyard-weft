verdict: fixed

## Parent changes

## Fixes

- db520c621: TestJobTexts_NoNewRepeatedLine. The triage role file copied three lines of the board policy on the `note-to-task` step; it now names the board policy's Tasks section, so the rule stands in one text.
- 258a0cbaa: TestDecideHubBaseFile_SeedsFromHubPrimeOrTemplate, its beam per-task keys row. The template default is now `halts`, so seeding drops a prime's `halts`; the row seeds from a prime at `full`.
- 3ab977859: TestNotifyRunParent_CarriesTheRunsAutonomy. The prime's level is read from the Bolt checkout's beam.yaml, so the test writes `full` there instead of the prime worktree's unread file. The absent run's stamp is now `full`; the old `off` matched only because `off` was the default.
- 2f415016b: TestConfigOverRealHub, its refused autonomy_cells row. The write sets `autonomy=full`, since `off` is now refused as a level before the cells are checked.
- a17e269e4: TestPauseResumeAndRevive_WriteLiftRefuseAndTellOverTheHub. The hub sets no level, so the revive notice is stamped with the template default `halts`.
- No commit: the tier-2 cost findings on internal/battencli (13210 processes against a baseline of 10557) and internal/tendercli (1228 against 1006) were not this branch's. Task farm-skipped-tes-followup-03762e's pending measurement holds the same counts. On the parent's word, both baselines were raised with that reason. The five packages then passed at tier 2: 1860 passed, 0 failed, exit 0.
