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

**After:**
- `2-root-gate-rules`
- `5-root-session-flow`

**Intent:**
Add the gated run flow (D5) to `internal/shuttleengine/flow_test.go`, the `tier0` file card 5 created.

`TestGatedRunFlow_RepromptPassAndAttach` starts a gated run with `Runner.StartGated` over a scripted gate entry that fails once and then passes.
`Run.Wait` goes through the re-prompt and the pass; the flow asserts the re-prompt text the reed received, the `Result` outcome `OutcomeDone`, and the gate outcome's entry states and attempts in the result and run record.
It then calls `Runner.AttachGated` on the finished run, asserting the recorded outcome without a second gate run, and on a run whose strand died with its outputs missing, asserting the respawn answer as `AttachGated` reports it: its found bool is false, and `fakeReed.RemoveStrandCalls` records the dead strand's removal.
It drives the step, state and recheck functions card 2 extracted, so their wiring into `handleGatedBoundary` and `evaluateGate` is proved here.
It runs in about one second of one `tier0` run.
