# A board entry names the Claude account its run uses

`board-entry-claude-account` · Note · feature, board, claude, batten

## Seen (2026-12-01)

A task worktree gets its Claude account when it is made, picked by `claude.accounts` weight and headroom, and switches on a usage limit.
`claude.account_pins` pins the hub or its prime and beams to one account, and `lym claude account set <account>` changes one worktree after it exists.
Nothing lets the operator choose the account for a task before its run starts, and the board does not show which account a run uses.

## Operator decision (2026-12-01)

- The board decides the account: every entry, task and project alike, carries an `account` field, and the worktree a run creates takes the account its entry resolves to.
- The field holds `default`, a number, or `auto`; `default` is what an entry holds when nothing else is set.
  - `default` is the machine's own login: the account under `~/.claude`, run with no `CLAUDE_CONFIG_DIR`. Which account that is stays the operator's free choice on each machine.
  - A number and `auto` are opt-ins.
- Accounts are numbered, never named after a person or a plan: `1`, `2`, `3` and so on.
  Account `<n>` has its own directory `~/.claude-account<n>`, account `1` included, logged in there separately.
  `account: 1` uses `~/.claude-account1`, even when that is the same login as `default`.
  The numbering is per machine: on one machine `1` may be a private account, on another a work account.
- A number fixes the account's directory.
- `auto` leaves the choice to the moment the run spawns its worktree, since a task can wait long between its creation and its run.
  It takes the numbered account with the most quota left, read from the usage each account last reported, with no fixed weights.
  An account with no reading yet counts as unused.
- A project's value is the rule inside it: an entry that sets nothing takes its project's value, and a project that sets nothing takes its parent's, up to the root project P0.
  Setting P0 to `1`, with nothing below it set otherwise, keeps every run of the hub on account 1, with the machine's `default` unchanged.
- An orch or beam session runs under its own project's value, which replaces the beams pin.

## Open

- Whether a run on a fixed number switches account at a usage limit, or stops.

## Idea

Add `account` to the board entry like `profile`, show it as a column in `lym board list --text` and the README, and let `upsert` and `promote` set it.
Resolve it through the project chain where batten creates the task worktree, and write the result as the worktree's row in the hub's account file under `_bolt/.lym/claude/`;
an orch or beam session resolves it for its own project when it launches.
Derive each numbered account's directory from its number, so `claude.accounts` keeps only the windows per number, and drop the names, the weights and `claude.account_pins`.
An entry resolving to a number whose directory is missing or not logged in falls back to `default` with a logged notice.
