# Start LLM sessions and gate test runs under a standalone tenter

This change drops the `lym tenter` mount.
tenter becomes a binary installed on its own, and lym starts it around the programs it runs when a new switch, `shuttle.tenting`, is on.

Mounting tenter inside lym let lym reach tenter's processes.
lym's root persistent flags (`-v`, `--envelope`, `--json`, `-h`) made `lym tenter` behave differently from `tenter`.
lym's package initialisers ran in tenter's role processes before the confinement, such as `internal/logger` opening `LYM_LOG_FILE`.
A separate binary removes both.

## What changes

- `cmd/lym/tentermount.go`, its test, its sandbox-coverage exclusion, the root hook's bypass and the `PATTERN-cli-cobra.md` section are removed.
  `lym tenter` no longer exists.
- New package `internal/tenting` looks up `tenter` on PATH, on Linux only.
  `Confinement` holds the tenter path and an optional `TENTER_CONFIG_DIR`.
  It renders either a shell line (`tenter run -- sh -c '<line>'`) or an argument list.
  The argument list starts the program through `env` to set its variables, because tenter passes on only the variables its policy keeps.
- New key `shuttle.tenting`, default `false`, in `internal/shuttleengine`'s config.
  It is the only thing that decides whether to confine; having tenter installed never turns it on.
- **Shuttle sessions.**
  While the switch is on, every session a `Runner` starts, relaunches, resumes or opens runs its launch and resume lines inside tenter.
  The orch's session is included.
  tenter starts from the pane's working directory, so the session's worktree is its start root.
  A trailing `exit` of the pane's shell, and the lines that end an opened session's strand, stay outside tenter.
- **Operator session.**
  With the switch on, `lym claude run` and `lym claude login` start Claude under `tenter run`.
  lym resolves the Claude binary on the caller's PATH first, and passes the account's variables through `env`.
- **Gate.**
  With the switch on, every tier command and build step that `lym gate test` and `lym gate red-first` (checkout included) run on this machine runs inside tenter.
  `gaterun.NewShellChild` and `gaterun.Command` now take a `tenting.Confinement`.
  The gate sets `TENTER_CONFIG_DIR` to `_tenter-gate/` in the hub's Bolt checkout (`lymdirs.TenterGateConfigDirName`).
  The policy so lies outside every worktree and is none of a worktree's files.
  Whether an agent can still write to it depends on its session's own tenter policy, which lym neither writes nor checks.
  lym never writes that directory; the operator does.
  Farm runs are not wrapped, since the farm already isolates them.
- With the switch on and tenter unavailable (not on Linux, or not on PATH), each caller warns and starts the program without tenter.
  A shuttle launch logs the warning, `lym claude` prints it to stderr, and a gate call prints it once per call.
  A gate call does the same when `_tenter-gate/` is missing or the worktree belongs to no hub.
- lym's own programs that run no LLM and no agent-written code, such as the dobby and creel's daemon, start as before.

## Design decisions

- `shuttle.tenting` is an ordinary layered key (`CategoryNone`).
  A hub's default layer can turn it on for every session.
  A single worktree's local layer can turn it on for that worktree only, which lets the operator try confinement on one task's test runs before enabling it for a whole hub.
  The layers merge normally, so a worktree's layer can also turn off a `true` set lower down.
  This is intended: the switch is off by default, and whoever runs lym is responsible for using it safely.
- The gate trusts the operator's policy.
  The docs (`internal/gatecli/doc.go`, `template.yaml`, `docs/overview.md`) say that `_tenter-gate/grants.yaml` must set `network.access: none` so test runs have no network.
  lym does not check this.
- Changing the switch does not restart running sessions; a session keeps the confinement it started with until it is launched again.

## Accepted limitation

Under tenter, the per-run `LYM_GATE_CHILD_` tag does not reach the tier's processes, because tenter drops environment names its policy does not keep.
So the gate's process cap and leftover-process sweep cannot see processes inside the confinement.
tenter ends its PID namespace when the tier's shell exits, which covers cleanup.
`internal/gaterun/doc.go` and `internal/gatecli/doc.go` record this.

## Check by hand

- No automated test runs tenter for real; the tests check the rendered lines and argument lists only.
  On Linux with tenter installed and `shuttle.tenting: true`, start a shuttle session, `lym claude run` and a `lym gate test` call.
  Confirm that each runs inside tenter and that the gate reads `_tenter-gate/`.
- The gate's no-network requirement is not enforced or checked.
  A `_tenter-gate/grants.yaml` that allows network access lets agent-written tests reach the network with no warning.
  Check the policy on each hub that turns tenting on.
- Under tenter, `lym claude` needs the policy to allow `env` to run, or the operator's session fails to start.

## Merge danger

**Door:** two-way
**Blast radius:** launches

A wrong change breaks how lym starts programs.
That covers every local tier command and build step of `lym gate test` and `lym gate red-first`, through `gaterun.NewShellChild`.
It also covers shuttle sessions, the operator session of `lym claude run` and `lym claude login`, and the CLI root, which no longer has `lym tenter`.
