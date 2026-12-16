# lym sandbox: closed verb table, admission and host runner

A run session of a hub can now drive a hub its own hub lists in `creel.sandbox_hubs` through one verb:
`lym sandbox <shortname> <verb path> [<slug>] [<payload>] [flags]`.
The verb runs only rows of a closed table, judges each request before anything runs, and runs the admitted row as a lym child on the host.
It prints the child's standard output and standard error and exits with the child's status.

## What changes

**`internal/sandboxhub`** grows from the sandbox permit into the whole host half:

- **The table** (`table.go`): every admitted verb path, where it runs, whether it writes, the slug and payload it takes and the flags it admits.
  Reads: `board get|list|find|labels|profiles`, `config <module>` with `--print` or `--resolved` and `--layer`, `tender status`, `beam status`,
  `loom status` and `drift status` in the slug's task worktree, and `records`.
  Writes: `board upsert|upsert-batch|promote|set-status|set-deps|remove`, `config <module>` with `--set`, `--unset`, `--layer` and `--why`,
  `tender pause|resume|revive`, `drift defer`, and `loom resume` in the slug's task worktree.
  `HelpText` renders every row and the refused config writes from the table.
- **The judge** (`judge.go`): `Judge(caller, Request, Facts)` is pure over the host facts.
  `Admit` reads those facts and calls it.
  It refuses:
  - a caller whose hub does not list the target, a target that is the caller's own hub, and a caller that is no run session;
  - an unknown row, an undeclared flag, a flag whose name ends in `-file`, and a repeated single flag;
  - a slug that is not a plain name, or not a task worktree the sandbox's fabric lists, naming `lym sandbox <shortname> board list`;
  - a config read with none of `--print` and `--resolved`, so no editor opens.

  It builds the child argv as the row's verb path and the flags as `--name=value`, then `--`, then the positionals.
  The slug is a positional only for `tender pause|resume|revive` and `drift defer`.
  For `loom status`, `drift status` and `loom resume` it only selects the worktree.
- **The tenting gate**: a write row is admitted only while the tenting of the sandbox's prime is `on`.
  Off, `n/a` and unreadable states refuse.
  The one exception is a request whose only flags are `--set tenting=true` on the `shuttle` module, `--layer default` and `--why`, and the refusal names it as the way forward.
- **The config write rules** (`configrules.go`), judged on the host from the module's spec:
  - no write of the `creel` or `env` module;
  - no write of `codex.home` or `codex.operator_home`, read from the engine registry's `LaunchPreparedKeys`;
  - no `--set` value holding `${env:`, in the raw text or in any scalar the value decodes to as YAML, which catches a `\x24` escape in a quoted list entry;
  - a key is admitted only when its longest covering category entry is none and no entry of another category lies under it;
  - a key no entry covers is refused, and the way forward is its new name when `MovedKeys` or `MovedAway` holds it;
  - a confinement key is admitted only when set to `true`, never unset;
  - a write goes to the default layer alone.
- **The records reader** (`records.go`): the `records` row lists or prints files under `_lym/`, `.lym/logs/`, `.lym/loom/` and `.lym/shed/`.
  These sit at the task's anchor in its records worktree, and the reader goes through an `os.Root` opened at that worktree.
  A path naming no root is refused by the judge before anything is read.
  A symbolic link at an anchor step, at `_lym` or `.lym`, or at one of the three `.lym` roots is refused, naming that step.
- **The runner** (`runner.go`): `Run` starts `selfexec.LymBinary` in the prime's or the slug's anchor.
  The child gets a new session (no terminal), a null standard input and a closed environment.
  `ChildEnv` keeps the shipped agent policy's `env.keep` names without `LYM_*`, plus `SSH_AUTH_SOCK`, `XDG_RUNTIME_DIR`, `DBUS_SESSION_BUS_ADDRESS`, `TMUX_TMPDIR`, `DISPLAY` and `WAYLAND_DISPLAY`.
  It sets the strand name to the caller.
  Each output is cut at `OutputCap` (8 MiB) with a trailing mark, and the start and exit are logged.

**`internal/sandboxcli`** is the new `lym sandbox` command, mounted in `cmd/lym/main.go`.
It takes its words unparsed and reads them into a typed request: shortname, the longest matching verb path, flags, then the slug and payload.
It takes the caller from the environment's strand name and runs the judge and runner in process.
`--help` prints the command's help followed by the table's `HelpText`.
Inside a tent it refuses, since no tented session reaches a sandbox hub's files.

**`internal/configengine`** exports `CoveringCategory`, the longest-covering-entry lookup the config rules read.

