loom halted blocked at Darn-Write

```
the writer left the decision record invalid: added-decision-dropped: the record dropped the entry `### Added after Discussion (parent, 2026-12-09): Who runs the bench arms`; restore it from the record's history, since an added entry is never the writer's to remove; way forward: restore each failing file under _lym to its latest version "lym loom validate-discussion" accepts (the committed copy when the damage is uncommitted, restored with "git -C _lym checkout HEAD -- discussion/<file>"), commit it with "lym fabric commit", which the orch runs when a session lym refuses it from reports status: FAILED, then run "lym loom resume"
```

producer: Darn-Write
state: blocked
anomaly: escalation-to-human
history_entries: 6
trace_file: /home/knatte/Code/loomyard-LYMHUB/lean-arras-vs-darn-bench-b1/.lym/logs/trace-20261209T083028Z-cf2de20df5268199-1912035.log

history:
- Preflight / done / 2026-12-09T08:30:27Z
- Record-Write / done / 2026-12-09T08:30:27Z
- Drift-Baseline / skipped / 2026-12-09T08:30:28Z
- Drift-Await / skipped / 2026-12-09T08:30:28Z
- Drift-Expect / skipped / 2026-12-09T08:30:28Z
- Darn-Write / stuck / 2026-12-09T08:38:24Z
