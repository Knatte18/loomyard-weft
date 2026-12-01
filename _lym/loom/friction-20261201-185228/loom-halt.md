loom halted failed at Code-Burler-Fix

```
shedadapters: Code-Burler-Fix (burler-fix): round 1 attempt 1: fix: burler: shuttle run: seatengine: chair wait: shuttle: gate: loomshed: verify gate: read the verify command: config key "gate.gates.code-burler-fix": scope "own"; want card, diff, all or marked; fix it with "lym config gate" from the prime; a session that is not the prime takes none of these steps; it reports status: FAILED and the orch runs them
```

producer: Code-Burler-Fix
state: failed
anomaly: producer-hard-failure
history_entries: 9
trace_file: /home/knatte/Code/loomyard-LYMHUB/fabric-rules-into-core/.lym/logs/trace-20261201T180101Z-3bde80c27565be31-2344438.log

history:
- Preflight / done / 2026-12-01T17:25:32Z
- Record-Write / done / 2026-12-01T17:25:33Z
- Drift-Baseline / skipped / 2026-12-01T17:25:34Z
- Drift-Await / skipped / 2026-12-01T17:25:34Z
- Drift-Expect / skipped / 2026-12-01T17:25:35Z
- Darn-Write / done / 2026-12-01T17:51:00Z
- Drift-Verify / skipped / 2026-12-01T17:51:01Z
- Code-Bouncer / stuck / 2026-12-01T17:51:25Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-01T18:01:00Z / routed to Code-Burler-Fix
