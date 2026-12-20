loom halted blocked at Finalize

```
landing stop: the landing gate failed with no failed run, as when a farm takes no run of this hub, so no run is to blame and each keeps its place in the landing queue; output: /home/knatte/Code/loomyard-LYMHUB/tenter-start-label-attribution/.lym/verify/verify-12.log; way forward: read the output for why the gate call stopped, mend that cause, then `lym loom resume`, which gates again
```

producer: Finalize
state: blocked
anomaly: escalation-to-human
history_entries: 20
trace_file: /home/knatte/Code/loomyard-LYMHUB/tenter-start-label-attribution/.lym/logs/trace-20261220T105517Z-e39133ed89d96299-3122892.log

history:
- Preflight / done / 2026-12-20T09:49:03Z
- Record-Write / done / 2026-12-20T09:49:07Z
- Drift-Baseline / skipped / 2026-12-20T09:49:13Z
- Drift-Await / skipped / 2026-12-20T09:49:19Z
- Drift-Expect / skipped / 2026-12-20T09:49:22Z
- Darn-Write / done / 2026-12-20T10:20:45Z
- Drift-Verify / skipped / 2026-12-20T10:20:46Z
- Code-Bouncer / stuck / 2026-12-20T10:21:12Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-20T10:26:40Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-20T10:48:03Z / routed to Code-Bouncer
- Code-Bouncer / awaiting / 2026-12-20T10:48:33Z
- Code-Bouncer / stuck / 2026-12-20T10:49:35Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-20T10:51:54Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-20T10:51:56Z / routed to Code-Bouncer
- Code-Bouncer / awaiting / 2026-12-20T10:52:22Z
- Code-Bouncer / done / 2026-12-20T10:53:20Z
- Drift-Recheck / skipped / 2026-12-20T10:53:21Z
- Describe / done / 2026-12-20T10:54:44Z
- PR-Review / done / 2026-12-20T10:54:46Z
- Finalize / stuck / 2026-12-20T10:55:13Z / repeats 1, last at 2026-12-20T10:56:17Z
