loom halted blocked at Finalize

```
landing stop: landing gate's only failures are test packages over their time budget or their cost baseline: github.com/Knatte18/loomyard/internal/relayengine; the change under test edits the test or fixture files of github.com/Knatte18/loomyard/internal/relayengine, after merging parent branch "main", so no rerun or fixer runs; output: /home/knatte/Code/loomyard-LYMHUB/answerer-records-decision/.lym/verify/verify-5.log; way forward: send the run back to cut each named package's tests to a few broad ones under PATTERN-test-speed, or, for a cost the change must raise, to state it with "lym gate baseline raise <package> --reason <why>", then run "lym loom goto --to Finalize" and "lym loom resume" in the task worktree; each package's budget finding line in the output names what rose
```

producer: Finalize
state: blocked
anomaly: escalation-to-human
history_entries: 16
trace_file: /home/knatte/Code/loomyard-LYMHUB/answerer-records-decision/.lym/logs/trace-20261219T094324Z-a45759239c0e64a9-2526053.log

history:
- Preflight / done / 2026-12-19T09:06:03Z
- Record-Write / done / 2026-12-19T09:06:06Z
- Drift-Baseline / skipped / 2026-12-19T09:06:12Z
- Drift-Await / skipped / 2026-12-19T09:06:16Z
- Drift-Expect / skipped / 2026-12-19T09:06:18Z
- Darn-Write / done / 2026-12-19T09:16:31Z
- Drift-Verify / skipped / 2026-12-19T09:16:34Z
- Code-Bouncer / stuck / 2026-12-19T09:17:02Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-19T09:22:51Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-19T09:36:21Z
- Code-Burler-Fix / stuck / 2026-12-19T09:36:34Z / routed to Code-Bouncer
- Code-Bouncer / done / 2026-12-19T09:37:42Z
- Drift-Recheck / skipped / 2026-12-19T09:37:44Z
- Describe / done / 2026-12-19T09:39:49Z
- PR-Review / done / 2026-12-19T09:39:54Z
- Finalize / stuck / 2026-12-19T09:43:20Z / repeats 1, last at 2026-12-19T09:45:19Z
