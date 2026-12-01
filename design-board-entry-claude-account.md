# A board entry names the Claude account its run uses

`board-entry-claude-account` · Note · feature, board, claude, batten

## Seen (2026-12-01)

A task worktree gets its Claude account when it is made, picked by `claude.accounts` weight and headroom, and switches on a usage limit.
`claude.account_pins` pins the hub or its prime and beams to one account, and `lym claude account set <account>` changes one worktree after it exists.
Nothing lets the operator choose the account for a task before its run starts, and the board does not show which account a run uses.

## Operator decision (2026-12-01)

- The board decides the account: every entry carries an `account` field, and the worktree a run creates takes the account its entry names.
- Accounts are numbered, never named after a person or a plan: `1`, `2`, `3` and so on, in the order of the machine's `claude.accounts`.
  The numbering is per machine: on one machine `1` may be a private account, on another a work account.
- The field holds either a number or `auto`:
  - A number fixes the account. The orchs, beams and projects always carry `1` on this hub, which replaces the beams pin for the orch.
  - `auto` leaves the choice to the moment the run spawns its worktree, by the weight and headroom rules of `claude.accounts`, since a task can wait long between its creation and its run.
- A new entry gets the field when it is created, from a default the operator sets: a number, so that every new task uses that account, or `auto`.
- A run whose fixed account reaches its usage limit is out of scope here; today's switch on a limit stays only for `auto`.

## Idea

Add `account` to the board entry like `profile`, show it as a column in `lym board list --text` and the README, and let `upsert` and `promote` set it.
Read it where batten creates the task worktree and where an orch or beam session launches, in place of the weighted pick and the beams pin.
Add the default for new entries as a machine-layer key of `claude`, beside `claude.accounts`.
An entry naming a number the machine's list lacks falls back to `auto` with a logged notice.
