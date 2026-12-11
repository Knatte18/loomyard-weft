---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "internal/configreg/configreg_test.go:255 now reads `\"shuttle\": {\"deny_python\", \"run_dir\", \"tenting\"},`, which matches configengine.LocalDenied over shuttleengine.ConfigSpec now that tenting is CategoryConfinement."
  - id: F2
    status: open
    answer: "The prompt marks F2 as ruled in scope by the parent, so it is carried as fixer work with class design. The code is unchanged since round 1: gateConfinement (internal/gatecli/tenting.go:29-33) and operatorLaunchInTenter (internal/claudecli/machine.go:327-331) still warn and run unconfined on any shuttle load error. The decision record holds two rulings on F2 that disagree: arbiter-r1-eafa86 asks for the fail-closed change, and parent-f7db6a puts it out of this run with no code change. See the prose below."
findings:
  - id: F2
    carries: F2
    severity: MEDIUM
    class: design
    location: internal/gatecli/tenting.go:29
    summary: "A refused hub worktree shuttle.yaml still runs that worktree's gate calls, and lym claude's operator session, outside tenter. gateConfinement (internal/gatecli/tenting.go:29) and operatorLaunchInTenter (internal/claudecli/machine.go:327) warn and continue unconfined on any load error, so `tenting: false` in the worktree file still turns tenting off for both, while the study preamble and its index entry say change 11 is made."
    fix: "Per ruling arbiter-r1-eafa86 in the decision record. (1) internal/gatecli/tenting.go: give gateConfinement a second result, `(tenting.Confinement, error)`. When shuttleengine.LoadConfig's error matches `errors.Is(err, configengine.ErrInvalid)`, return an error that carries the load error and the way forward (remove the refused key the error names, as it says), and do not warn. Keep the warnUnconfined path for every other load error and for the no-tenter, not-in-hub and no-gate-config-directory cases. Make resolveConfinement return that error, and have its two callers refuse the call with output.Err and the verb prefix, following the neighbouring refusals: internal/gatecli/run.go:126 (`gate test`) and internal/gatecli/redfirst.go:184 (redFirstVerb). (2) internal/claudecli/machine.go operatorLaunchInTenter: on an ErrInvalid load error, return `shuttleengine.OperatorLaunch{}` and an error wrapping the load error with its way forward, as the function already does for a policy that cannot be resolved (machine.go:347), instead of calling warnOperatorUnconfined. Keep the warning for other load errors. (3) Add one gatecli test row: a hub worktree `_lym/config/shuttle.yaml` holding `tenting: false` over a default layer holding `tenting: true`, asserting that the call is refused. Unverified: no gatecli test file mentions tenting or reaches gateConfinement today, so the fixer must find or build the hub fixture that drives `gate test` or red-first to resolveConfinement. Both packages already import configengine. The record's later ruling parent-f7db6a says the opposite (out of this run, no code change for F2). If the run's parent upholds it, the alternative is to leave the code and narrow the outcome in docs/research/llm-code-run-unconfined.md's preamble and the matching docs/research/README.md entry: change 11 closes the session launches, but a gate call or a lym claude start still runs unconfined, with a warning, when the worktree's shuttle config fails to load."
---

### [MEDIUM] A refused worktree shuttle.yaml still runs the gate and lym claude outside tenter

**Location:** `internal/gatecli/tenting.go:29`, and `internal/claudecli/machine.go:327`

**Issue:** Carried from round 1 (F2), unchanged in code.
With `shuttle.tenting: true` in the hub default and `tenting: false` in a hub worktree's `_lym/config/shuttle.yaml`, the diff makes `shuttleengine.LoadConfig` fail with `ErrInvalid` (`readLayers` → `ValidateWorktree`).
`gateConfinement` takes any load error to `warnUnconfined` and returns the zero `Confinement`.
`operatorLaunchInTenter` takes it to `warnOperatorUnconfined` and returns the launch unchanged.
So the worktree file still turns confinement off for that worktree's tier commands, build steps and operator session.
The difference from before is that each call now prints a warning.
The study preamble (`docs/research/llm-code-run-unconfined.md`) and `docs/research/README.md` say proposed change 11 is made, and its text is a key that only the hub's default layer sets.
The change description's design decisions name this gap openly.

