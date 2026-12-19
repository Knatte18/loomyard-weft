# Card 20 — shedverbs-verb-flow

**Create:**
- `plan:internal/shedverbs#TestVerbsFlow` -> `func TestVerbsFlow(t *testing.T)`

**Uses:**
- `internal/shedverbs#newTestPaths`
- `internal/shedverbs#seedStatus`
- `internal/shedverbs#newFakeShed`
- `internal/shedverbs#execEnvelope`
- `internal/shedverbs#seedBlocked`
- `internal/shedverbs#gotoSpec`

**After:**
- `18-shedverbs-step-rules`

**Intent:** Add the package's broad verb flow (D4): one table over `run`, `step`, `status`, `pause` and `goto` against a seeded status file, through the verbs' cobra commands.

`TestVerbsFlow` is `tier0`, in `internal/shedverbs/step_test.go`, `t.Parallel` per row, adding about 1 second to one `tier0` run.
Each row seeds a status file, runs one verb's command over the rig's fake shed, and asserts the envelope's kind, refusal, transient and progress fields, the exit code and the status file written:
`run` to done; `step` to a next row, to a busy refusal and to a producer error carrying its transient class; `status` of a running and a halted run;
`pause` of a running run; and `goto` onto an earlier row of a blocked run and a refused goto.
The envelope's closed key set stays in `TestStepEnvelope_KeySetIsClosed` and the short envelopes' in `internal/shedverbs/steprecord_test.go`; the flow asserts values, not the key set.
