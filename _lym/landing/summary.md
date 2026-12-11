# Run worktree code under the hub's _tenter policy wherever lym starts it

With `shuttle.tenting` on, LLM sessions already ran inside tenter, but several of lym's own programs, which run outside every tent, still started code an LLM wrote in the worktree with no confinement.
`docs/research/llm-code-run-unconfined.md` maps these as paths 1, 3, 4, 5 and 6.
Confining the LLM is not enough when lym's driver later runs the code it wrote, so all of these now run under tenter, with the same policy the sessions read.

## What changes

- **One resolver.** `shuttleengine.CodeRunConfinement(dirs, worktreeRoot)` reads `shuttle.tenting` through the worktree's config layers.
  - With the switch off it returns the zero confinement.
  - With it on it resolves the hub's one `_tenter/` in Bolt and its placeholder values, as a session launch does (`tenting.ForAgent`).
    It then makes a check start of tenter from the worktree root.
  - No tenter on PATH, off Linux included, is an error whose way forward says to install tenter or turn the switch off.
  - A start tenter refuses is an error naming `TENTER_CONFIG_DIR=<dir> tenter approve`, the same way forward a session launch gives.
    The refusal text now comes from one helper, `checkStart`, which the session launch uses too.
  - Missing layers are logged at Warn.
  - `hubgeom.CodeRunConfiner(location)` wraps it as a reader that engines are given.
- **Gate.** `lym gate test` and `lym gate red-first` resolve their confinement through the resolver.
  They now refuse the call when the resolver fails, where before they warned and ran unconfined.
  `_tenter-gate/` and `lymdirs.TenterGateConfigDirName` are removed, so the llm tier's sessions get whatever network the `_tenter/` policy grants.
- **Card Verify lines.** `cardverify.Runner` has a new `Confine` reader.
  A line that is not one `lym gate test --wait` call runs inside the tenter it returns.
  A reader error fails the line with `failed to start: …` before the line takes a slot.
  Gate-call lines run as written, since the gate confines its own tiers.
  `lym gate card-verify` and the record-batch re-run (`websterengine.Geometry.CodeRunConfinement`, set by `hubgeom.WebsterGeometry`) pass the reader.
- **Drift.** `CaptureRequest` and `CompareRequest` have a new `Confine` field.
  `runStep` wraps the step's command in it, and a reader error is a `stepRefusal` raised before the command starts.
  Both drift wirings, `driftcli` and `loomcli`, pass `hubgeom.CodeRunConfiner`.
- **Hardener dev deploy.** `go run ./tools/deploy -dev` runs through `Confinement.Argv`.
  `go` is resolved on lym's PATH first, and `TENTER_CONFIG_DIR` is set on tenter's own process.
  A resolver error fails `lym harden sandbox new`'s deploy.
- **Rename checks.** `languageconfig.RenameCheckRunnerWithEnv` takes a second argument, the confinement reader.
  Each check command runs inside the tenter that reader returns, and a reader error fails the check unrun.
- Farm runs are unchanged and stay outside tenter, since the farm isolates them itself.
- Docs: the package docs of `shuttleengine`, `gatecli`, `cardverify`, `driftengine`, `languageconfig`, `hardencli` and `hubgeom`.
  Also the `shuttle.tenting` comment in `template.yaml`, `docs/overview.md`, and the study's preamble and index entry, which now record paths 1, 3, 4, 5 and 6 as closed.

## Design decisions

- The confinement is resolved lazily where a step may not need it.
  The card runner, the drift steps and the rename checks get a reader, not a value, so a batch with no raw line and no rename pair starts no tenter check.
  The gate resolves its confinement once per call, as before.
- The switch is the only trigger, and nothing falls back.
  With it on, a missing tenter or a refused check stops the step.
  That includes Windows, where tenter cannot run, so a hub that turns tenting on cannot run these steps there.
- Environment: tenter passes on only the variables its policy keeps, as the gate already accepted for its tiers.
  So a drift step's `env`, the gate-slot variables a Verify line or a drift step inherits, and the rename checks' env-module variables reach the code only when the `_tenter/` policy keeps them.
  The policy must keep any of these that a hub's commands rely on.
- Outside a hub (no Bolt), the resolver leaves tenter to find its own config directory, as a session launch does.
- No `PATTERN.md` entry is added.
  The invariant lives in `shuttleengine.CodeRunConfinement` and the package docs of its callers.

## Check by hand

- No test runs a real tenter.
  The tests cover the resolver's decisions with stubbed find and check seams, and the card runner with a stub `tenter` script.
  They also cover the Confine-error refusals in card verify, drift and rename checks.
- On Linux, with tenter on PATH and `shuttle.tenting: true`, confirm each of these runs under `TENTER_CONFIG_DIR=<bolt>/_tenter`:
  - a `lym gate test` call;
  - a card-verify of a raw line;
  - a drift capture;
  - a rename check.
  Then confirm that an unapproved `_tenter/` makes each refuse with the approve line.
- Confirm the `_tenter/` policy keeps the variables the hub's tier, drift and rename-check commands need, and grants the network the llm tier needs.

## Merge danger

**Door:** two-way
**Blast radius:** gate
