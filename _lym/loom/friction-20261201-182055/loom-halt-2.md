loom halted blocked at Finalize

```
landing stop: the fixer spent every attempt of Finalize and the landing gate still fails; log: /home/knatte/Code/loomyard-LYMHUB/area-creel-identity/.lym/verify/verify-13.log; fixer commits: b2c3cbb373c18a32c5040b385512580570c7a50c..bd35f9e5f4a785c687cdf93cb445ff73eea0c4a5; way forward: fix the failure on the task branch, then `lym loom resume`
```

producer: Finalize
state: blocked
anomaly: escalation-to-human
history_entries: 22
trace_file: /home/knatte/Code/loomyard-LYMHUB/area-creel-identity/.lym/logs/trace-20261201T175902Z-1fb5840f9093bbd8-2162608.log

history:
- Preflight / done / 2026-12-01T12:12:18Z
- Record-Write / done / 2026-12-01T12:12:18Z
- Drift-Baseline / skipped / 2026-12-01T12:12:19Z
- Drift-Await / skipped / 2026-12-01T12:12:19Z
- Drift-Expect / skipped / 2026-12-01T12:12:19Z
- Darn-Write / done / 2026-12-01T15:15:20Z
- Drift-Verify / skipped / 2026-12-01T15:15:21Z
- Code-Bouncer / stuck / 2026-12-01T15:15:50Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-01T16:22:35Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-01T16:56:58Z / routed to Code-Bouncer
- Code-Bouncer / stuck / 2026-12-01T16:57:36Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-01T17:03:01Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-01T17:09:31Z / routed to Code-Bouncer
- Code-Bouncer / awaiting / 2026-12-01T17:10:35Z
- Code-Bouncer / stuck / 2026-12-01T17:12:48Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-01T17:17:40Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-01T17:47:10Z / routed to Code-Bouncer
- Code-Bouncer / done / 2026-12-01T17:48:09Z
- Drift-Recheck / skipped / 2026-12-01T17:48:10Z
- Describe / done / 2026-12-01T17:49:46Z
- PR-Review / done / 2026-12-01T17:49:48Z
- Finalize / stuck / 2026-12-01T18:10:42Z
