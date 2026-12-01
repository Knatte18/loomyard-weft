# Resolve each worktree's Claude account row at launch from beam.account

A worktree's Claude account is now a row in the hub's machine-local account file.
Each Claude launch resolves and checks that row, and `beam.account` is the setting the row follows.
Before, a pick made once at worktree creation decided the account, and an `env.vars` `CLAUDE_CONFIG_DIR` reached a launch whenever no account export applied.

## What changes

- `beam.account` joins `beamsetting`'s per-worktree keys, with template value `default`.
  It takes `default`, `auto` or a positive integer, as a YAML integer or as text, and answers it as text.
  The prime's and each beam's `beam.yaml` carry it, and the hub's default `beam.yaml` refuses it through `DefaultDenied`.
- `dobbyengine.LookupAccount` reads it over the same chain as the other per-worktree settings, and returns the file that set it.
  A task worktree's own files never set it, so a task's value comes from the beams above it and the prime.
- `hubgeom.EngineWorktree` fills `shuttleengine.Worktree.Account` with the resolved value and its place.
  This replaces the `Names` callback.
  `claudeengine` never reads settings itself, so the dependency still runs from `hubgeom` to the engine.
- The account file gains a `rows` key, holding per worktree the setting's `value` and the `account` it runs under.
  For `auto`, `account` is the number the pick took.
  The old `worktrees` map stays in the file and is no longer read, so an older build still decodes the file.
- Every Claude launch settles its worktree's row before it builds the environment:
  - A worktree with no row resolves its setting and writes the row.
  - A task worktree's held row is checked against `claude.registered_accounts`.
    A fixed row on a number the hub no longer registers is refused.
    An `auto` row on such a number is picked again.
  - The prime and a beam resolve their own project's value at each launch.
    A fixed value rewrites the row when it differs.
    An `auto` value keeps the row's account while the row says `auto` and the hub still registers that account.
  - A number whose directory is missing or holds no login refuses the launch and names the directory.
    On darwin the check is the directory's existence.
  - No path falls back to `default` or to another number.
  - Each refusal names its way forward, including `lym config claude --layer machine` where registration is the fix.
- A launch on `default` unsets `CLAUDE_CONFIG_DIR`, and a launch on `<n>` exports the expanded `~/.claude-account<n>`.
  An `env.vars` `CLAUDE_CONFIG_DIR` no longer reaches a Claude launch.
  `account.json` records `default` or the number, and a recorded account of any other form reads as none.
- `SwitchAccount` records the usage-limit block on the launched account, `default` included, when the run recorded a known account.
  It switches only an `auto` row, to the pick that excludes the launched account, with no fallback.
  A fixed row, a missing row and an `auto` row with no candidate left report false.
- `lym claude account set <default|auto|number>` writes a task worktree's row.
  It refuses the prime and a beam worktree, naming `beam.account` in that worktree's `beam.yaml`.
  It refuses a session whose `LYM_STRAND_NAME` carries a task slug, and names the `env -C <worktree>` route.
  It refuses an unregistered number and a number with no login.
  `lym claude account show` prints the row, the setting and where it was set, and each registered account's windows, block and readings.
- `PickAccount` resolves the value and writes the row in place of the old pick.
  The new `DropAccount` removes a worktree's row, and the old prune of absent worktrees is gone.
- The resume probe and the transcript read only read the row, and treat a missing one as before.
- `docs/reference/claude-accounts.md` and `PATTERN-config-layers` describe the new setting and rows.

## Design decisions

- Rows live in the hub's machine-local account directory and never in the hub's records.
  A machine that takes a worktree over resolves its account again from the setting.
- A task's own worktree files never set `beam.account`, so `dobbyengine.LookupAccount` skips the task's own anchors.
  The value comes from the chain above, as the pattern's per-worktree lookup rule now states.
- A recorded account that is not `default` or a number, as in an `account.json` written by an older build, reads as none.
  No block is then recorded, a fixed row waits, and an `auto` row's switch takes the row's account as the launched one.
- `SwitchAccount` returning false for a fixed row is the signal for a wait.
  This change does not add the wait itself: the run loop's handling of a false answer is untouched.

## To check by hand

- Launch a Claude session in the prime, a beam and a task worktree on a machine that registers accounts 1 and 2.
  Check that `lym claude account show` reports the row, and that an unset `CLAUDE_CONFIG_DIR` appears on `default` and the expanded directory on `2`.
- Remove `2` from `claude.registered_accounts` while a task worktree holds a fixed `2` row, and launch.
  The launch should be refused with both ways forward named.
- Run `lym claude account set auto` from a session whose `LYM_STRAND_NAME` carries a task slug.
  It should be refused with the `env -C` route named.
- No integration or regression run covers the launch against real login directories.

## Merge danger

**Door:** two-way
**Blast radius:** shuttleengine
