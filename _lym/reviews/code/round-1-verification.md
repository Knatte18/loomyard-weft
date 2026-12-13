---
round: 1
entries:
  - key: triage-batch-min-meaning-change-no-reinterpretation
    status: open
    finding: F1
    reason: "740778ff2 and 8be6b485a flag the Bolt and worktree beam.yaml values below 240, but FlagTriageBatchCap (internal/dobbyengine/reinterpret.go) never reads board run_settings, a site F1 names: entryTaskSetting (internal/dobbyengine/tasksetting.go) still reads beam.triage_batch_min from there, so a short value set on a board entry now caps the wait for its run with no flag and no way forward"
---