The decision record holds two rulings on this finding that disagree.
`arbiter-r1-eafa86` asks for fail-closed refusals plus one gatecli row.
`parent-f7db6a` says fail-closed is the board note `tenting-read-fails-closed`, out of this run, with no code change for F2 here.
This round's prompt marks F2 as ruled in scope by the parent, and its rules say to carry such a finding with a class other than `decision`, which this entry does.
The fix key follows the arbiter's ruling and names the parent's alternative, so the run's parent can settle which ruling holds.

## Focus answers

- **`tenting` as `CategoryConfinement` and the denied-key pins.**
  `wantLocalDenied` in `internal/configreg/configreg_test.go` now lists `tenting` for shuttle.
  No other test or document lists shuttle's denied keys:
  `docs/overview.md:607` and `pattern/PATTERN-config-layers.md` name `LocalKeys`/`LocalDenied` as derived and list no keys.
  The package docs that mention the switch (`internal/claudecli/doc.go:41`, `internal/shuttleengine/doc.go:48`, `internal/gatecli/doc.go:13`) say only "while it is on" and still hold.
  The study's own path-11 body (`llm-code-run-unconfined.md:270`) describes the state before the change, as a study body does.
  Verdict: no defect.
- **`gateConfinement` and `operatorLaunchInTenter` on a refused worktree file.**
  Both warn and run unconfined (see F2).
  That does not match the preamble's claim that change 11 is made, but the two rulings settle how it is handled; it is carried as F2.
- **YAML merge keys and `ValidateWorktree`.**
  A hub worktree `reed.yaml` holding `<<: {tmux: evil}` gives the unit `<<.tmux`, which no category covers, so `ValidateWorktree` passes it.
  On the load path, `stackLayers` copies the `<<` entry into the merged document.
  `load` then runs `yamlengine.FillMissing`, whose `fillMapping` matches existing keys by node `Value` and never applies merges.
  So the literal `tmux` key is missing, and the fill appends the template's `tmux` as an explicit node. It does this at every mapping depth it descends.
  `Resolve` keeps both nodes, and yaml.v3 v3.0.1 (`go.mod:22`) decodes an explicit key over a merged one whatever their order.
  The merged value therefore never takes effect.
  The closed keys of per-worktree modules (`reed`, `shuttle`, `batten`, `claude`, `codex`) are all plain template keys or open-map units.
  An open-map unit carrying `<<` inside it is refused whole as the open-map path.
  The modules whose closed keys sit under open maps or per-name maps (`gate`, `drift`, `darn`, `landing`, `language`) are hub-wide and have no worktree layer.
  The raw-layer readers (`TopLevelValue`, `claudeengine` account checks, `dobbyengine`) read no closed key.
  Verdict: no defect on the load path the diff changes.

## Rejected

- Redundant rows (test economy).
  `TestValidateLocal`'s "worktree refuses an executable key" asserts what `TestLoad_LayerStack`'s "a hub worktree file holding an executable key is refused naming the unset and the default-layer set" asserts.
  `TestValidateLocal`'s "worktree admits a retired executable key" duplicates `TestLoad_LayerStack`'s "a retired executable key in a hub worktree file is warned as an unknown key, not refused".
  Both would be LOW, and both sit in `internal/configengine/layers_test.go`, which this incremental round's changes file does not list, so neither is raised.
- Merge danger `two-way` / blast radius `config`.
  The diff changes which layers accept a key, not what a value means.
  It deletes no data, changes no record format and pushes nothing.
  A revert restores the old acceptance, and no config file on this machine's hub worktrees holds a newly refused key.
- A standalone worktree's base file may still set `shuttle.tenting` and the executable keys.
  It is the only file layer under its local file and lands in no hub, and the board entry's paths 10 and 11 concern a hub worktree's tracked file.
- `Edit` now validates every non-base layer, where before it returned early for the others.
  Every non-base layer `Edit` reaches is the worktree file of a hub, or a machine or local file, so no layer gains a check it should not have.
- The `--layer worktree --unset` way forward is reachable.
  `configengine.Unset` loads nothing, and `setModule` rolls back only a result the loader newly refuses.
