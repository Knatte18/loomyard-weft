# P5 Bug and enhancement wave of 2026-12-01: notes bundled into darn tasks by package

Rendered 2026-12-02 09:00 UTC; every age below is as of then.
Under: [Board](README.md).

[`bug-wave-2026-12`](design-bug-wave-2026-12.md) · Age 17h · Owner `neve`

Groups the darn tasks bundled from the board's bug and enhancement notes on 2026-12-01, each bundle holding notes whose fixes touch the same packages (operator, 2026-12-01).

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T26 | **Cold gate fixer updates a stale allowlist entry instead of changing behaviour** | [`cold-fixer-changes-behaviour`](design-cold-fixer-changes-behaviour.md) | darn | starting · Worktree-Create | neve |  | 23h<br>17h | gate |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T25 | **Fabric removes every branch a pair made, keeps another run's landing commit, and opens one repository handle per run listing** | [`fabric-branch-and-handle`](design-fabric-branch-and-handle.md) | darn | T29 |  |  | 1d<br>1h | fabric, batten, dobby |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T20 | **lym gate test selects one test of any tier, prints every finding and names memory holders** | [`gate-filter-report-fixes`](design-gate-filter-report-fixes.md) |  | 1d<br>16h | gate, dotnet |
