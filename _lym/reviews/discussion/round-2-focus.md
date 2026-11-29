---
round: 2
exclude_lenses: []
focus:
  - "reed during a replayed boot: do reed's own process, clock, sleep and file reads in internal/reedengine, beyond the reedengine.Outside fields, all pass through a boundary the decision record's replay controls?"
  - "Every process a replay spawns (the sh run, hook commands such as editRecordHookCommand, batchingNudgeHookCommand and creelStopHookCommand under internal/shuttleengine/claudeengine, and reed's panes): which lym binary, HOME, CLAUDE_CONFIG_DIR, PATH and stamp-time value does each get, and what bounds what it can reach on the host?"
  - "Replay matching in D3 and D4: for each value that differs between recording and replay (the run id from internal/shuttleengine/rundir.go, session id, encoded project directory, pid-named registry files, config-dir path, timestamps), how is it bound, and for each file effect, what fixes its position among the recorded calls?"
  - "What the recorder takes in D2 and D3: which files from the provider config directory, the anchor's .lym run directory and the git directory can enter testdata, and what refuses a secret or another session's file?"
  - "D6 and D7 against internal/loomcli/finalize_queue_integration_test.go and internal/landingshed (fixerrun.go, fixreview.go): can each moved row reach the end it pins with the recorded scenarios, including its gate, commits, fixer config, fix-review session and run hooks, and does each tier3 recording test have a real merge surface and spec source?"
---

Every lens the latest round ran produced findings at MEDIUM or worse, so none is excluded.
