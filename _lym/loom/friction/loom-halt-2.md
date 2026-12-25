loom halted blocked at Finalize

```
landing stop: landing gate's only failures are test packages over their time budget, their cost baseline or their merge base's test count: github.com/Knatte18/loomyard/contracts/stencils, github.com/Knatte18/loomyard/internal/boardcli, github.com/Knatte18/loomyard/internal/boardengine; the change under test edits the test or fixture files of github.com/Knatte18/loomyard/internal/boardcli, github.com/Knatte18/loomyard/internal/boardengine, after merging parent branch "main", so no rerun or fixer runs; output: /home/knatte/Code/loomyard-LYMHUB/run-note-default-project/.lym/verify/verify-7.log; way forward: send the run back to cut each named package's tests to a few broad ones under PATTERN-test-speed, to make a new test a row or an assertion of an existing table-driven test or flow, or, for a cost or a test count the change must raise, to state it with "lym gate baseline raise <package> --reason <why>", then run "lym loom goto --to Finalize" and "lym loom resume" in the task worktree; each package's budget finding line in the output names what rose
```

producer: Finalize
state: blocked
anomaly: escalation-to-human
history_entries: 16
trace_file: /home/knatte/Code/loomyard-LYMHUB/run-note-default-project/.lym/logs/trace-20261225T195939Z-b246ed8edf96668a-741676.log

history:
- Preflight / done / 2026-12-25T19:29:39Z
- Record-Write / done / 2026-12-25T19:29:41Z
- Drift-Baseline / skipped / 2026-12-25T19:29:43Z
- Drift-Await / skipped / 2026-12-25T19:29:45Z
- Drift-Expect / skipped / 2026-12-25T19:29:46Z
- Darn-Write / stuck / 2026-12-25T19:34:59Z
- Darn-Write / done / 2026-12-25T19:37:40Z
- Drift-Verify / skipped / 2026-12-25T19:37:42Z
- Code-Bouncer / stuck / 2026-12-25T19:38:12Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-25T19:41:41Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-25T19:57:33Z / routed to Code-Bouncer
- Code-Bouncer / done / 2026-12-25T19:58:22Z
- Drift-Recheck / skipped / 2026-12-25T19:58:24Z
- Describe / done / 2026-12-25T19:59:35Z
- PR-Review / done / 2026-12-25T19:59:37Z
- Finalize / stuck / 2026-12-25T20:06:59Z
