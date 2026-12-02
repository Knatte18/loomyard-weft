# Machine-wide Claude account registry, login and run, account launchers

The Claude accounts a machine holds become one machine-wide registry instead of a per-hub setting.
An account belongs to the machine, so a per-hub `claude.registered_accounts` could never register it once for every hub.
The registry also lets the operator log an account in without a command line: each registered account gets its own desktop launcher.

## What changes

- **Registry.**
  The registered account numbers live in one record in its own directory under the per-user lym state directory, a sibling of the hubs directory.
  `internal/lymdirs` names it, and it is written under its lock through `internal/state`.
  A machine with no record seeds it once from the `~/.claude-account<n>` directories present, skipping one that resolves to `~/.claude`.
  A record that holds no number is a present record and seeds nothing.
- **`lym claude account register <n>` and `unregister <n>`.**
  Register adds the number and its launcher.
  It creates `~/.claude-account<n>` when absent, and links `settings.json`, `plugins` and `CLAUDE.md` from `~/.claude` through `internal/fslink`, each only when absent and never replacing an entry.
  It refuses a number whose directory resolves to `~/.claude`.
  Unregister removes the number and its launcher and leaves the directory and its login untouched.
- **`lym claude login [<n>]` and `lym claude run [<n>] [-- <claude arguments>]`.**
  Both start Claude in the foreground of the operator's terminal with that account's `CLAUDE_CONFIG_DIR` exported.
  `login` skips the login check, since a first login is its purpose, and lym types nothing: the operator types `/login`.
  `run` keeps the login check and passes the words after `--` to `claude`.
  Given no account, either lists the registered accounts with whether each holds a login and reads the choice from the terminal.
  On a standard input that is no terminal they refuse, naming the forms that pass an account.
  The child is logged through `internal/logger` and waited on, and its exit code becomes the verb's.
- **Launchers.**
  `internal/desktoplauncher` writes `lym-account-<n>` beside the hub launchers, in the same per-platform form, running `lym claude login <n>`.
  `lym machine start` keeps them equal to the registry: it adds a missing one, rewrites a standing one so it names the current lym binary, and removes one whose number the registry lacks.
  Its removal of gone hub launchers matches only hub launchers.
- **Account capability.**
  `shuttleengine.AccountKeeper` gains `RegisterAccount`, `UnregisterAccount`, `RegisteredAccounts` (each number with its directory and whether it holds a login) and `OperatorLaunch`.
  `claudeengine` implements them; the other packages reach the registry only through the capability.
- **Config.**
  `claude.registered_accounts`, its per-window thresholds included, joins the retired account keys: it reads as absent and warns with the unset command.
  The load-time migration of the older retired `accounts` list now writes the registry and seeds no per-hub usage.
  A `default` row in an account file, or a usage record naming `default`, reads as no row or no record.
- **Auto pick.**
  The threshold check of the auto pick goes, since its thresholds retire.
- **Docs.**
  `docs/reference/claude-accounts.md`, `docs/overview.md` and the package docs describe the registry and the new verbs.

## Design decisions

- The registry is machine-wide rather than kept under the letter map of the hub's config, since the launchers and readings it governs are per machine.
- Seeding from the existing directories keeps every machine that already has account directories working without a step.
- `login` and `run` are the operator's own interactive session, never an agent lym drives, so the child takes no print flag.
- Every new refusal names its way forward.

## To check by hand

- `register` fails when a shared entry cannot be linked, and registers nothing.
  A file cannot be linked on native Windows, so `settings.json` and `CLAUDE.md` fail there when `~/.claude-account<n>` lacks them and `~/.claude` holds them.
  The error is the `internal/fslink` link error with the way forward "fix the cause and run register again".
  Its text on Windows comes from `fslink`, which this change does not touch, and no test covers it.
  The by-hand copy is named only in `register`'s help text, the `RegisterAccount` doc comment and the `claudeengine` package doc.
  Check that this limit is acceptable on Windows.
- The launchers and the interactive child were exercised only through tests.
  Run `lym claude account register <n>` on a machine with a desktop, then open the launcher and log in.

## Merge danger

**Door:** one-way
**Blast radius:** accounts

The door is one-way for two reasons.
The registry is a new machine-wide record that an older build neither reads nor writes, so a machine that ran this build holds state a revert leaves behind.
The retired-accounts migration writes that registry in place of `claude.registered_accounts`, and the key is now retired, so a revert does not restore it.

The radius is the account machinery, which spans several packages:
`internal/shuttleengine/claudeengine` (registry, migration, pick),
`internal/shuttleengine` (four new `AccountKeeper` methods),
`internal/claudecli` (the `login`, `run`, `account register` and `account unregister` verbs),
`internal/desktoplauncher` (account launchers, and `Add` now builds its content from a verb string),
`internal/machinecli` (`lym machine start` keeps account launchers and adds `account_launchers_added` and `account_launchers_removed` to its result),
`internal/lymdirs` (the registry's location), and the config layer in `internal/configengine` and `internal/configcli`.
