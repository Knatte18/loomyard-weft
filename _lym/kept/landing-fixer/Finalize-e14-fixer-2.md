verdict: fixed

## Parent changes

## Fixes

- a3d8b5061 — `TestModules_EveryTemplateKeyClassified/claude` now expects claude's LocalDenied to hold `account_letters` and `account_numbers` and its MachineKeys to be `[account_numbers]`, the classification D3 and the PATTERN-config-layers constraint give.
- 9e906d680 — `TestTmuxIsolation_EveryTestPackageRunsThroughTmuxkitMain`: `internal/beamsetting` gains a TestMain that runs its tests under `tmuxkit.Main`.
- c4343b712 — `TestCLIForm_EveryCommand`: `lym claude login` and `lym claude run` write their account argument as `[<account>]`, since the command tree refuses the `[<letter>|<n>]` token; the verb test and the package doc follow, and the help text still names both forms.
- 9e94a5ff5 — `TestResolveWorktreeAccount_WritesOrRefusesTheRow` expects the worktree's row to hold letter `A` beside value and account `1`, the pick record D1 gives the row.
- 2c8247645 — `TestIntegrationDriverBootstrap_ReturnsWithoutWaitingOnTheDriver`, `TestSmokeDriverStrand_ReentrantAcrossThreeBootstraps` and `TestRecordSeedStuck_ResumeRunsDiscussion/ReseededJacquard`: the loomcli fixture seeds claude's template into a worktree's own file, which D3 refuses for any `account_letters` line, so `claudeConfigWithBinary` leaves that line out. The reseeded jacquard run failed for the same reason: its start never launched a driver, so the resume spawned one.
- The tier 2 gate run of the six failing tests in their packages passes, with 74 passed and 0 failed.
