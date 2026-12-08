---
dispositions:
  - id: F6
    disposition: fixed-differently
    reason: "The proposed way forward `lym config claude --unset pacing.weights` addresses the module's own file, not the hub base file the flag reads, so the flagged line names `lym config claude --layer default --unset pacing.weights` from the prime. The rest is as proposed."
---

## Changes

F6:

- `internal/shuttleengine/claudeengine/reinterpret.go` (new): `PacingWeightsRescaledReinterpretationID` and `FlagRescaledPacingWeights`, which flags a file that sets `claude.pacing.weights` and changes no byte.
- `internal/shuttleengines/shuttleengines.go`: a local `Reinterpretation` type, `ConfigModule.Reinterpretations`, and the claude entry's registration.
- `internal/configreg/configreg.go`: copies each engine's reinterpretations into its `Module`, with no `RunsWithoutFile`.
- `internal/shuttleengine/claudeengine/reinterpret_test.go` (new): `TestFlagRescaledPacingWeights`.
- `_lym/landing/summary.md`: names the flag under Design decisions and the test under Tests; the door stays one-way. `lym loom validate-description` passes.

Differs from the proposal: the way forward adds `--layer default`.
`lym config --help` says `--layer` defaults to the module's own file, while the walk reads the board dir's `claude.yaml` (`internal/hubreconcile/reinterpret.go`, `configengine.ConfigFile(boardDir, module.Name)`).

Unverified fact in the `fix` key: `internal/configreg/configreg_test.go` pins no empty reinterpretation list for the claude row.
Its reinterpretation tests cover other modules, and the package's tests pass.

Red check: `TestFlagRescaledPacingWeights`, tier 0, with the `!set` condition inverted.
Both rows ran and failed: `WeightsSet` got no flag and `OtherPacingKeyOnly` got one.
The restore left `git diff` empty.

Gate: tier 1, which covers tier 0, passed on `claudeengine`, `shuttleengines`, `configreg`, `hubreconcile`, `configsync` and `configcli`.

## Self-check

- fix-consistency, LOW (`## Tests` of the change description omits the new test): fixed.
- fix-code-correctness: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

## Deferred

## Rulings
