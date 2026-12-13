---
round: 2
entries:
  - key: triage-batch-min-meaning-change-no-reinterpretation
    status: open
    finding: F1
    reason: "1eba45e7b flags board run_settings, but aa279b920 adds a new BLOCKING defect: FlagProfileTriageBatchCap (internal/dobbyengine/reinterpret.go) unmarshals profiles.yaml into a four-level map, so the template's `defaults: {tapestry: solid}` strings give a yaml TypeError; applyReinterpretations then fails the reconcile walk (walk.go:308) on such a hub, profiles marker unwritten, and drops the flag lines already collected, the beam ones included, whose marker is already written"
  - key: filing-run-state-read-from-board-display
    status: closed
    finding: F2
    reason: "62dc109f5 and 01dbf7c6a read the filer's state through pairteardown.NewRunListing and runfsm.Judge in internal/beamcli/dobbytriage.go and remove RunStatusState; NoRun keeping notes waiting departs from the proposed fix, but reads no board display state and stays bounded by beam.triage_batch_min"
---
