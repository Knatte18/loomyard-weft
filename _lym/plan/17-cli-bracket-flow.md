# Card 17 — cli-bracket-flow

**Create:**
- `internal/webstercli/bracketflow_test.go`
- `plan:internal/webstercli#TestBracketVerbsFlow` -> `func TestBracketVerbsFlow(t *testing.T)`

**Uses:**
- `plan:internal/webstercli#newCLIRig`
- `plan:internal/webstercli#cliRig.run`
- `plan:internal/webstercli#cliRig.commit`
- `plan:internal/webstercli#cliRig.seedRun`

**After:**
- `10-cli-outcome-rules`
- `16-cli-rig`

**Intent:**
Add the CLI's bracket-verbs flow (D6) in `internal/webstercli/bracketflow_test.go`, a file of tier1 tests over the rig of card 16.

`TestBracketVerbsFlow` enters through the `lym webster` cobra verbs alone, with `t.Run` steps over one rig hub:
`begin-batch` begins a batch and fabric-commits its state;
`recover-batch` on its re-check path records a batch failed on its done-checks done once the cause is gone, and returns before any recovery agent starts;
`accept-audit` accepts a pending finding, is idempotent, and refuses a differing path;
and a bracket verb with no run in progress refuses.
Each step asserts the envelope's `ok`, its keys and the state and records commit the verb leaves, never a message's text (D5, D6).
recover-batch's spawn and attach, record-batch and fix-plan and fix-verify stay out of the flow, since each needs an agent (D6 and the added recover-batch entry).

Each step's hub is its own rig copy, so the test and its steps call `t.Parallel`; it touches no process-global state.

It holds the wiring of `acceptaudit_test.go`, the begin-batch and re-check tests of `verbs_test.go` and `TestBracketVerbs_NoRunInProgressWayForward`, which the CLI's cut card deletes.

**Commit:** 17: Add the CLI's bracket-verbs flow over a rig hub
