# Card 7 — farm-results-relay

**Create:**
- `plan:internal/gateslot#FarmResultsReceiver` -> `type FarmResultsReceiver interface`
- `plan:internal/farmlisten#socketClient.sendResultsChunk` -> `func (c *socketClient) sendResultsChunk(body []byte) error`

**Edit:**
- `internal/gateslot#FarmLease.Run`
- `internal/gateslot#FarmLease.readRun`
- `internal/farmlisten#runRelay`
- `internal/farmlisten#runRelay.receive`
- `internal/farmlisten#runRelay.next`
- `internal/farmlisten#runRelay.drain`
- `internal/farmlisten_test#TestSocketWithAFarm`

**Extends:**
- `internal/farmlisten/doc.go`

**Uses:**
- `plan:internal/farmwire#FrameResultsChunk`
- `plan:internal/farmwire#ResultsChunk`
- `plan:internal/farmwire#JUnitFileEnv`
- `internal/farmlisten_test#startFarm`
- `internal/gateslot/doc.go`

**Intent:** Relay a farm run's results chunks from the held farm to the gate call, in order with its output (D3).
The listener sits between the farm and every gate call, so the chunks reach `gatecli` only through it,
though the decision record's package list names no `farmlisten` change.

`runRelay` buffers frames, type and body, instead of bare bodies, so a results chunk keeps its place among the run's output.
`receive` buffers a `FrameResultsChunk` as it does run data, under the same `farmwire.RunBufferBytes` bound.
`drain` writes run data to the client as now, and hands a results chunk to the client's `sendResultsChunk`
when the client has one; a client without it drops the chunk.
`socketClient.sendResultsChunk` decodes the body as a `farmwire.ResultsChunk`
and sends it as a `SocketMessage` of kind `FrameResultsChunk` carrying `ResultsChunk`.
A body that does not decode is dropped with a log line, and the hub then reads the file as missing.
Bound: a 32 MiB file that arrives faster than the gate call takes it can pass the relay's 8 MiB buffer bound,
which cancels the run as it cancels any run whose client lags;
the attempt then has no verdict and the tier runs on this machine.

`FarmResultsReceiver` is the interface, `ReceiveResults(farmwire.ResultsChunk) error`, of an output that takes a run's results chunks.
`FarmLease.readRun` hands a `FrameResultsChunk` message to the output when it implements the interface,
and ends the run with the receiver's error as its output error; an output that does not implement it drops the chunk.
`FarmLease.Run`'s doc says so.
`Run`'s signature stays, so its callers and the `farmLease` stand-ins in `gatecli`'s tests are untouched.

`TestSocketWithAFarm` (tier1) gains a subtest on a live farm through `startFarm`:
a run whose request sets `JUnitResults` and whose command writes more than two chunks' bytes to `"$LYM_JUNIT_FILE"`
reaches `Run`'s output, a test type that records its writes and implements `FarmResultsReceiver`,
as chunks whose offsets join to the bytes the command wrote, the last one marked, all received before `Run` returns its result.
A run that does not ask for the file receives no chunk.
`doc.go`'s Runs section says the relay carries results chunks with the output.

**ImpactSummary:** The listener's relay buffer changes element type and the lease client gains one optional hand-off; output relaying and every existing caller keep their behaviour.
