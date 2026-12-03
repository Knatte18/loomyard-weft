loom halted blocked at Finalize

```
landing stop: the fixer spent every attempt of Finalize and the landing gate still fails; log: /home/knatte/Code/loomyard-LYMHUB/status-line-row-kind/.lym/verify/verify-9.log; fixer commits: 19bb968c1483ff79505dc2ec69803eb6f4498b4e..19bb968c1483ff79505dc2ec69803eb6f4498b4e; way forward: fix the failure on the task branch, then `lym loom resume`
```

producer: Finalize
state: blocked
anomaly: escalation-to-human
history_entries: 18
trace_file: /home/knatte/Code/loomyard-LYMHUB/status-line-row-kind/.lym/logs/trace-20261202T211439Z-0d81d7b245a110b9-2122930.log

history:
- Preflight / done / 2026-12-02T20:42:43Z
- Record-Write / done / 2026-12-02T20:42:45Z
- Drift-Baseline / skipped / 2026-12-02T20:42:46Z
- Drift-Await / skipped / 2026-12-02T20:42:46Z
- Drift-Expect / skipped / 2026-12-02T20:42:46Z
- Darn-Write / done / 2026-12-02T20:55:02Z
- Drift-Verify / skipped / 2026-12-02T20:55:03Z
- Code-Bouncer / stuck / 2026-12-02T20:55:31Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-02T20:59:44Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-02T21:07:03Z / routed to Code-Bouncer
- Code-Bouncer / stuck / 2026-12-02T21:07:31Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-02T21:09:42Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-02T21:12:53Z / routed to Code-Bouncer
- Code-Bouncer / done / 2026-12-02T21:13:22Z
- Drift-Recheck / skipped / 2026-12-02T21:13:23Z
- Describe / done / 2026-12-02T21:14:36Z
- PR-Review / done / 2026-12-02T21:14:39Z
- Finalize / stuck / 2026-12-03T07:04:12Z
