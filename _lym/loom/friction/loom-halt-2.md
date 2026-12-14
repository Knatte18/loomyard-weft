loom halted blocked at Finalize

```
landing stop: landing gate's only failures are test packages over their time budget: github.com/Knatte18/loomyard/internal/creelcli, after merging parent branch "main", so no rerun or fixer runs; output: /home/knatte/Code/loomyard-LYMHUB/tent-git-shim-broker/.lym/verify/verify-13.log; way forward: send the run back to cut each named package's tests to a few broad ones under PATTERN-test-speed, then resume it; the budget finding in the output names each package's measured times, budget and slowest tests
```

producer: Finalize
state: blocked
anomaly: escalation-to-human
history_entries: 40
trace_file: /home/knatte/Code/loomyard-LYMHUB/tent-git-shim-broker/.lym/logs/trace-20261214T111618Z-14e6ed2bb1defadb-2112087.log

history:
- Preflight / done / 2026-12-13T18:40:35Z
- Record-Seed / done / 2026-12-13T18:40:36Z
- Ahead-Check / done / 2026-12-13T18:41:25Z
- Ahead-Await / done / 2026-12-13T18:41:26Z
- Drift-Baseline / skipped / 2026-12-13T18:41:27Z
- Parts-Write / skipped / 2026-12-13T18:41:27Z
- Parts-Plan-Write / skipped / 2026-12-13T18:41:27Z
- Plan-Write / done / 2026-12-13T19:02:54Z
- Plan-Bouncer / stuck / 2026-12-13T19:04:06Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-13T19:15:34Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-13T19:24:29Z / routed to Plan-Bouncer
- Plan-Bouncer / stuck / 2026-12-13T19:25:03Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-13T19:30:00Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-13T19:34:39Z / routed to Plan-Bouncer
- Plan-Bouncer / done / 2026-12-13T19:35:50Z
- Dependency-Await / reroute / 2026-12-14T08:21:48Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-14T08:27:38Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-14T08:35:13Z / routed to Plan-Bouncer
- Plan-Bouncer / done / 2026-12-14T08:36:32Z
- Dependency-Await / done / 2026-12-14T08:36:35Z
- Drift-Await / skipped / 2026-12-14T08:36:36Z
- Drift-Expect / skipped / 2026-12-14T08:36:36Z
- Weave / reroute / 2026-12-14T09:02:13Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-14T09:09:21Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-14T09:12:39Z / routed to Plan-Bouncer
- Plan-Bouncer / done / 2026-12-14T09:13:41Z
- Dependency-Await / done / 2026-12-14T09:13:51Z
- Drift-Await / skipped / 2026-12-14T09:13:51Z
- Drift-Expect / skipped / 2026-12-14T09:13:51Z
- Weave / done / 2026-12-14T09:36:38Z
- Parent-Align / done / 2026-12-14T10:46:45Z
- Drift-Verify / skipped / 2026-12-14T10:46:45Z
- Code-Bouncer / stuck / 2026-12-14T10:47:24Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-14T10:55:06Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-14T11:12:28Z / routed to Code-Bouncer
- Code-Bouncer / done / 2026-12-14T11:13:27Z
- Drift-Recheck / skipped / 2026-12-14T11:13:28Z
- Describe / done / 2026-12-14T11:16:17Z
- PR-Review / done / 2026-12-14T11:16:17Z
- Finalize / stuck / 2026-12-14T11:21:54Z
