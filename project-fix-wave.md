# P5 Fixes: bug and enhancement notes bundled into darn tasks by package

Rendered 2026-12-03 18:06 UTC; every age below is as of then.
Under: [Board](README.md).

[`fix-wave`](design-fix-wave.md) · Age 2d · Owner `neve`

Groups the darn tasks bundled from the board's bug and enhancement notes, each bundle holding notes whose fixes touch the same packages (operator, 2026-12-01).
Each triage of the root project's notes adds its tasks here (operator, 2026-12-02).

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Gate names the farm host and keeps missing-tool skips off green** | [`gate-findings-name-farm-host`](design-gate-findings-name-farm-host.md) | darn · solid | Code-Burler-Review | neve | `A [1]` | 13m<br>12m | gate, farm, dotnet, loom |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Verify gate comment lint: dirty-tree check first, fixer told the lint verb** | [`cold-fixer-comment-lint-blind`](design-cold-fixer-comment-lint-blind.md) | darn · solid | T3 |  |  | 13m<br>12m | loom, lint, gate |
