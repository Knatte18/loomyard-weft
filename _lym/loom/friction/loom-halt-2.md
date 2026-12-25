loom halted blocked at Finalize

```
landing stop: landing gate's only failures are test packages over their time budget, their cost baseline or their merge base's test count: github.com/Knatte18/loomyard/internal/beamcli, github.com/Knatte18/loomyard/internal/loomcli, github.com/Knatte18/loomyard/internal/reedcli, github.com/Knatte18/loomyard/internal/reedengine, github.com/Knatte18/loomyard/internal/viewcli; the change under test edits the test or fixture files of github.com/Knatte18/loomyard/internal/beamcli, github.com/Knatte18/loomyard/internal/loomcli, github.com/Knatte18/loomyard/internal/reedcli, github.com/Knatte18/loomyard/internal/reedengine, after merging parent branch "main", so no rerun or fixer runs; output: /home/knatte/Code/loomyard-LYMHUB/auto-button-inherit/.lym/verify/verify-10.log; way forward: send the run back to cut each named package's tests to a few broad ones under PATTERN-test-speed, to make a new test a row or an assertion of an existing table-driven test or flow, or, for a cost or a test count the change must raise, to state it with "lym gate baseline raise <package> --reason <why>", then run "lym loom goto --to Finalize" and "lym loom resume" in the task worktree; each package's budget finding line in the output names what rose
```

producer: Finalize
state: blocked
anomaly: escalation-to-human
history_entries: 15
trace_file: /home/knatte/Code/loomyard-LYMHUB/auto-button-inherit/.lym/logs/trace-20261225T195736Z-06715a694b508353-714118.log

history:
- Preflight / done / 2026-12-25T19:27:36Z
- Record-Write / done / 2026-12-25T19:27:38Z
- Drift-Baseline / skipped / 2026-12-25T19:27:40Z
- Drift-Await / skipped / 2026-12-25T19:27:42Z
- Drift-Expect / skipped / 2026-12-25T19:27:46Z
- Darn-Write / done / 2026-12-25T19:37:39Z
- Drift-Verify / skipped / 2026-12-25T19:37:41Z
- Code-Bouncer / stuck / 2026-12-25T19:38:19Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-25T19:41:56Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-25T19:48:16Z / routed to Code-Bouncer
- Code-Bouncer / done / 2026-12-25T19:48:34Z
- Drift-Recheck / skipped / 2026-12-25T19:48:36Z
- Describe / done / 2026-12-25T19:49:48Z
- PR-Review / done / 2026-12-25T19:49:50Z
- Finalize / stuck / 2026-12-25T19:57:31Z / repeats 1, last at 2026-12-25T20:00:18Z
