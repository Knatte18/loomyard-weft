```yaml
lens: code-affected-set
outcome: reported
```

My lens is code-affected-set: tracing what the diff's changes force outside the lines it touches. I found one finding, rated LOW.

**Per-change affected set**

- **`_tenter-gate/` and `lymdirs.TenterGateConfigDirName` removed** — covered. No code, test, stencil, `_bolt` spec or rule document still refers to them. The only mentions left are in the study's body (`docs/research/llm-code-run-unconfined.md:67,101,103`). That body is a dated record of the old state, and its preamble (line 17) records the removal.
- **`gateConfinement` and `warnUnconfined` removed; `resolveConfinement` now returns a refusal** — covered.
  - Both callers handle the refusal: `run.go:126` and `redfirst.go:184`.
  - No gatecli test asserted the old warning.
  - These were updated: `docs/overview.md` (gate and shuttle sections), the `shuttle.tenting` comment in `template.yaml`, `gatecli/doc.go` and the `cli.go` field comment.
- **`languageconfig.RenameCheckRunnerWithEnv` gains a `confine` parameter** — callers covered: `loomcli/wiring.go:904`, `webstercli/wiring.go:252` and `renamecheck_run_test.go:44`.
  - Its downstream consumer is not covered: `websterengine.CheckRenameTooling` (`renametooling.go:49-51`) wraps every error from `CheckRenameTools` the same way. That includes the new tenter error. See finding 1.
- **`hardencli.cliDeps.Deploy` signature changes** — covered: `cli.go:62` (`deployDevBin`) and `cli_integration_test.go:37`.
- **New `cardverify.Runner.Confine`** — both constructions are covered: `gatecli/cardverify.go:135` and `websterengine/recordbatch.go:583`, the latter through the new `Geometry.CodeRunConfinement` set in `hubgeom/webstergeom.go`. The `wiring_test.go` DeepEqual change has a `Loosened-Check:` trailer, and the removed equality is replaced by a non-nil check in both values.
- **New `driftengine` `CaptureRequest.Confine` / `CompareRequest.Confine`** — all four request constructors are covered: `driftcli/wiring.go:153,170` and `loomcli/driftwiring.go:443,461`.
- **`shuttleengine` `checkStart` extracted from `checkTenterStart`** — the session refusal text is unchanged apart from the non-refusal wrap. It used to read `check the session's tenter start` and now reads `check the tenter start`. No test asserted the old wrap.
- **Rule documents** — no `PATTERN.md` entry or `pattern/` file describes the gate's tenter policy, so none needed a change. The directive declares no PATTERN changes.
  - PATTERN-research-preamble: the study's preamble outcome and its index entry are both updated.
  - PATTERN-config-key-names: the new messages render the key through `keyName(TentingKey)`, and the docs name `shuttle.tenting` in full.
- **Stencils** — none mention gate tenting or `_tenter-gate`, so nothing is stale.

**Findings**

1. **LOW · design · `internal/languageconfig/renamecheck.go:58-61`, reached through `internal/websterengine/renametooling.go:49-51`**
   - **Problem:** when the tenter reader fails (no tenter, or a refused check start), the rename-tooling refusal blames the rename tool and ends with the wrong way forward.
   - **How it happens:** the runner's error goes back through `CheckRenameTools`, which wraps it as `ErrRenameToolUnrunnable` ("the hub's rename tool does not run on this machine … did not run to an exit"). `CheckRenameTooling` then adds "way forward: make the rename tool run on this machine, or correct language.rename_checks". The real way forward (approve the `_tenter/` policy, or install tenter / turn `shuttle.tenting` off) is buried in the middle of the message, and the message ends with a step that doesn't apply.
   - **Evidence:** `renametooling.go:49-51`, `renamecheck.go` `CheckRenameTools` (the `err != nil` branch) and the `RenameCheckRunnerWithEnv` confine branch in the diff.
   - **Fix direction:** return a tenter failure as its own refusal that `CheckRenameTooling` passes through without wrapping, or keep the outer way forward off it.

No throwaway repositories were created.

Tool calls:
1. Searched for stale references to `_tenter-gate`, `TenterGateConfigDirName`, the removed functions and the old warning text, and for the callers of the changed signatures. My context held only the diff, not the repository-wide set.
2. Read the tenter/tenting lines in `PATTERN.md`, `pattern/` and `docs/area-contract.md`, and searched the `_bolt` specs and stencils, to check the rule documents and stencils for stale wording.
3. Searched the gatecli and hardencli tests for confinement assertions and found the consumers of `ErrRenameToolUnrunnable`. I needed to know whether any test or caller depended on the changed behaviour.
4. Read `websterengine/renametooling.go:25-75` to see how the new tenter error is worded once it reaches a webster refusal.
