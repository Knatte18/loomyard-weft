# Card 14 — shedengine-run-flow

**Create:**
- `plan:internal/shedengine#TestRunFlow` -> `func TestRunFlow(t *testing.T)`

**Uses:**
- `internal/shedengine#newTestShed`
- `internal/shedengine#linearChain`
- `internal/shedengine#seedStatus`
- `internal/shedengine#readStatus`
- `internal/shedengine#funcProducer`
- `internal/shedengine#scriptedRerouteProducer`

**After:**
- `12-shedengine-resume-rule`
- `13-shedengine-goto-rows`

**Intent:** Add the package's broad run flow (D4): one table that drives `Shed` through its exported `Step`, `Run` and `Goto` over the rig, proving the reads, `decideOutcome`, the resume rules and the writes wire together.

`TestRunFlow` is `tier0`, in `internal/shedengine/run_routing_test.go`, `t.Parallel` per row, adding about 1 second to one `tier0` run.
Its rows are two chains, each driven step by step from a seeded status file:
a linear chain that runs every row to Done and ends done at its last row;
and a branching chain that routes a Stuck through `OnStuck`, reroutes through `OnReroute`, halts at its bounce budget, resumes from the halt,
pauses on a requested pause and resumes, takes a goto onto an earlier row, and runs on to Done.
After each step the row asserts the `StepResult`'s state and next row and the status file's state, current producer and history outcomes, read with `readStatus`; no row reads an unexported field.
