# Claude accounts: migrate retired keys, fairer pick, README rows

## What changes

### Retired account keys migrate into registered accounts

After the switch to numbered accounts, a machine file that still held the retired `claude.accounts` list and `claude.account_pins`, with `claude.registered_accounts` empty, registered no account.
Every session then ran on the default login, and only a log warning said so.

A launch and every account verb (`lym claude account set|show`, the status line, the creation pick, the usage-limit switch) now migrate such a file first, under a lock beside it:

- each list entry of positive weight whose `config_dir` is the home directory's `.claude-account<n>` registers `n`, keeping its valid `windows` thresholds;
- the usage record the old build kept under the entry's name is merged into `n`'s record, its block included, so the first pick is not blind;
- both retired keys are then removed, and an info line names the numbers registered.

A file that already registers an account is left as it is, and so is a list naming no numbered directory; its warning stays.

### The pick takes the account whose quota would go unused first

The pick took the account with the lowest used percentage, whatever its reset times.
It now weighs each window's headroom, its threshold or 100 less its use, against the hours left to its reset.
Both the five-hour and the seven-day window count.
It takes the account whose headroom a reset would discard fastest.

- A window whose reading has reset, and every window of an account with no reading, counts as fresh: its whole headroom over its whole length.
- A window that an account with readings never reported is one its plan lacks; it counts as unlimited and sets no pace.
- Thresholds, usage-limit blocks, the fallback to the earliest block end and the tie to the lower number are unchanged.

With the operator's example, an account with 40 % left that resets in 30 minutes (80 points an hour) now goes before one with 60 % left that must last four hours (15 points an hour).

`lym claude account show` names each account's fastest-expiring window in place of its used percentage.
It ends with the account a new `auto` worktree would take now, and why.

### README Settings shows the hub settings as table rows

The loose line under the Settings table becomes a second table, `Hub setting | Value`, with rows for:

- gate slots, the farm (`off`, or on with this machine's listener), the default recipe and the default profiles;
- each Claude account registered on the rendering machine, with each window's use, reset time and the age of the reading, or `not reported`;
- the account a new `auto` worktree gets now, with the reason;
- a warning when no account is registered, or when a retired account key is still set, each with its way forward.

The engine's `AccountKeeper` gains `AccountOverview`, which reads all of this without writing, and `hubgeom.BeamModes` maps it into board types.
A status line reading now stamps each window with `read_at`, the time it was taken.
A config write to `gate.farm` re-renders the board, as one to `gate.slots` does.

## Design decisions

- The migration runs where accounts are used rather than in a config reconcile, since no reconcile reads or rewrites the machine layer.
  `AccountOverview` never migrates, so a README render writes no config.
- `claude.account_pins` has no counterpart in the registered accounts and is dropped; the info line names `beam.account` as its replacement.
  An entry of weight 0 was retired under the old rules and registers nothing.
- Usage is seeded only by the migration, from the record kept under the old account name.
  A number registered by hand has no earlier record to seed from, so its first pick counts its windows as fresh.
- After a migration, a session that ran under a non-numbered directory of the old list is found by the transcript search only through its run directory's recorded `config_dir`, since the list itself is gone.
- The hub's max runs stays the last column of the beams' table.
- A write to `claude.registered_accounts` does not re-render the board: the board's settings reader names no engine's config keys.
  The account rows refresh at the next board write, like the usage readings they show.
  Each render's reading ages differ, so a board write's README diff carries them.

## Tests

- `TestClaude_MigratesTheRetiredAccounts` reaches the migration through `ShowAccounts`.
  It fails on the merge base, where the retired list registers nothing.
- `TestPickAccount` is rewritten for the new pick, with the operator's example as a row.
  `TestExpiringQuota_Text` pins the reason text.
- `TestClaude_AccountOverview` pins the overview and its warnings, and `TestBeamModes` pins the farm and accounts it reads.
- The `ShowAccounts`, `SetAccount`, `PickAccount` and `RecordStatusLine` tests follow the new report lines, the new pick and the `read_at` stamp.

## Merge danger

**Door:** one-way
**Blast radius:** accounts

The migration deletes `claude.accounts` and `claude.account_pins` from each machine file it migrates, so a revert does not bring them back.
Usage records gain `read_at`, which an older binary ignores.
A wrong pick or migration moves new worktrees onto a different Claude account, or refuses `auto` launches.
