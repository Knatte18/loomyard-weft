# Card 6 — root-gated-flow

**Create:**
- `plan:internal/shuttleengine#TestGatedRunFlow_RepromptPassAndAttach` -> `func TestGatedRunFlow_RepromptPassAndAttach(t *testing.T)`

**Uses:**
- `internal/shuttleengine#newFixture`
- `internal/shuttleengine#fakeReed`
- `internal/shuttleengine#fakeEngine`
- `internal/shuttleengine#Runner.StartGated`
- `internal/shuttleengine#Runner.AttachGated`
- `internal/shuttleengine#Run.Wait`
- `internal/shuttleengine#GateResult`
- `internal/shuttleengine#seedAttachRun`
- `internal/shuttleengine#seedAttachRunOpts`
- `internal/shuttleengine#seedPresentReedState`
- `internal/shuttleengine#strandRemovable`

**After:**
- `2-root-gate-rules`
- `5-root-session-flow`

**Intent:**
Add the gated run flow (D5) to `internal/shuttleengine/flow_test.go`, the `tier0` file card 5 created.

`TestGatedRunFlow_RepromptPassAndAttach` starts a gated run with `Runner.StartGated` over a scripted gate entry that fails once and then passes.
`Run.Wait` goes through the re-prompt and the pass; the flow asserts the re-prompt text the reed received, the `Result` outcome `OutcomeDone`, and the gate outcome's entry states and attempts in the result and run record.
It then calls `Runner.AttachGated` twice, each over a run record seeded with `seedAttachRun` (`attach_test.go`) under its own output files and strand, with reed's state seeded by `seedPresentReedState`.
The run `Run.Wait` finalized cannot be attached to, since `finalize` removes its run dir on `OutcomeDone`.

- Finished run: the record's outcome reads running, its strand is live, every output file exists and the run dir's events file holds the turn end, as `TestAttach_GateThreading` seeds it, so the harvest runs at a turn boundary.
  The flow asserts found true, the outcome `OutcomeDone`, a passed gate and one gate call for the attach.
- Respawning run: the output files are missing and reed tracks a strand `strandRemovable` accepts, such as a live one under a record with a terminal outcome.
  The flow asserts found false and one `fakeReed.RemoveStrandCalls` entry for that strand.

It drives the step, state and recheck functions card 2 extracted, so their wiring into `handleGatedBoundary` and `evaluateGate` is proved here.
It runs in about one second of one `tier0` run.
