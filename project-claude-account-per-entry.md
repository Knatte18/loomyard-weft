# P9 A board entry names the Claude account its run uses, inherited through the board's projects

Rendered 2026-12-01 08:45 UTC; every age below is as of then.
Under: [Board](README.md).

[`claude-account-per-entry`](design-claude-account-per-entry.md) · Age 16m · Owner `neve`

Groups the entries filed from the Sketch `board-entry-claude-account`: claude-numbered-accounts, account-rows-at-launch, usage-limit-wait, entry-account-field, project-chain-settings, account-at-worktree-create, account-board-column-docs.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | **Numbered Claude accounts, the most-quota-left pick, the account status line and the board entry's account field** | [`claude-numbered-accounts`](design-claude-numbered-accounts.md)<br>[Sketch](decision-claude-numbered-accounts.md) | darn · light | starting · Worktree-Create | neve | 16m<br>6m | claude, board, config, profiles |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **beam.account as a per-task setting, per-worktree account rows applied at every Claude launch, and lym claude account set and show** | [`account-rows-at-launch`](design-account-rows-at-launch.md)<br>[Sketch](decision-account-rows-at-launch.md) | darn · solid | T2 |  | 16m<br>16m | claude, shuttle, dobby, cwd, config |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **A run whose account switch answers no waits out the usage limit, and every caller that bounds a run extends its deadline by the wait** | [`usage-limit-wait`](design-usage-limit-wait.md)<br>[Sketch](decision-usage-limit-wait.md) | darn · solid | T6<br>T18 |  | 16m<br>16m | shuttle, claude, shed, arbiter, dobby, gate, loom, batten |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T24 | **Per-task settings up the board's project chain, the account row at worktree creation, and the board's account column and docs** | [`project-chain-settings`](design-project-chain-settings.md)<br>[Sketch](decision-project-chain-settings.md) | darn · solid | T2<br>T6<br>T11<br>T18 |  | 16m<br>6m | cwd, dobby, batten, board, pattern, landing, docs, heddle |
