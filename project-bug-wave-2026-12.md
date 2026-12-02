# P5 Bug and enhancement wave of 2026-12-01: notes bundled into darn tasks by package

Rendered 2026-12-02 07:14 UTC; every age below is as of then.
Under: [Board](README.md).

[`bug-wave-2026-12`](design-bug-wave-2026-12.md) · Age 16h · Owner `neve`

Groups the darn tasks bundled from the board's bug and enhancement notes on 2026-12-01, each bundle holding notes whose fixes touch the same packages (operator, 2026-12-01).

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T22 | **beam.pull_request loses merge-in, and lym beam ready waits at the pull request under review** | [`beam-pull-request-modes`](design-beam-pull-request-modes.md) | darn | halted · Code-Bouncer | neve |  | 1d<br>16h | config, landing, batten |
| T23 | **Claude accounts: migrate retired keys, pick by quota about to expire, show accounts in the README Settings** | [`claude-account-followups`](design-claude-account-followups.md) | darn | halted · Code-Bouncer | neve |  | 19h<br>16h | claude, config, batten, board, gate |

## Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T20 | **lym gate test selects one test of any tier, prints every finding and names memory holders** | [`gate-filter-report-fixes`](design-gate-filter-report-fixes.md) | darn | T39 |  |  | 22h<br>14h | gate, dotnet |
| T25 | **Fabric removes every branch a pair made, keeps another run's landing commit, and opens one repository handle per run listing** | [`fabric-branch-and-handle`](design-fabric-branch-and-handle.md) | darn | T13 |  |  | 1d<br>16h | fabric, batten, dobby |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T26 | **Cold gate fixer updates a stale allowlist entry instead of changing behaviour** | [`cold-fixer-changes-behaviour`](design-cold-fixer-changes-behaviour.md) | darn | T20 |  |  | 22h<br>16h | gate |
