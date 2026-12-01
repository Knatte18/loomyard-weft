# Numbered Claude accounts, a most-quota-left pick and an account field

Claude accounts are now numbers instead of configured names.
Account `<n>` is the login in `~/.claude-account<n>`, derived from the number; `default` is the login in `~/.claude`.
A hub registers the numbers it may use in `claude.registered_accounts`, a machine-layer map from number to the per-window thresholds.
The machine layer is per hub, so one hub on a machine can register only account 1 while another registers 1 and 2.

## Claude engine

- **Registration.**
  `claude.registered_accounts` replaces the `accounts` list, its names, `config_dir`, weights and `account_pins`.
  It is an open map whose entries `lym config claude --layer machine --set registered_accounts.2.windows.five_hour=90` reaches one key at a time.
  The load refuses a key that is no positive decimal number, an unknown window or a threshold outside 1 to 100,
  and refuses the key in a tracked layer.
- **Retired keys.**
  `accounts` and `account_pins` join the spec's `RetiredKeys` as machine keys.
  A machine file that still holds them loads as if it did not, so no launch is refused after the deploy.
  The load warns once per process for each file and key set, naming `lym config claude --layer machine` with one `--unset` per key the file holds.
- **The pick.**
  At worktree creation, and at a usage-limit switch excluding the account that hit the limit,
  the pick takes the logged-in registered account with the lowest use.
  An account's use is its highest used percentage over its unexpired windows, every window weighed,
  so an account with a high five-hour window loses even when its seven-day window is nearly empty.
  An unread account counts as unused, a tie goes to the lower number,
  and a blocked or over-threshold account is passed over.
  When every candidate is passed over, the creation pick takes the one whose block ends first; the switch takes none.
  The weights and their counters are gone.
  On macOS an account counts as logged in when its directory exists; elsewhere it needs its `.credentials.json`.
- **Launch.**
  A worktree whose entry names a registered number exports that account's directory as `CLAUDE_CONFIG_DIR`, as before.
  Every session now gets the account status line, also in a hub that registers no number.
  The line reads `account2: [5h: 1%] [7d: 0%]`, with one bracket per window the reading holds, or `default: ...` for the default login.
  `lym claude statusline` records readings for `default` and the registered numbers only.
- **Transcript search** covers `~/.claude`, every registered number's directory,
  the directory of the number the worktree's entry names, even after that number left the registration,
  and the env module's `CLAUDE_CONFIG_DIR`.
- `lym claude account set` takes a registered number.
- `shuttleengine.AccountKeeper` gains `CheckAccountNumber`, which refuses a number the hub does not register on this machine.

## Board entry's account field

- `boardengine.Task` gains `account`, stored as text: `default`, `auto` or a positive account number, empty for unset.
  A task, a note and a plain project carry it, and a note keeps it on promotion.
  A beam project refuses it, naming `lym config beam --set account=<value>`.
  Setting a project's beam flag refuses a project holding an account or run settings.
- `lym board upsert` takes `account` as text or a JSON number, and `lym board promote` takes `--account`.
  Both pass the caller check that guards `run_settings` and `profile`.
  On the entry's owner machine, a number the hub does not register there is refused,
  naming the registered numbers, `default`, `auto` and the `lym config claude --layer machine` set that registers it.
  A write from another machine is stored and left to the owner machine.
- A change of `account` is no scope change, so an entry a run holds takes it,
  and the write returns a notice that the running worktree keeps its account and that `lym claude account set` in the pair moves it.
  The replay merge carries `account` as a field beside `profile`.
- An entry's `run_settings` and a run profile's block refuse `beam.account`, naming the entry's `account` field,
  so an entry holds its account in one place.

## Design decisions

- **The owner check reads the board.**
  `Board.EntryOwnedElsewhere` judges a held entry by its effective owner.
  It judges a new entry by its payload's project, else by the prime's owner.
  An owner of `""` reads as this machine.
- **The registration check goes through the engine registry.**
  The board CLI reads the registered numbers through `shuttleengines.AccountKeeper`,
  so `claude.registered_accounts` and its refusal text stay in the Claude engine.
- **Every worktree is picked, the prime included.**
  The prime and beam exclusions belonged to the retired pins.
- **The switch.**
  A session on `default` has its usage limit recorded under `default`, and its worktree is not switched,
  since only a registered number takes part in the pick.
- **A session on an unregistered directory.**
  A session the env module points at a directory no registered number names records its status-line reading as `default`'s.
  Its `account.json` names no account.
- **Usage records** are keyed by number or `default`.
  A record a named account left behind is ignored, and the account file's counters are no longer written.
- **The transcript search does not read `account.json`.**
  The search for a session launched under an env-module `CLAUDE_CONFIG_DIR` still reads that directory from the env module,
  since a launch still honours it.
  The transcript readers are handed no run directory, so they cannot read a session's `account.json`.
  Reading the directory a session's `account.json` records belongs with the change that stops launches honouring the env module's directory.
- **Where the board verb tests run.**
  The tests of the account field on `upsert` and `promote` run in the board CLI's suite, which resolves the hub through git,
  since the owner-machine and registration checks read the resolved worktree.
  The replay merge, the promotion and the beam-flag refusal have engine-level tests that start no process.

## Merge danger

**Door:** one-way
**Blast radius:** claude
