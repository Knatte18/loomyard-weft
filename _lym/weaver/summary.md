# Plan: autonomy-levels-rules

## Batches

- `01-autonomy-level-names`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/boardengine/beammodes.go`, `internal/dobbyengine/severe_test.go`, `internal/dobbyengine/tasksetting_test.go`, `internal/hubgeom/autonomy.go`, `internal/loomcli/notifystamp_integration_test.go`, `internal/loomcli/wiring.go`, `internal/reedengine/bar.go`, `internal/shedarbiter/prompt_test.go`, `internal/sheddriver/stopidentity_test.go`, `internal/stopclass/stopclass.go`, `internal/stopclass/stopclass_test.go`, `internal/testkit/tmuxrec/testdata/session-ends.json`, `internal/testkit/tmuxrec/testdata/session-not-started.json`, `internal/testkit/tmuxrec/testdata/session-paste.json`, `internal/testkit/tmuxrec/testdata/session-start-stop.json`
  - Pattern departures: none
- `02-autonomy-level-migration`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/configreg/configreg_test.go`
  - Pattern departures: none
- `03-settlement-action-table`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/stopclass/stopclass.go`
  - Pattern departures: none
- `04-run-sites-ask-table`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/loomcli/circling.go`, `internal/sheddriver/driverules.go`, `internal/sheddriver/stopidentity.go`, `internal/sheddriver/stopidentity_test.go`, `internal/slackcli/cli.go`
  - Pattern departures: none
  - Signature changes: internal/loomcli#circlingDeps.autonomy: a field returning the level, whether it read, and the read's refusal -> func() (level stopclass.Level, refusal error, read bool) (the order follows hubgeom.AutonomyWithRefusal, so the field is wired by returning its call.)
- `05-dobby-sites-ask-table`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/dobbyengine/severe.go`, `internal/stopclass/stopclass_test.go`
  - Pattern departures: none
- `06-triage-cadence-keys`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/boardengine/beammodes.go`, `internal/dobbyengine/config.go`, `internal/dobbyengine/triagesetting.go`, `internal/hubgeom/beammodes.go`
  - Pattern departures: none
- `07-role-renders-table`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/orchengine/autonomytable_test.go`, `internal/orchengine/prompt.go`
  - Pattern departures: none
- `08-beam-triage`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/beamcli/dobbyintake.go`, `internal/beamcli/dobbynoticestamp_integration_test.go`, `internal/dobbyengine/intake_test.go`, `internal/dobbyengine/triage.go`
  - Pattern departures: none
- `09-autonomy-table-pattern`: done after 1 attempt(s)
  - Files changed outside its targets: `internal/stopclass/levelscan_enforcement_test.go`
  - Pattern departures: none
