# Machine-wide Claude account registry with login, run and launchers

A Claude account belongs to the machine, not to a hub, so its registration moves out of each hub's machine-layer `claude.yaml` into one record for every hub on the machine.
The operator registers, logs in and runs on an account with `lym claude` verbs, and each registered account gets a desktop launcher, so a monthly login needs no command line.

## The registry

- The registered numbers live in `registry.json`, in the `claude-accounts` directory under the per-user lym state directory, beside `hubs`.
  `internal/lymdirs` names both.
  The file is written under its lock through `internal/state`.
- A machine with no record seeds it once from the `~/.claude-account<n>` directories present.
  A directory that resolves to `~/.claude` is skipped, and so is a home directory that does not exist.
  A record that holds no number is present and seeds nothing.
- `lym claude account register <n>` adds n and its launcher.
  When `~/.claude-account<n>` is absent it creates it with mode 0700.
  It links each of `settings.json`, `plugins` and `CLAUDE.md` that `~/.claude` holds into the new directory through `internal/fslink`, and never replaces an entry.
  It refuses a number whose directory resolves to `~/.claude`.
- `lym claude account unregister <n>` removes n and its launcher, and leaves the directory and its login untouched.
- `claude.registered_accounts` and its per-window thresholds retire.
  The key joins the retired account keys: the machine layer still admits it, it reads as absent, and the load warns once with the `--unset` command.
  The pick no longer passes an account over at a threshold; only a recorded usage limit does, and a window's headroom is 100 less its use.
- The load-time migration of the older `claude.accounts` list now adds its numbers to the registry, seeds no usage, and runs whenever the machine file holds the list.
- A row in the account file, or a usage record, that names `default` reads as none.
  A status line on `default` shows its reading and records nothing.
- `shuttleengine.AccountKeeper` gains `RegisterAccount`, `UnregisterAccount`, `RegisteredAccounts` and `OperatorLaunch`.
  `lym machine start` and `lym claude` reach the registry only through this capability.
  A test engine takes its own registry directory, the way it already takes its own home.

## lym claude login and run

- `lym claude login <n>` starts Claude in the foreground of the operator's terminal with the account's directory exported as `CLAUDE_CONFIG_DIR`, so the operator types `/login`.
  It skips the login check, since a first login is its purpose.
- `lym claude run <n> [-- <args>]` does the same for the operator's own session: it keeps the login check, naming `lym claude login <n>` when the account has none, and passes the words after `--` to `claude`.
- Both refuse a number the machine does not register, naming `lym claude account register <n>`.
- Given no account, either lists the registered accounts with whether each holds a login and reads the number from the terminal.
  On a standard input that is no terminal it refuses, naming the form that passes an account.
- The child is the operator's own session, never an agent: its start and end are logged and it is waited on, and the verb exits with its code.
  Outside a hub the executable is `claude` on PATH; inside one it is `claude.binary`.
- The letter form of the account argument is left to the work that introduces account letters, so both verbs take a number for now.

## Desktop launchers

- `internal/desktoplauncher` writes `lym-account-<n>` beside the hub launchers, in the same form per platform, running `lym claude login <n>`.
- Register adds it and unregister removes it.
  A launcher that does not write is a warning in the verb's result, and the registry change stands.
- `lym machine start` keeps the account launchers equal to the registry.
  It rewrites each registered one, reports the missing ones it added, and removes one whose number the registry lacks.
  Its removal of gone hubs' launchers matches only `lym-hub-` launchers, and an account launcher never keeps the all-hubs launcher alive.

## Design decisions

- The registry is read and written in `claudeengine`, behind the account capability.
  The launchers are written by the CLI verbs and by `lym machine start`, so the engine stays free of desktop concerns.
- Register links the shared entries only when it creates the directory: an existing account directory is the operator's own and is left as it is.
- Tests in other packages register through the real capability under their own `HOME` and `XDG_STATE_HOME`, never by writing the registry file.
  The tests that read the registry no longer run in parallel, since they set those variables.

## Merge danger

**Door:** one-way
**Blast radius:** accounts
