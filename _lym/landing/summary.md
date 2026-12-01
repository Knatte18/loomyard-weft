# beam.account and per-worktree Claude account rows checked at launch

## What changes

`beam.account` is a per-task beam setting with template value `default`.
It takes `default`, `auto` or a positive account number, given as a YAML integer or as text, and is read as text.
The prime's and each beam's `beam.yaml` carry it; the hub's default `beam.yaml` refuses it like the other per-task keys.
`dobbyengine.LookupAccount` reads it and names the file that set it.
A task's own worktree files never set it, so a task takes the value of the beams above it and the prime's.

The Claude engine never reads the board or the beam settings.
`hubgeom.EngineWorktree` tells it the worktree's `beam.account` and the file that set it,
through a new `shuttleengine.Worktree.Account` closure that reads the setting when called.
`Worktree.Names` is gone, since nothing reads it any more.

The machine-local account file gains a `rows` key: per worktree the setting it was resolved from and the account it runs under.
For `auto` that account is the registered number with the most quota left.
The old `worktrees` and `picked` maps stay in the file unread, so an older build still decodes it.

Only a launch, the creation pick and `lym claude account set` write a row or run a pick:

- A task worktree with no row resolves its value at its next launch and writes the row, which then holds for the worktree's life.
- The prime and a beam resolve their value at each launch.
  A fixed value rewrites the row when it differs.
  `auto` keeps the row's account while the row says `auto` and the hub still registers that number, and picks otherwise.
- Every launch checks the row's number against `claude.registered_accounts`.
  A fixed number the hub no longer registers refuses the launch.
  The refusal names `lym claude account set` for a task worktree, `beam.account` for the prime or a beam,
  and `lym config claude --layer machine`.
  An `auto` row on such a number takes a new pick and rewrites the row.
- A number whose directory holds no login refuses the launch naming the directory; on macOS the check is the directory's existence.
  `auto` with no candidate refuses naming `claude.registered_accounts`.
  No path falls back to `default` or to another number.
- A resume probe and a transcript read only read the row, and read a worktree with none as `default`.

A launch on `default` unsets `CLAUDE_CONFIG_DIR`, so an `env.vars` `CLAUDE_CONFIG_DIR` no longer reaches a Claude session.
A launch on `<n>` exports the expanded `~/.claude-account<n>`.
`account.json` records `default` or the number.
A recorded account of any other form, such as a name an older record holds, counts as none.

`PickAccount`, the call that runs when a worktree is made, now resolves the value and writes the row,
whatever the number of registered accounts.
With `keepEntry` a usable row is kept.
The new `AccountKeeper.DropAccount` removes a worktree's row, for the worktree's teardown to call.

`SwitchAccount` records the usage-limit block on the launched account, whatever account it is.
It switches only a worktree whose row says `auto`, to the best other registered account with headroom, with no fallback, and the row keeps `auto`.
A fixed row, a missing row and an `auto` row with no candidate answer false.
An `auto` row with no recorded launched account takes the row's own account as the launched one and excludes it.

`lym claude account set <default|auto|number>` writes a task worktree's row as a launch would resolve it.
A number must be registered and hold a login, and `auto` takes the pick.
It refuses the prime and a beam worktree, naming `beam.account` in that worktree's `beam.yaml`.
It refuses a session whose `LYM_STRAND_NAME` carries a task's slug, naming the `env -C <worktree>` route for the operator or the hub orch.
`lym claude account show` prints the row, the `beam.account` it follows with the file that set it,
and per registered number its windows, block and readings.

Why: a fixed account must hold for a worktree's life and wait out its limits, since a project's data may be bound to one account,
while `auto` spreads load and moves at a limit.
The account a worktree runs under belongs to the machine, so a machine that takes a worktree over resolves it again from the setting.

## Design decisions

- The prune of absent worktrees from the account file is gone, with `Worktree.Names`.
  A torn-down worktree's row is dropped by `DropAccount`, and a new worktree's creation writes a fresh row over any its name still holds.
- `LookupAccount` takes the task's own name and skips the chain anchors of that name.
  A chain that leaves out a task worktree absent on this machine therefore still reads its parents.
- An `auto` row whose registered account lost its login refuses the launch naming the directory, as a fixed number does, rather than picking anew.
- An engine told no worktree launches on `default` and unsets `CLAUDE_CONFIG_DIR`.
- The strand-name refusal of `account set` lives in `claudecli`, beside the environment read; the engine's `SetAccount` refuses the prime and a beam.
  A beam orch's strand name carries the beam's slug, so a beam orch is refused too; the prime's orch is not.
- Waiting out a usage limit in a run whose switch answers false is not part of this change.
  Until it lands, such a run takes today's path for an unswitched limit.
- The transcript search still covers the env module's `CLAUDE_CONFIG_DIR`, so a session launched there before this change is still found.

## To check by hand

- In a hub with `beam.account: 2` in the prime's `beam.yaml`, start the orch and confirm the pane exports `CLAUDE_CONFIG_DIR=<home>/.claude-account2`.
  Change it to `default` and confirm the next launch unsets it.
- In a task worktree, run `lym claude account set auto`, then `lym claude account show`, and confirm the row and the picked number.
- On macOS the login check is the directory's existence; it was not run there.

## Merge danger

**Door:** two-way
**Blast radius:** claude
