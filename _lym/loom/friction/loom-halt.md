loom halted blocked at Finalize

```
landing stop: the fixer spent every attempt of Finalize and the landing gate still fails; log: /home/knatte/Code/loomyard-LYMHUB/followup-slug-over-limit/.lym/verify/verify-7.log; fixer commits: 2c3e4f24f63a3cfd87204b3d3e26818464d1bb24..a9649746e7d537e89e757cf4304f1cba768ffdba; way forward: fix the failure on the task branch, then `lym loom resume`
```

producer: Finalize
state: blocked
anomaly: escalation-to-human
history_entries: 15
trace_file: /home/knatte/Code/loomyard-LYMHUB/followup-slug-over-limit/.lym/logs/trace-20261214T141723Z-26564afaf8319fe2-1827719.log

history:
- Preflight / done / 2026-12-14T13:50:40Z
- Record-Write / done / 2026-12-14T13:50:41Z
- Drift-Baseline / skipped / 2026-12-14T13:50:41Z
- Drift-Await / skipped / 2026-12-14T13:50:42Z
- Drift-Expect / skipped / 2026-12-14T13:50:42Z
- Darn-Write / done / 2026-12-14T13:53:16Z
- Drift-Verify / skipped / 2026-12-14T13:53:16Z
- Code-Bouncer / stuck / 2026-12-14T13:53:39Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-14T13:56:32Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-14T14:01:24Z / routed to Code-Bouncer
- Code-Bouncer / done / 2026-12-14T14:01:46Z
- Drift-Recheck / skipped / 2026-12-14T14:01:47Z
- Describe / done / 2026-12-14T14:17:21Z
- PR-Review / done / 2026-12-14T14:17:23Z
- Finalize / stuck / 2026-12-14T14:43:35Z
