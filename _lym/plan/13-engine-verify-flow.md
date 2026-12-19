# Card 13 — engine-verify-flow

**Create:**
- `internal/websterengine/verifyflow_test.go`
- `plan:internal/websterengine_test#TestVerifyGateFlow` -> `func TestVerifyGateFlow(t *testing.T)`

**Uses:**
- `plan:internal/websterengine_test#newWebRig`
- `plan:internal/websterengine_test#webRig.commit`
- `plan:internal/websterengine_test#webRig.seedRun`
- `plan:internal/websterengine_test#webRig.setGateCommand`
- `plan:internal/websterengine_test#webRig.writeOutcome`
- `internal/websterengine#NewVerifyGate`
- `internal/websterengine#VerifyGateNotes.Apply`

**After:**
- `5-verify-gate-rules`
- `11-engine-rig`

**Intent:**
Add the engine's verify-gate flow (D5) in `internal/websterengine/verifyflow_test.go`, a file of tier1 tests over the rig of card 11.

`TestVerifyGateFlow` builds the gate with the exported `NewVerifyGate` over the rig's geometry, so `verifytree.Verify` runs the rig's gate command over the rig's repository,
the command written into `gate.yaml` through `setGateCommand`, and each step's arrival preceded by `writeOutcome` naming done, since a gate passes without verifying on any other outcome.
Its `t.Run` steps: a dirty tree fails with the path and runs no verify; a clean tree passes and records its tree;
a command that fails once then passes is flaky and passes, and `VerifyGateNotes.Apply` then returns its warning and appends the flaky section to summary.md;
a merge above the pre-fix head other than a clean parent merge fails `Terminal`; a clean parent merge above it passes;
an earlier run's pre-fix head is taken over, dropped below a later batch head, and dropped below a rejected merge;
the geometry's hold is told on the first run and on the rerun; a gate with no parent branch accepts no merge.
Each step asserts the `GateResult` the gate returns, the state.json fields it records and whether the command ran, never a finding's text (D5).
It uses none of `gateFake`'s `verify`, `readLog` or `changedPaths` seams and no scripted fixer (D3).
`setGateCommand` puts the built `lym` first on the process-global `PATH`, so the test runs without `t.Parallel`, its comment naming `PATH`.

It holds the wiring `verifygate_integration_test.go` proves over its own repository, which the engine's cut card deletes, the reads card 5's rows rest on,
and the flaky case of `runlevel_git_test.go`'s `TestRun_VerifyGate` from the gate's notes to the warnings and summary.md.

**Commit:** 13: Add the engine's verify-gate flow over real git
