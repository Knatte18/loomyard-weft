loom halted blocked at Finalize

```
landing stop: landing gate's only failures are test packages over their time budget or their cost baseline: github.com/Knatte18/loomyard/internal/tenting, github.com/Knatte18/loomyard/internal/testkit/envkit, after merging parent branch "main", so no rerun or fixer runs; output: /home/knatte/Code/loomyard-LYMHUB/run-machinery-core/.lym/verify/verify-14.log; way forward: send the run back to cut each named package's tests to a few broad ones under PATTERN-test-speed, or, for a cost the change must raise, to state it with "lym gate baseline raise <package> --reason <why>", then resume it; each package's budget finding line in the output names what rose
```

producer: Finalize
state: blocked
anomaly: escalation-to-human
history_entries: 16
trace_file: /home/knatte/Code/loomyard-LYMHUB/run-machinery-core/.lym/logs/trace-20261218T070259Z-aebcf8843e188c13-1734748.log

history:
- Preflight / done / 2026-12-17T14:38:11Z
- Record-Write / done / 2026-12-17T14:38:14Z
- Drift-Baseline / skipped / 2026-12-17T14:38:19Z
- Drift-Await / skipped / 2026-12-17T14:38:21Z
- Drift-Expect / skipped / 2026-12-17T14:38:23Z
- Darn-Write / stuck / 2026-12-18T06:34:40Z
- Darn-Write / done / 2026-12-18T06:40:01Z
- Drift-Verify / skipped / 2026-12-18T06:40:03Z
- Code-Bouncer / stuck / 2026-12-18T06:40:22Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-18T06:48:12Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-18T06:59:49Z / routed to Code-Bouncer
- Code-Bouncer / done / 2026-12-18T07:00:18Z
- Drift-Recheck / skipped / 2026-12-18T07:00:19Z
- Describe / done / 2026-12-18T07:02:55Z
- PR-Review / done / 2026-12-18T07:02:57Z
- Finalize / stuck / 2026-12-18T07:29:45Z
