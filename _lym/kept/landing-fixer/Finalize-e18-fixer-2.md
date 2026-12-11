verdict: fixed

## Parent changes

## Fixes

- `2e17d0931` — fixed `TestOverview_RealFilePassesCheck` in `internal/pattern`: the `PATTERN-gitrepo-client-boundary` entry's rule text in `PATTERN.md` was 319 characters, over the 280 cap; it now reads "git runs only lym's hooks, with program-running keys overridden" in that clause, 274 characters.
- `b16383aca` — fixed `TestLintCommitRange_ReadsTheNotebookThroughTheRepositoryFilters` in `internal/notebooklint`, renamed `TestLintCommitRange_ReadsTheNotebookThroughTheOperatorsFilter`: the branch makes a filter the repository's config defines run no program, so the test now defines its smudge filter in the command scope through `GIT_CONFIG_PARAMETERS` and runs without `t.Parallel`; the assertion is unchanged.
- `2b4faf8f4` — fixed `TestCommitsNamedBy_OneBatchCheck` in `internal/websterengine`: every git call now opens with `-c` overrides, so the recording git logs each call from its subcommand on; the assertion is unchanged.
- `9265198d3` — fixed `TestEnsure_LeavesBothBeamFilesWhenThePrimeCannotTakeTheMove/RejectedCommit` in `internal/hubreconcile`: the repository's own `pre-commit` hook no longer runs, so the test fails the commit after staging by holding the branch's ref lock; the assertions are unchanged. `lym gate test --tier 2 ./internal/notebooklint ./internal/websterengine ./internal/hubreconcile` passes 1469 of 1469 after the three test fixes.
