loom halted blocked at Code-Burler-Fix

```
Code-Burler-Fix round 1's gate stopped on a failure that no fix or review round mends: The gate merged the parent branch's tip d5b66a9d1b44071740e2f7deb83e73a9fc180621 and ran again on the merged tree; full log: /home/knatte/Code/loomyard-LYMHUB/heddle-launch-la-followup-a3d1c9/.lym/verify/verify-16.log; the accepted review is kept, so a resume with "lym loom resume" once that is settled runs the fixer again over the same review, and its gate runs again
```

producer: Code-Burler-Fix
state: blocked
anomaly: escalation-to-human
history_entries: 11
trace_file: /home/knatte/Code/loomyard-LYMHUB/heddle-launch-la-followup-a3d1c9/.lym/logs/trace-20261223T140836Z-9274dd75a81846de-321652.log

history:
- Preflight / done / 2026-12-20T10:36:09Z
- Record-Write / done / 2026-12-20T10:36:12Z
- Drift-Baseline / skipped / 2026-12-20T10:36:16Z
- Drift-Await / skipped / 2026-12-20T10:36:18Z
- Drift-Expect / skipped / 2026-12-20T10:36:23Z
- Darn-Write / stuck / 2026-12-20T11:03:40Z
- Darn-Write / done / 2026-12-23T14:00:21Z
- Drift-Verify / skipped / 2026-12-23T14:00:23Z
- Code-Bouncer / stuck / 2026-12-23T14:00:50Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-23T14:08:34Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-23T15:05:15Z
