# Add `lym sandbox`: a closed verb table with host admission and runner

A run session can now drive a sandbox hub that its own hub lists in `creel.sandbox_hubs` through one verb:
`lym sandbox <shortname> <verb path> [<slug>] [<payload>] [flags]`.
The verb runs untented on the host.
It judges the request against a closed table of rows, runs the admitted row as a lym child in the sandbox, prints the child's stdout and stderr, and exits with its status.
`lym sandbox --help` renders every row and every refused config rule from the same table.
This change adds the host half only.
The broker request that carries a tented caller's request to the daemon, and the daemon's wait on and stop of children, are not in it.

## What changes

- `internal/sandboxhub` gains the table (`table.go`), the typed `Request`, the judge (`judge.go`), the config write rules (`configrules.go`),
  the runner (`runner.go`) and the in-process records reader (`records.go`).
  The existing `Permits` and `RunMayWrite` are unchanged.
- `internal/sandboxcli` is the new `lym sandbox` command, wired in `cmd/lym/main.go`.
- `configengine.coveringCategory` is exported as `CoveringCategory`, for the config write judge.
- `drift defer` admits a caller that `sandboxhub.RunMayWrite` permits for the run's hub, as `tendercli` does for its verbs.
  It checks the run's own parent chain first and asks the sandbox permit only for a caller that check refuses.
  An unreadable permit refuses the caller and names its cause.
  The deferral record names such a caller as the run's parent.
  `drift amend`'s check is unchanged.
- `spawnDetachedDrive` in `internal/loomcli/drivewiring.go` starts the detached driver without `LYM_STRAND_NAME`
  when that name's hub shortname is not the hub of the run's worktree.
  A resume by a session of the run's own hub, or with no strand name, keeps the spawner's environment.
- `lymdirs` declares `LogsDirName`, `LoomDirName` and `ShedDirName`, which the records reader and the existing path builders share.
  `shedrun` and `loomengine` take their segment from them, so the `shed` and `loom` segments are no longer declared in one package alone.
  The doc comments and `PATTERN-shed-driver.md` now call `shedrun` the sole builder of the run paths under `shed`, not the sole declarer of the segment.
- `codexengine` exports `LaunchPreparedKeys`, the `home` and `operator_home` keys, which `shuttleengines` carries so the judge can refuse them.

## Design decisions

- **Rows.**
  Reads: `board get`, `board list`, `board find`, `board labels`, `board profiles`, `config <module>` with `--print` or `--resolved`,
  `tender status`, `beam status`, `loom status <slug>`, `drift status <slug>`, and `records <slug> [<path>]`.
  Writes: `board upsert`, `board upsert-batch`, `board promote`, `board set-status`, `board set-deps`, `board remove`, `config <module>` with `--set` or `--unset`,
  `tender pause`, `tender resume`, `tender revive`, `drift defer <slug>` and `loom resume <slug>`.
  No row writes a sandbox's code, git, `_tenter/` or `creel` config, starts or stops its dobby or orch, or orders its release queue.
- **Argv.**
  The child's argv is the row's verb path and declared flags as `--flag=value`, then `--`, then the payload and, for a row whose verb takes it, the slug.
  For `loom status`, `drift status` and `loom resume` the slug only selects the worktree.
  A payload that opens with `-` therefore never parses as a flag.
- **Flags and slugs.**
  A flag the row does not declare, any flag ending in `-file`, a repeat of a single-value flag and a non-boolean switch value are refused.
  A config request with none of `--print`, `--resolved`, `--set` and `--unset` is refused, so no editor opens.
  A slug is admitted only as a plain name, with no separator and no `..`, that the sandbox fabric lists as a task worktree.
  The refusal names `lym sandbox <shortname> board list` as the way forward.
- **Caller.**
  The judge admits a caller only when it is a run session whose hub lists the target, through `Permits`, and the target is not the caller's own hub.
- **Tenting gate.**
  A write row is admitted only while the tenting state of the sandbox's prime, read from the host at each request, is on.
  Off, n/a, unreadable or any other value refuses.
  The one write admitted otherwise is a request with exactly one `--set shuttle.tenting=true`, `--layer default` and a non-empty `--why`.
- **Config write rules**, judged before the child runs:
  - no write of the `creel` module or the `env` module;
  - no write of `codex.home` or `codex.operator_home`, nor of a key above or under them;
  - no `--set` whose value holds `${env:`, in its raw text or in any scalar the value decodes to as YAML,
    which catches a quoted list entry that spells `$` as an escape;
  - a Confinement key only set to a value that decodes to boolean true, and never unset;
  - any other key only when its longest covering `Categories` entry is none and no entry of another category lies under it,
    so an `--unset` of a parent path of a Guard key is refused;
  - a key no entry covers is refused, naming the new path when `MovedKeys` or `MovedAway` holds it,
    else `lym sandbox <shortname> config <module> --resolved`.
  Only `--layer default` is admitted.
  The refusal names the rule and the operator or the sandbox's orch, writing from its prime, as the way forward.
- **Records reader.**
  It runs in process through `os.Root` at the task's records worktree and reads four roots: `_lym/`, `.lym/logs/`, `.lym/loom/` and `.lym/shed/`.
  It refuses when the anchor or any `_lym`, `.lym` or root step is a symbolic link or not a directory.
  It prints regular files only, and a path that leaves its root fails.
  Other `.lym` entries, such as `reed.json` and `shuttle/`, are never reachable.
- **Runner.**
  The child runs as `selfexec.LymBinary` in the prime or the slug's task worktree, in a new session with no terminal and a null stdin.
  Its environment is built from the runner's own and holds only the variables the shipped agent policy keeps (its `LYM_*` left out),
  `SSH_AUTH_SOCK`, `XDG_RUNTIME_DIR`, `DBUS_SESSION_BUS_ADDRESS`, `TMUX_TMPDIR`, `DISPLAY`, `WAYLAND_DISPLAY`, and the strand name set to the placed caller.
  A daemon token such as `GITHUB_TOKEN`, and the caller hub's `env` exports, never reach the child.
  The runner logs the start and the end through `internal/logger`.
  Each of stdout and stderr is kept up to `OutputCap`, 8 MiB, and ends with a cut mark when it passed it; the child runs on to its end.
- **Local use.**
  Run outside a tent, `lym sandbox` takes the caller from the strand name in its environment.
  That is no boundary there, as with the existing guards.

## To check by hand

- `Judge` takes the target's path as a fact and does not itself check that the hub's Bolt record reads the target's shortname.
  `Admit` does, in `readFacts` (`internal/sandboxhub/judge.go`).
  A caller that builds its own `Facts` for `Judge` must make the same check.
- `printRecord` in `internal/sandboxhub/records.go` stats a path before it opens it, so a FIFO is refused without a wait.
  A file swapped for a FIFO between the stat and the open can still block until a writer opens it.
  The reader has no timeout, and the runner has no deadline unless its caller's context sets one.
- Run `lym sandbox --help` and read that it lists every row and every refused config rule.
- Run `lym sandbox <shortname> board list` against a tented sandbox, and a write row against an untented one to see the refusal and its way forward.
- Run a `loom resume` from a session of another hub and check that the detached driver's environment holds no `LYM_STRAND_NAME`.

## Merge danger

**Door:** two-way
**Blast radius:** sandbox
