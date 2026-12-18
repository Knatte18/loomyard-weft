loom halted blocked at Finalize

```
landing stop: landing gate's only failures are test packages over their time budget or their cost baseline: github.com/Knatte18/loomyard/internal/loomrecipe, github.com/Knatte18/loomyard/internal/shuttleparity, github.com/Knatte18/loomyard/internal/tendercli, github.com/Knatte18/loomyard/internal/tenting, after merging parent branch "main", so no rerun or fixer runs; output: /home/knatte/Code/loomyard-LYMHUB/tmuxkit-closure-cut/.lym/verify/verify-10.log; way forward: send the run back to cut each named package's tests to a few broad ones under PATTERN-test-speed, or, for a cost the change must raise, to state it with "lym gate baseline raise <package> --reason <why>", then resume it; each package's budget finding line in the output names what rose
```

producer: Finalize
state: blocked
anomaly: escalation-to-human
history_entries: 22
trace_file: /home/knatte/Code/loomyard-LYMHUB/tmuxkit-closure-cut/.lym/logs/trace-20261218T083439Z-77d3f9bba11c5ff3-951362.log

history:
- Preflight / done / 2026-12-18T06:54:21Z
- Record-Write / done / 2026-12-18T06:54:24Z
- Drift-Baseline / skipped / 2026-12-18T06:54:30Z
- Drift-Await / skipped / 2026-12-18T06:54:34Z
- Drift-Expect / skipped / 2026-12-18T06:54:36Z
- Darn-Write / stuck / 2026-12-18T07:25:16Z
- Darn-Write / stuck / 2026-12-18T07:34:15Z
- Darn-Write / done / 2026-12-18T07:57:27Z
- Drift-Verify / skipped / 2026-12-18T07:57:47Z
- Code-Bouncer / stuck / 2026-12-18T07:58:06Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-18T08:03:12Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-18T08:27:23Z / routed to Code-Bouncer
- Code-Bouncer / awaiting / 2026-12-18T08:28:09Z
- Code-Bouncer / awaiting / 2026-12-18T08:28:15Z
- Code-Bouncer / stuck / 2026-12-18T08:28:46Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-18T08:30:24Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-18T08:31:43Z / routed to Code-Bouncer
- Code-Bouncer / done / 2026-12-18T08:32:07Z
- Drift-Recheck / skipped / 2026-12-18T08:32:09Z
- Describe / done / 2026-12-18T08:34:33Z
- PR-Review / done / 2026-12-18T08:34:36Z
- Finalize / stuck / 2026-12-18T08:51:51Z
