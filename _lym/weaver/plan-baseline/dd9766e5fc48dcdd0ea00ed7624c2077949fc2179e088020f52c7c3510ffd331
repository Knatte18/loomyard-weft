# Card 14 — engine-reset-flow

**Create:**
- `internal/websterengine/resetflow_test.go`
- `plan:internal/websterengine_test#TestResetFlow` -> `func TestResetFlow(t *testing.T)`

**Uses:**
- `plan:internal/websterengine_test#newWebRig`
- `plan:internal/websterengine_test#webRig.commit`
- `plan:internal/websterengine_test#webRig.seedRun`
- `plan:internal/websterengine_test#webRig.head`
- `internal/websterengine#PlanReset`
- `internal/websterengine#ArchiveRunAfterReset`
- `internal/websterengine#ArchiveRunRecord`
- `internal/hubforge#OpenFabric`

**After:**
- `2-reset-rules`
- `3-merge-rules`
- `11-engine-rig`

**Intent:**
Add the engine's reset and archive flow (D5) in `internal/websterengine/resetflow_test.go`, a file of tier1 tests over the rig of card 11.

`TestResetFlow` runs `PlanReset` over real state and real git through `t.Run` steps, each refusal reached through the state the rig's repository holds:
a merge in progress refuses; no recorded target and a missing commit refuse;
a tracked change the run did not write refuses and an untracked file is no dirt;
start resolves the oldest start, and the octopus merge base of diverging starts, and archives without moving when the starts share no ancestor;
last-batch-head, batch-start and report-head resolve their recorded commits.
It then runs `ArchiveRunAfterReset` after a reset to start, and `ArchiveRunRecord` refusing a held run lock.
`ResetDeps.Engines` is left nil, so the run's own writes are none and no session transcript is read; the exemption of own paths is card 2's row (D3).
No step hand-writes `ResetDeps.Branch` or `ParentBranch`, since such a closure would stand in for `fabricengine`'s branch read and the CLI's parent lookup (D3):
`Branch` is the `CurrentBranch` method of the rig's real fabric handle from `hubforge.OpenFabric`, and `ParentBranch` is left nil, which skips the parent-branch refusal.
The detached-HEAD and parent-branch refusals are card 2's rows, and the CLI's reset flow (`18-cli-reset-flow`) reaches them through the verb's real wiring.
Each step's hub is its own rig copy, so the test and its steps call `t.Parallel`; it touches no process-global state.
Each step asserts the `ResetPlan`, the error's sentinel or that it refused, and the repository and archive the call leaves, never a message's text (D5).

It holds the wiring `reset_integration_test.go`'s `TestPlanReset` and `archivereset_test.go` prove, which the engine's cut card deletes.

**Commit:** 14: Add the engine's reset and archive flow over real git
