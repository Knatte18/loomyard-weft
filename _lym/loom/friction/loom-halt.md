loom halted blocked at Finalize

```
landing stop: landing gate's only failures are test packages over their time budget or their cost baseline: github.com/Knatte18/loomyard/internal/beamcli, github.com/Knatte18/loomyard/internal/boardengine, github.com/Knatte18/loomyard/internal/hubgeom, github.com/Knatte18/loomyard/internal/loomcli, github.com/Knatte18/loomyard/internal/orchcli, github.com/Knatte18/loomyard/internal/reedcli, github.com/Knatte18/loomyard/internal/viewcli, after merging parent branch "main", so no rerun or fixer runs; output: /home/knatte/Code/loomyard-LYMHUB/autonomy-two-levels/.lym/verify/verify-11.log; way forward: send the run back to cut each named package's tests to a few broad ones under PATTERN-test-speed, or, for a cost the change must raise, to state it with "lym gate baseline raise <package> --reason <why>", then resume it; each package's budget finding line in the output names what rose
```

producer: Finalize
state: blocked
anomaly: escalation-to-human
history_entries: 20
trace_file: /home/knatte/Code/loomyard-LYMHUB/autonomy-two-levels/.lym/logs/trace-20261218T092031Z-00ab30c7baa643b8-2704125.log

history:
- Preflight / done / 2026-12-18T07:47:49Z
- Record-Write / done / 2026-12-18T07:47:54Z
- Drift-Baseline / skipped / 2026-12-18T07:48:00Z
- Drift-Await / skipped / 2026-12-18T07:48:05Z
- Drift-Expect / skipped / 2026-12-18T07:48:08Z
- Darn-Write / done / 2026-12-18T08:48:46Z
- Drift-Verify / skipped / 2026-12-18T08:48:51Z
- Code-Bouncer / stuck / 2026-12-18T08:49:16Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-18T08:57:22Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-18T09:05:50Z / routed to Code-Bouncer
- Code-Bouncer / awaiting / 2026-12-18T09:06:19Z
- Code-Bouncer / stuck / 2026-12-18T09:08:03Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-18T09:12:20Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-18T09:16:59Z / routed to Code-Bouncer
- Code-Bouncer / awaiting / 2026-12-18T09:17:18Z
- Code-Bouncer / done / 2026-12-18T09:18:35Z
- Drift-Recheck / skipped / 2026-12-18T09:18:37Z
- Describe / done / 2026-12-18T09:20:28Z
- PR-Review / done / 2026-12-18T09:20:30Z
- Finalize / stuck / 2026-12-18T09:32:00Z
