# A board entry names the Claude account its run uses

`board-entry-claude-account` · Note · feature, board, claude, batten

## Seen (2026-12-01)

A task worktree gets its Claude account when it is made, picked by `claude.accounts` weight and headroom, and switches on a usage limit.
`claude.account_pins` pins the hub or its prime and beams to one account, and `lym claude account set <account>` changes one worktree after it exists.
Nothing lets the operator choose the account for a task before its run starts, so steering a costly run to a fresh account means waiting for its worktree and switching it by hand.

## Idea

An optional `account` field on a board entry, like `profile`, naming one of the machine's `claude.accounts` by number or name, shown as a column in `lym board list --text` and the README.
The run's worktree takes that account instead of the weighted pick, and keeps the switch on a usage limit unless the entry says the account is strict.
An entry with no `account` keeps the weighted pick.
`claude.accounts` stays machine-local, so a board value names an account another machine may lack: there the field is ignored with a logged notice.
