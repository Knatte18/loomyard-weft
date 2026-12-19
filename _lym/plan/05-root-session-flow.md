# Card 5 — root-session-flow

**Create:**
- `internal/shuttleengine/flow_test.go`
- `plan:internal/shuttleengine#TestSessionFlow_StartSendWaitReadStop` -> `func TestSessionFlow_StartSendWaitReadStop(t *testing.T)`

**Uses:**
- `internal/shuttleengine#newFixture`
- `internal/shuttleengine#fakeReed`
- `internal/shuttleengine#sessionFakeEngine`
- `plan:internal/shuttleengine#bareEngine`
- `internal/shuttleengine#Runner.Start`
- `internal/shuttleengine#Run.Send`
- `internal/shuttleengine#Run.Wait`
- `internal/shuttleengine#Run.SessionState`
- `internal/shuttleengine#Run.Stop`

**After:**
- `1-root-rig`
- `2-root-gate-rules`
- `3-root-turn-end-rule`
- `4-root-limit-rule`

**Intent:**
Add the root package's session flow (D5) in the new file `internal/shuttleengine/flow_test.go`, a file of `tier0` tests over the rig card 1 made.

`TestSessionFlow_StartSendWaitReadStop` drives only exported calls: `Runner.Start`, which returns the `*Run`, then `Run.Send`, `Run.Wait` to a scripted turn end, `Run.SessionState`, then `Run.Stop`.
(`Runner.StartSession` returns an `OpenResult`, which carries no `*Run`, so the flow starts with `Runner.Start`.)
It asserts what the package exports or records: the `Result` outcome `Wait` returns, the session state read, the run record's outcome after the stop, and the reed calls `fakeReed` records (the strand added, the text sent, the strand removed).
A second row runs a fork-authorized spec to `OutcomeDone`, once over the plain `fakeEngine`, asserting a non-nil `Result.ForkAudit`, and once over `bareEngine`, the card-1 hider, asserting that `Wait` returns the error naming an engine that cannot audit the forks its record authorizes.
That keeps the missing-capability branch reachable and tested, as the parent's recorded F1 decision requires; a fork audit the engine cannot make guards a finished run being cleaned up as audited.
It asserts no unexported field.
It proves the wiring the rows of cards 2, 3 and 4 leave out, so the package's cut card may drop a narrow start, send, wait or stop test this flow covers.
It runs in about one second of one `tier0` run, on the rig's fast clock.
