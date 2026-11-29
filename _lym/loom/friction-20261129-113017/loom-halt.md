loom halted blocked at Darn-Write

```
Darn-Write (seats): the chair's session timed out and was stopped; elapsed 3h0m1s, limit 3h0m0s, last session state busy (cause background); way forward: run lym loom resume, which starts the row over in a fresh session
```

producer: Darn-Write
state: blocked
anomaly: escalation-to-human
history_entries: 6
trace_file: /home/knatte/Code/loomyard-LYMHUB/weaver-bench-revised/.lym/logs/trace-20261129T060828Z-c123eb8494effdc1-1329444.log

history:
- Preflight / done / 2026-11-29T06:08:27Z
- Record-Write / done / 2026-11-29T06:08:28Z
- Drift-Baseline / skipped / 2026-11-29T06:08:28Z
- Drift-Await / skipped / 2026-11-29T06:08:28Z
- Drift-Expect / skipped / 2026-11-29T06:08:29Z
- Darn-Write / stuck / 2026-11-29T09:08:31Z
