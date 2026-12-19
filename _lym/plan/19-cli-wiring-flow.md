# Card 19 — cli-wiring-flow

**Create:**
- `internal/webstercli/wiringflow_test.go`
- `plan:internal/webstercli#TestWiringFlow` -> `func TestWiringFlow(t *testing.T)`

**Uses:**
- `plan:internal/webstercli#newCLIRig`
- `plan:internal/webstercli#cliRig.run`
- `plan:internal/webstercli#cliRig.commit`
- `plan:internal/webstercli#cliRig.setConfig`
- `plan:internal/webstercli#cliRig.failCorrespondenceRecord`
- `internal/webstercli#Command`

**After:**
- `10-cli-outcome-rules`
- `16-cli-rig`

**Intent:**
Add the CLI's wiring and pre-run flow (D6) in `internal/webstercli/wiringflow_test.go`, a file of tier1 tests over the rig of card 16.

`TestWiringFlow` enters through the `lym webster` root `Command` and its pre-run, with `t.Run` steps:
a standalone run outside any hub writes nothing into its target directory;
a hub entered from the wrong place refuses;
a stale stamp reconciles the hub base;
`fabricSync` commits the run's records from a verb at the anchor root and at nested path depths;
and with the correspondence record failing, provoked through `failCorrespondenceRecord`, `fabricSync` answers committed beside its error and the records commit is on the records branch.
Each step asserts the exit, the envelope's `ok` and keys, and the files or records commit left, never a message's text.
Each value a step needs in `fabric.yaml` or `gate.yaml` is written through `setConfig`.
The standalone step changes no process-global state, so the test and its steps call `t.Parallel`, each over its own rig copy or temp directory.

It holds the wiring of `cli_integration_test.go`'s three tests and `sync_integration_test.go`'s `TestFabricSync_CommitsAtEveryRelPathDepth` and `TestFabricSync_ReportsCommittedWhenCorrespondenceRecordFails`,
which the CLI's cut card deletes.

**Commit:** 19: Add the CLI's wiring and pre-run flow over a rig hub
