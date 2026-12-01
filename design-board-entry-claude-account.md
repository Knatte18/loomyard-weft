# A board entry names the Claude account its run uses

`board-entry-claude-account` · Note · feature, board, claude, batten

## Seen (2026-12-01)

A task worktree gets its Claude account when it is made, picked by `claude.accounts` weight and headroom, and switches on a usage limit.
`claude.account_pins` pins the hub or its prime and beams to one account, and `lym claude account set <account>` changes one worktree after it exists.
Nothing lets the operator choose the account for a task before its run starts, and the board does not show which account a run uses.

## Operator decision (2026-12-01)

- The board decides the account: every entry carries an `account` field, and the worktree a run creates takes the account its entry names.
- The field is usually blank. Blank means the machine's default: the account logged in under `~/.claude`, run with no `CLAUDE_CONFIG_DIR`.
  Which account that is stays the operator's free choice on each machine.
- Accounts are numbered, never named after a person or a plan: `1`, `2`, `3` and so on.
  Account `<n>` has its own directory `~/.claude-account<n>`, account `1` included, logged in there separately.
  `account: 1` uses `~/.claude-account1`, even when that is the same login as the default.
  The numbering is per machine: on one machine `1` may be a private account, on another a work account.
- The field holds blank, a number, or `auto`:
  - A number fixes the account's directory. The orchs, beams and projects carry `1` on this hub, which replaces the beams pin for the orch.
  - \`auto\` leaves the choice to the moment the run spawns its worktree, since a task can wait long between its creation and its run.
    It takes the numbered account with the most quota left, read from the usage each account last reported, with no fixed weights.
    An account with no reading yet counts as unused.
- A hub-wide default for new entries, set by the operator, can be a number or `auto`:
  so every run of one repository can use account 2 alone, with the machine's default account unchanged.

## Open

- Whether a run on a fixed number switches account at a usage limit, or stops.

## Idea

Add `account` to the board entry like `profile`, show it as a column in `lym board list --text` and the README, and let `upsert` and `promote` set it.
Read it where batten creates the task worktree and where an orch or beam session launches, in place of the weighted pick and the beams pin.
Derive each numbered account's directory from its number, so `claude.accounts` keeps only weight and windows per number.
An entry naming a number whose directory is missing or not logged in falls back to blank with a logged notice.
