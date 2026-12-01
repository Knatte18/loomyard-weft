# The board always shows the account a running task uses

`board-shows-picked-account` · Note · enhancement, board, claude

Depends on: [`project-chain-settings`](design-project-chain-settings.md)

## Seen (2026-12-01)

T27 `gate-reuse-same-tree` ran on account 1 through an `auto` pick, and the board showed no account for it:
the entry's `account` field was empty and the pick lives only in the worktree's account row.
The operator decided on 2026-12-01 that the account a run uses is always shown.
`project-chain-settings` shows a row's picked account in `lym board list --text`,
but the README's and `board.html`'s account column shows only each entry's own value.

## Idea

Wherever the board shows a running task, show the account its sessions run under:
the README, `board.html` and `lym board list --text` show the picked account of an `auto` row beside the setting, such as `auto → 1`.
A task with no row on the rendering machine shows its resolved setting alone.
