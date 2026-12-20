loom halted blocked at Darn-Write

```
gate did not pass after 3 attempts; findings: /home/knatte/Code/loomyard-LYMHUB/lym-long-lived-heap-cut/.lym/shed/lym-long-lived-heap-cut/gate-findings/Darn-Write.md; way forward: run "lym loom resume" in the task worktree, which re-spawns Darn-Write with a fresh verify budget
```

producer: Darn-Write
state: blocked
anomaly: escalation-to-human
history_entries: 6
trace_file: /home/knatte/Code/loomyard-LYMHUB/lym-long-lived-heap-cut/.lym/logs/trace-20261220T103501Z-406dc72186c7f9f7-2751424.log

history:
- Preflight / done / 2026-12-20T10:34:58Z
- Record-Write / done / 2026-12-20T10:35:00Z
- Drift-Baseline / skipped / 2026-12-20T10:35:02Z
- Drift-Await / skipped / 2026-12-20T10:35:03Z
- Drift-Expect / skipped / 2026-12-20T10:35:04Z
- Darn-Write / stuck / 2026-12-20T11:08:28Z
