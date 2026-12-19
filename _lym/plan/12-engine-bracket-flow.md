# Card 12 — engine-bracket-flow

**Create:**
- `internal/websterengine/bracketflow_test.go`
- `plan:internal/websterengine_test#TestBracketFlow` -> `func TestBracketFlow(t *testing.T)`

**Uses:**
- `plan:internal/websterengine_test#newWebRig`
- `plan:internal/websterengine_test#webRig.commit`
- `plan:internal/websterengine_test#webRig.seedRun`
- `plan:internal/websterengine_test#webRig.head`
- `internal/websterengine#BeginBatch`
- `internal/websterengine#RecheckFailedBatch`
- `internal/websterengine#AcceptPendingAudit`
- `internal/websterengine#AcceptBatchFabricReference`

**After:**
- `3-merge-rules`
- `4-audit-rules`
- `11-engine-rig`

**Intent:**
Add the engine's batch-bracket flow (D5) in `internal/websterengine/bracketflow_test.go`, a file of tier1 tests over the rig of card 11.

`TestBracketFlow` runs one rig hub through `t.Run` steps that call only the package's exported API:
`BeginBatch` records the batch's start commit as the real HEAD;
`RecheckFailedBatch` clears a batch failed on its done-checks once the cause is gone, applies after a clean parent merge-in, and leaves other failures to the recovery;
`AcceptPendingAudit` over seeded findings that name no contract file, so it reads no session transcript, clears paths matching the last batch head,
refuses a differing path, an ignored path, a missing recorded commit and a commit past the head, accepts after a reset of HEAD and over the verify gate's fix commits,
and refuses a changed records-side path;
`AcceptBatchFabricReference` clears a failed batch's read-only fabric reference on a clean tree and refuses a dirty one.
Each step asserts the outcome the API returns, its error's sentinel or kind, and the state and repository it leaves, never a message's text (D5).
It reaches the reads cards 3 and 4's rows rest on: the first-parent walk, `runplan`'s suspect-path classification and evidence bases over real git.
The findings seeded are the run's own state, saved through `seedRun`; no `fakeGit`, `fakeIndex`, scripted fork audit or `shuttlefake` value is used (D3).

Each step's hub is its own rig copy, so the test and its steps call `t.Parallel`; it touches no process-global state.

It holds the wiring that `beginbatch_git_test.go`, `suspect_test.go`, `recheckbatch_test.go` and `acceptbatch_test.go` prove today, which the engine's cut card then deletes.

**Commit:** 12: Add the engine's batch-bracket flow over real git
