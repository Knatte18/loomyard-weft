loom halted blocked at Finalize

```
landing stop: landing gate's only failures are test packages over their time budget or their cost baseline: github.com/Knatte18/loomyard/internal/gatecli, after merging parent branch "main", so no rerun or fixer runs; output: /home/knatte/Code/loomyard-LYMHUB/farm-skipped-tests-run-local/.lym/verify/verify-7.log; way forward: send the run back to cut each named package's tests to a few broad ones under PATTERN-test-speed, or, for a cost the change must raise, to state it with "lym gate baseline raise <package> --reason <why>", then resume it; each package's budget finding line in the output names what rose
```

producer: Finalize
state: blocked
anomaly: escalation-to-human
history_entries: 19
trace_file: /home/knatte/Code/loomyard-LYMHUB/farm-skipped-tests-run-local/.lym/logs/trace-20261218T074942Z-10fb0cdb3132d5d6-3649972.log

history:
- Preflight / done / 2026-12-18T06:42:24Z
- Record-Write / done / 2026-12-18T06:42:30Z
- Drift-Baseline / skipped / 2026-12-18T06:42:34Z
- Drift-Await / skipped / 2026-12-18T06:42:42Z
- Drift-Expect / skipped / 2026-12-18T06:42:49Z
- Darn-Write / done / 2026-12-18T06:49:37Z
- Drift-Verify / skipped / 2026-12-18T06:49:41Z
- Code-Bouncer / stuck / 2026-12-18T06:50:08Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-18T06:54:24Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-18T06:59:11Z / routed to Code-Bouncer
- Code-Bouncer / awaiting / 2026-12-18T06:59:36Z
- Code-Bouncer / stuck / 2026-12-18T07:00:50Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-18T07:03:35Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-18T07:46:14Z / routed to Code-Bouncer
- Code-Bouncer / done / 2026-12-18T07:47:24Z
- Drift-Recheck / skipped / 2026-12-18T07:47:29Z
- Describe / done / 2026-12-18T07:49:37Z
- PR-Review / done / 2026-12-18T07:49:40Z
- Finalize / stuck / 2026-12-18T08:08:41Z
