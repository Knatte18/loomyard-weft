# A board entry names the Claude account its run uses, inherited through projects

`board-entry-claude-account` · Task · sketch, board, claude, batten, dobby · starting · Worktree-Create

Decision record: [Sketch](decision-board-entry-claude-account.md)

## Seen (2026-12-01)

A task worktree gets its Claude account when it is made, picked by `claude.accounts` weight and headroom, and switches on a usage limit.
`claude.account_pins` pins the hub or its prime and beams to one account, and `lym claude account set <account>` changes one worktree after it exists.
Nothing lets the operator choose the account for a task before its run starts, and the board does not show which account a run uses.

The per-task beam settings (`beam.pull_request`, `land_notice`, `autonomy`, `run_watch`, `window_placement`) are inherited through worktrees only, in `internal/dobbyengine/tasksetting.go`:
the task's worktree, then the nearest beam above it, then the prime.
A plain board project, one that is no beam, takes no part, so it cannot carry a rule for its members.

## Operator decision (2026-12-01)

### The account field

- The board decides the account: every entry, task and project alike, carries an `account` field, and the worktree a run creates takes the account its entry resolves to.
- The field holds `default`, a number, or `auto`; `default` is what an entry holds when nothing else is set.
  - `default` is the machine's own login: the account under `~/.claude`, run with no `CLAUDE_CONFIG_DIR`. Which account that is stays the operator's free choice on each machine.
  - A number and `auto` are opt-ins.
- Accounts are numbered, never named after a person or a plan: `1`, `2`, `3` and so on.
  Account `<n>` has its own directory `~/.claude-account<n>`, account `1` included, logged in there separately.
  `account: 1` uses `~/.claude-account1`, even when that is the same login as `default`.
  The numbering is per machine: on one machine `1` may be a private account, on another a work account.
- `auto` leaves the choice to the moment the run spawns its worktree, since a task can wait long between its creation and its run.
  It takes the numbered account with the most quota left, read from the usage each account last reported, with no fixed weights.
  An account with no reading yet counts as unused.
- An orch or beam session runs under its own project's value, which replaces the beams pin.

### A fixed account never changes

- A number, and `default`, bind the run to that one account for its whole life.
  At a usage limit the run waits for the account's reset and never switches to another account.
- This is a hard rule, not a preference: a project may be bound to one account because its data must not reach any other,
  such as a project only a team account may process.
  No fallback, retry or limit handling may move a worktree off its fixed account.
- Only `auto` may switch account at a usage limit, to the numbered account with the most quota left.
- An entry resolving to a number whose directory is missing or not logged in stops its run with a clear error naming the directory;
  it never falls back to `default` or any other account.

### One inheritance, through the board's projects

- Settings are inherited through the board's project tree: an entry that sets nothing takes its project's value,
  and a project that sets nothing takes its parent's, up to the root project P0.
  Setting P0 to `1`, with nothing below it set otherwise, keeps every run of the hub on account 1, with the machine's `default` unchanged.
- This is one mechanism, not a second one beside the worktree chain:
  the existing per-task beam settings move onto it too, so a plain project can set `autonomy` or `pull_request` for its members as well as `account`.
- A beam is a project and the prime is P0, so today's worktree chain is the part of the project chain whose projects have worktrees.
  A project with a worktree keeps its value where it is today, in its worktree's `beam.yaml`;
  a plain project, and an entry before its worktree exists, keeps it on its board entry.
- The change should stay small: the lookup walks the project chain instead of the worktree chain,
  and reads a plain project's value from its entry; the keys, their values and their checks stay as they are.

## Idea

Add `account` to the board entry like `profile`, show it as a column in `lym board list --text` and the README, and let `upsert` and `promote` set it.
Build `TaskSettingChain` from the board's project chain, with each plain project's own value from its entry, and resolve `account` through the same lookup;
resolve it where batten creates the task worktree, and write the result as the worktree's row in the hub's account file under `_bolt/.lym/claude/`.
An orch or beam session resolves it for its own project when it launches.
Derive each numbered account's directory from its number, so `claude.accounts` keeps only the windows per number, and drop the names, the weights and `claude.account_pins`.
`SwitchAccountOnLimit` switches only a worktree whose entry resolved to `auto`.
