# Start LLM sessions and gate shells under tenter behind shuttle.tenting

tenter stays a standalone binary installed on its own, and lym starts it around the processes that run LLMs or code an agent wrote.
A new config key, `shuttle.tenting`, off by default, decides whether it does.

## What changes

- **`lym tenter` mount removed.** `cmd/lym/tentermount.go`, its test, the tree-walk skip in `clitree_test.go`, the sandbox-coverage exclusion and the "Mounted tenter command" section of `pattern/PATTERN-cli-cobra.md` are gone.
  Under the mount, lym's root persistent flags (`-v`, `--envelope`, `--json`, `-h`) changed how tenter's commands behaved,
  and lym's package initialisers ran in tenter's role processes before the restriction.
  A separate binary has neither problem.
  The tenter module stays a dependency, since `areaengine` still uses `tenter.Restrict`.
- **`shuttle.tenting`** (`internal/shuttleengine/config.go`, `template.yaml`), classified `CategoryNone`,
  so a single worktree's local layer can turn it on for that task alone, and a hub's layer for every session.
- **Shuttle sessions.** While the switch is on, every session a `Runner` launches runs as `tenter run -- sh -c '<line>'`.
  That covers a start, a relaunch after an account switch, a gate re-prompt's resume and an opened session.
  The orch's, webster's and every dobby-spawned agent's sessions are included (`internal/shuttleengine/tenter.go`).
  tenter starts from the pane's working directory, so the worktree is its start root.
  A Codex line's trailing `exit` of the pane's shell, and the lines that close an opened session's strand, stay outside tenter.
- **Gate shells.** While the switch is on, each tier command and build step that `lym gate test` and `lym gate red-first` run on this machine goes through `gaterun.NewShellChild`.
  It runs as `TENTER_CONFIG_DIR=<hub>/_bolt/_tenter-gate tenter run -- sh -c '<command>'`.
  The gate's policy, where its network setting lives, is read from `_tenter-gate/` in the Bolt checkout (`lymdirs.TenterGateConfigDirName`), outside every worktree,
  so no agent edits the policy that confines its own code.
  lym never writes that directory.
  Farm runs are not wrapped.
  A call resolves the confinement once (`internal/gatecli/tenting.go`); red-first resolves it before its checkout build, and its tier runs reuse it.
- **`lym claude run` and `login`.** While the switch is on for the working directory's worktree, the operator's own session starts as `tenter run -- <claude> <args>`.
- **`internal/tenting`** is a new leaf package holding what the three callers share: the PATH lookup (Linux only), the shell line and the argv rendering.

With the switch on and no `tenter` on PATH, a session or a gate call starts without tenter and warns: a log line for shuttle, and one stderr line per call for the gate and `lym claude`.
The gate also warns and runs without tenter when `_tenter-gate/` is missing or the worktree lies in no hub.
With the switch off, everything starts as before, whether or not tenter is installed.

## Design decisions

- The switch lives in the shuttle module because every session's `Runner` already loads that config through the worktree's layers.
  The gate and `lym claude` read the same key through `shuttleengine.LoadConfig`.
- The switch is open to the local layer, as the operator asked, so one task can try tenting alone.
  The same openness lets a worktree turn it off where its hub turned it on.
- tenter is looked up at each launch, so installing or removing it takes effect at the next launch.
  Sessions already running are not restarted when the switch changes.
- The wrap goes after the engine's `Prepare`, in shuttle, so both engines get it the same way and the launch manifests are unchanged.

## Open risks

- tenter passes on only the environment names its policy's `env.keep` lists.
  A session's `LYM_STRAND_NAME`, `LYM_BIN`, `LYM_PARENT` and lym's `PATH` entry reach the agent only if the hub's `_tenter/grants.yaml` keeps them.
  The gate's slot, tier and Go cache variables reach tests only if `_tenter-gate/grants.yaml` keeps them.
- The gate tags each tier's processes with a per-run name, `LYM_GATE_CHILD_<pid>_<token>_<n>`, which no keep list can name.
  Under tenter, the process cap and the sweep for leftovers outside the process group therefore do not see the tier's processes.
  tenter still ends its whole PID namespace when the tier's shell ends.
- No test drives the switch-on paths of `gateConfinement` and `operatorLaunchInTenter`.
  Reaching them needs a tenter on the test's PATH.
  The shuttle wiring is covered by `TestRunner_StartsSessionsInTenter`, and the line and argv rendering by `internal/tenting`'s tests.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
