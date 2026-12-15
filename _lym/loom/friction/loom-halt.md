loom halted blocked at Darn-Write

```
Darn-Write (seats): the chair's session timed out and was stopped; elapsed 3h0m1s, limit 3h0m0s, last session state busy (cause turn); way forward: run lym loom resume, which starts the row over in a fresh session
```

producer: Darn-Write
state: blocked
anomaly: escalation-to-human
history_entries: 6
trace_file: /home/knatte/Code/loomyard-LYMHUB/area-trial-lyt/.lym/logs/trace-20261215T110828Z-faf48efade76c270-3592349.log

history:
- Preflight / done / 2026-12-15T11:08:26Z
- Record-Write / done / 2026-12-15T11:08:27Z
- Drift-Baseline / skipped / 2026-12-15T11:08:29Z
- Drift-Await / skipped / 2026-12-15T11:08:30Z
- Drift-Expect / skipped / 2026-12-15T11:08:31Z
- Darn-Write / stuck / 2026-12-15T14:08:35Z
