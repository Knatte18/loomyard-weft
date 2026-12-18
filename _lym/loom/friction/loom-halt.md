loom halted blocked at Finalize

```
landing stop: landing gate's only failures are test packages over their time budget or their cost baseline: github.com/Knatte18/loomyard/internal/battencli, github.com/Knatte18/loomyard/internal/beamcli, github.com/Knatte18/loomyard/internal/boardengine, github.com/Knatte18/loomyard/internal/fabriccli, after merging parent branch "main", so no rerun or fixer runs; output: /home/knatte/Code/loomyard-LYMHUB/hubforge-batten-beam-board-fab/.lym/verify/verify-4.log; way forward: send the run back to cut each named package's tests to a few broad ones under PATTERN-test-speed, or, for a cost the change must raise, to state it with "lym gate baseline raise <package> --reason <why>", then resume it; each package's budget finding line in the output names what rose
```

producer: Finalize
state: blocked
anomaly: escalation-to-human
history_entries: 15
trace_file: /home/knatte/Code/loomyard-LYMHUB/hubforge-batten-beam-board-fab/.lym/logs/trace-20261218T152032Z-70eda14d3364f711-3872566.log

history:
- Preflight / done / 2026-12-18T14:42:52Z
- Record-Write / done / 2026-12-18T14:42:57Z
- Drift-Baseline / skipped / 2026-12-18T14:43:02Z
- Drift-Await / skipped / 2026-12-18T14:43:05Z
- Drift-Expect / skipped / 2026-12-18T14:43:09Z
- Darn-Write / done / 2026-12-18T15:01:49Z
- Drift-Verify / skipped / 2026-12-18T15:01:51Z
- Code-Bouncer / stuck / 2026-12-18T15:02:22Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-18T15:06:50Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-18T15:15:36Z / routed to Code-Bouncer
- Code-Bouncer / done / 2026-12-18T15:16:28Z
- Drift-Recheck / skipped / 2026-12-18T15:16:31Z
- Describe / done / 2026-12-18T15:20:27Z
- PR-Review / done / 2026-12-18T15:20:30Z
- Finalize / stuck / 2026-12-18T15:28:17Z
