loom halted blocked at Finalize

```
landing stop: landing gate's only failures are test packages over their time budget or their cost baseline: github.com/Knatte18/loomyard/internal/gatecli, after merging parent branch "main", so no rerun or fixer runs; output: /home/knatte/Code/loomyard-LYMHUB/scoper-none-silent-nested-module/.lym/verify/verify-5.log; way forward: send the run back to cut each named package's tests to a few broad ones under PATTERN-test-speed, or, for a cost the change must raise, to state it with "lym gate baseline raise <package> --reason <why>", then resume it; each package's budget finding line in the output names what rose
```

producer: Finalize
state: blocked
anomaly: escalation-to-human
history_entries: 15
trace_file: /home/knatte/Code/loomyard-LYMHUB/scoper-none-silent-nested-module/.lym/logs/trace-20261218T152810Z-a348645d07ab13b1-4176920.log

history:
- Preflight / done / 2026-12-18T14:52:55Z
- Record-Write / done / 2026-12-18T14:52:58Z
- Drift-Baseline / skipped / 2026-12-18T14:53:02Z
- Drift-Await / skipped / 2026-12-18T14:53:05Z
- Drift-Expect / skipped / 2026-12-18T14:53:11Z
- Darn-Write / done / 2026-12-18T15:01:52Z
- Drift-Verify / skipped / 2026-12-18T15:01:56Z
- Code-Bouncer / stuck / 2026-12-18T15:02:18Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-18T15:07:22Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-18T15:26:01Z / routed to Code-Bouncer
- Code-Bouncer / done / 2026-12-18T15:26:29Z
- Drift-Recheck / skipped / 2026-12-18T15:26:33Z
- Describe / done / 2026-12-18T15:28:03Z
- PR-Review / done / 2026-12-18T15:28:07Z
- Finalize / stuck / 2026-12-18T15:35:42Z
