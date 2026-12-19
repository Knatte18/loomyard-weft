```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of F21 (card 5 rows that touch process-global state).

Unchecked findings: none.

no findings

The search covered the integration test files card 5 replaces, plus `ownerset_integration_test.go` and `hubtemplates_integration_test.go`. Each process-global touch it found is accounted for:
- **Stand-in replayers and log capture:** only `TestBoltReplay_UnderAReplacedBoardReplayer` has them, and the new serial subtest covers all three of its steps.
- **`t.Setenv`:** `SkipPush` is the card's serial skip row, and `SkipGit` goes to the writer flow's skip row.
- **`registerHeddleReplay`, `installReplayers` and `boardkit.InstallReplay`:** these register once per process and are never restored, so parallel rows can share them.

Tool calls:
- One grep over those files for env, cwd, logger and replayer-registry writes. My context had an earlier grep, but it did not cover `log`/`slog` and std stream swaps.
