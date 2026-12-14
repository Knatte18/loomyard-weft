loom halted blocked at Finalize

```
landing stop: the fixer spent every attempt of Finalize and the landing gate still fails; log: /home/knatte/Code/loomyard-LYMHUB/farm-tier1-cmd-lym-oom/.lym/verify/verify-8.log; way forward: fix the failure on the task branch, then `lym loom resume`
```

producer: Finalize
state: blocked
anomaly: escalation-to-human
history_entries: 23
trace_file: /home/knatte/Code/loomyard-LYMHUB/farm-tier1-cmd-lym-oom/.lym/logs/trace-20261214T141336Z-6cd16d042894ae50-1751395.log

history:
- Preflight / done / 2026-12-14T13:49:40Z
- Record-Write / done / 2026-12-14T13:49:41Z
- Drift-Baseline / skipped / 2026-12-14T13:49:42Z
- Drift-Await / skipped / 2026-12-14T13:49:42Z
- Drift-Expect / skipped / 2026-12-14T13:49:42Z
- Darn-Write / done / 2026-12-14T13:54:07Z
- Drift-Verify / skipped / 2026-12-14T13:54:08Z
- Code-Bouncer / stuck / 2026-12-14T13:54:44Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-14T13:59:59Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-14T14:04:03Z / routed to Code-Bouncer
- Code-Bouncer / awaiting / 2026-12-14T14:04:32Z
- Code-Bouncer / stuck / 2026-12-14T14:05:51Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-14T14:07:02Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-14T14:09:40Z / routed to Code-Bouncer
- Code-Bouncer / awaiting / 2026-12-14T14:10:04Z
- Code-Bouncer / stuck / 2026-12-14T14:11:06Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-14T14:12:00Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-14T14:12:02Z / routed to Code-Bouncer
- Code-Bouncer / done / 2026-12-14T14:12:20Z
- Drift-Recheck / skipped / 2026-12-14T14:12:21Z
- Describe / done / 2026-12-14T14:13:35Z
- PR-Review / done / 2026-12-14T14:13:35Z
- Finalize / stuck / 2026-12-14T14:43:40Z
