# P9 A board entry names the Claude account its run uses, inherited through the board's projects

Rendered 2026-12-01 08:31 UTC; every age below is as of then.
Under: [Board](README.md).

[`claude-account-per-entry`](design-claude-account-per-entry.md) · Age 1m · Owner `neve`

Groups the entries filed from the Sketch `board-entry-claude-account`: claude-numbered-accounts, account-rows-at-launch, usage-limit-wait, entry-account-field, project-chain-settings, account-at-worktree-create, account-board-column-docs.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Draft (7)

| # | Task | Slug | Recipe | After | Queue | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T2 | `draft` **Numbered Claude accounts, claude.registered_accounts, the most-quota-left pick and the account status line** | [`claude-numbered-accounts`](design-claude-numbered-accounts.md)<br>[Sketch](decision-claude-numbered-accounts.md) | darn · light |  |  | 1m<br>1m | claude |
| T6 | `draft` **beam.account as a per-task setting, per-worktree account rows applied at every Claude launch, and lym claude account set and show** | [`account-rows-at-launch`](design-account-rows-at-launch.md)<br>[Sketch](decision-account-rows-at-launch.md) | darn · solid | T2 |  | 1m<br>1m | claude, shuttle, dobby, cwd, config |
| T11 | `draft` **A run whose account switch answers no waits out the usage limit, and every caller that bounds a run extends its deadline by the wait** | [`usage-limit-wait`](design-usage-limit-wait.md)<br>[Sketch](decision-usage-limit-wait.md) | darn · solid | T6<br>T18 |  | 1m<br>1m | shuttle, claude, shed, arbiter, dobby, gate, loom, batten |
| T23 | `draft` **The board entry's account field: values, upsert and promote, the owner-machine registration check and its refusals** | [`entry-account-field`](design-entry-account-field.md)<br>[Sketch](decision-entry-account-field.md) | darn · light | T2 |  | 1m<br>1m | board, config, profiles |
| T24 | `draft` **Per-task settings inherited up the board's project chain, with a plain project's run_settings** | [`project-chain-settings`](design-project-chain-settings.md)<br>[Sketch](decision-project-chain-settings.md) | darn · solid | T23<br>T6<br>T11<br>T18 |  | 1m<br>1m | cwd, dobby, batten, board, pattern |
| T25 | `draft` **A task worktree takes its account row when batten or adopt makes it, and its teardown drops the row** | [`account-at-worktree-create`](design-account-at-worktree-create.md)<br>[Sketch](decision-account-at-worktree-create.md) | darn · light | T24 |  | 1m<br>1m | batten, landing |
| T26 | `draft` **The board's account column, lym board list --text's resolved account, the accounts doc and the glossary line** | [`account-board-column-docs`](design-account-board-column-docs.md)<br>[Sketch](decision-account-board-column-docs.md) | darn · light | T24 |  | 1m<br>1m | board, cwd, docs, heddle |