**`internal/shuttleengines`** gains `ConfigModule.LaunchPreparedKeys`: the keys naming where an engine's untented launch preparation writes files and makes links.
`internal/shuttleengine/codexengine` fills it with `home` and `operator_home` through `LaunchPreparedKeys()`, now named constants.
So `sandboxhub` reads the codex homes through the registry and imports no concrete engine, as the provider-seam import rule requires.

**`internal/loomcli`**: `spawnDetachedDrive` clears `LYM_STRAND_NAME` from the detached driver's environment when the name's hub is not the hub of the run's worktree.
So a `loom resume` that a sandbox's owning hub issues starts a driver that acts as no session of that hub.
A resume from the run's own hub, or in a hub with no shortname record, keeps the spawner's environment as before.

Docs: the sandboxhub and sandboxcli package docs, loomcli's Go driver section, the module tree in `docs/overview.md`,
and the package-naming deviations in `pattern/PATTERN-cli-cobra.md` (`sandboxcli` uses `internal/sandboxhub`, with no engine package).

## Design decisions

- **The judge is pure over a facts snapshot.**
  The caller hub's sandbox list, the target's recorded path, the task worktrees and the tenting state are read once by `Admit`, each beside its read error, and handed to `Judge`.
  This lets one tier-0 table pin the whole admission, the `n/a` tenting state included, without a hub on disk.
  The config specs are read from the real registry, so the key rules are pinned against the real modules.
- **The confinement rule admits only the most confining value.**
  A confinement key is admitted only when set to `true`, rather than compared with its current value.
  Every write except the tenting-on request needs tenting on, so the current value of `shuttle.tenting` is already the most confining one there.
  The tenting-on request sets that value too.
  The only other confinement key is in the `creel` module, which is refused whole.
- **Board reads admit their non-file flags.**
  These are `--label`, `--project`, `--sort` and `--text` on `board list`, `--label` and `--text` on `board find`, and `--body` and `--record` on `board get`.
  None names a file or reads standard input.
  `board promote` admits `--recipe` alone, as decided; `--account` is refused.
- **A config write's `--layer` may be left out.**
  When given, it must be `default`.
  In the prime, a write with no layer goes to the board dir's file, the default layer.
- **The records path is the request's payload** for the `records` row, rather than a separate field.
- **Out of this change:** the tented half comes with the broker change.
  That covers the `sandbox` broker request, the daemon's wait on and end of its children, the keep-warm failure text, and `drift defer`'s sandbox caller permit in `internal/driftcli`.
  Until then `lym sandbox` refuses inside a tent.
- A session with no strand name, such as the operator's own shell, is refused as no run session, and the refusal names running the verb itself in the sandbox's prime.

## Tests

- `internal/sandboxhub/judge_test.go`, tier 0: one table drives `Judge` through every acceptance case.
  - Admitted: a read on an untented sandbox; a write on a tented one; a payload opening with `-` placed after `--`; `loom resume`'s argv with no slug; a `CategoryNone` key; the tenting-on request on an untented sandbox.
  - Refused flags, rows and slugs: an unknown row, an undeclared flag, a file flag, a slug with no worktree, a slug with a path step, a config row naming no mode, and a records path under `.lym/` outside its three roots.
  - Refused config keys: executable, a path under an executable key, sourced-file, guard, `desktop.window_command`, cross-pair, an unset of `loom.code` above its guard keys, which names the first of them, `loom.code.auto_accept`, an uncovered key, `codex.home`, an `env` write, a `creel` write, and both spellings of the env marker.
  - Refused by the tenting gate and the permit: tenting off or unset, tenting on with a second set, other writes on an untented, `n/a` or unreadable sandbox, an unlisted target, and the caller's own hub.

  Every refusal is checked to name a way forward.
  The same file pins `ChildEnv`, keeping `PATH`, `LC_*` and the caller's strand name and dropping `GITHUB_TOKEN` and `LYM_*`.
  It also pins that the kept agent-policy names equal `env.keep` in `internal/tenting/agentpolicy/grants.yaml` without `LYM_*`, parsed with tenter's own parser.
- `internal/sandboxcli/cli_test.go`, tier 0: how command lines read into requests, the lines refused, and that `--help` lists every row and the refused config writes.
- `internal/loomcli/drivewiring_test.go`, tier 0: `driveEnviron` keeps the spawner's environment for a session of the run's hub, for no strand name and for a hub with no shortname record.
  It drops the strand name of a session of another hub.
- No test runs the child runner or the records reader end to end.
  Both need a built `lym` and a hub on disk, and the reader's link checks are held by review.

## Merge danger

**Door:** two-way
**Blast radius:** sandboxhub
