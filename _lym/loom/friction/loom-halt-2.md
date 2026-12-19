loom halted blocked at Code-Burler-Fix

```
Code-Burler-Fix round 2's gate stopped on a failure that no fix or review round mends: The verify command's only failures are test packages over their time budget or their cost baseline: github.com/Knatte18/loomyard/cmd/lym, github.com/Knatte18/loomyard/internal/adoptcli, github.com/Knatte18/loomyard/internal/battencli, github.com/Knatte18/loomyard/internal/boardengine, github.com/Knatte18/loomyard/internal/fabriccli, github.com/Knatte18/loomyard/internal/hardencli, github.com/Knatte18/loomyard/internal/hubreconcile, github.com/Knatte18/loomyard/internal/runpusher, github.com/Knatte18/loomyard/internal/tendercli; the change under test edits the test or fixture files of github.com/Knatte18/loomyard/cmd/lym, github.com/Knatte18/loomyard/internal/battencli, github.com/Knatte18/loomyard/internal/boardengine; tier1 github.com/Knatte18/loomyard/cmd/lym rose past its cost baseline on neve in its run, and its re-run measured every rise past its allowance again: processes 761, 65 past the 696 a baseline of 580 allows, git calls 752, 70.4 past the 681.6 a baseline of 568 allows; w...; tier1 github.com/Knatte18/loomyard/internal/adoptcli rose past its cost baseline on neve in its run, and its re-run measured every rise past its allowance again: processes 1110, 186 past the 924 a baseline of 770 allows, git calls 1110, 186 past the 924 a baseline of 770...; tier1 github.com/Knatte18/loomyard/internal/battencli rose past its cost baseline on neve in its run, and its re-run measured every rise past its allowance again: processes 5462, 278 past the 5184 a baseline of 4320 allows, git calls 5462, 278 past the 5184 a baseline of...; tier1 github.com/Knatte18/loomyard/internal/boardengine rose past its cost baseline on neve in its run, and its re-run measured every rise past its allowance again: processes 4090, 179.2 past the 3910.8 a baseline of 3259 allows, git calls 4090, 179.2 past the 3910.8 a b...; tier1 github.com/Knatte18/loomyard/internal/fabriccli rose past its cost baseline on neve in its run, and its re-run measured every rise past its allowance again: processes 4110, 32.4 past the 4077.6 a baseline of 3398 allows, git calls 4103, 33.8 past the 4069.2 a basel...; tier1 github.com/Knatte18/loomyard/internal/hardencli rose past its cost baseline on neve in its run, and its re-run measured every rise past its allowance again: processes 778, 104.8 past the 673.2 a baseline of 561 allows, git calls 777, 105 past the 672 a baseline of ...; tier1 github.com/Knatte18/loomyard/internal/hubreconcile rose past its cost baseline on neve in its run, and its re-run measured every rise past its allowance again: processes 1559, 222.2 past the 1336.8 a baseline of 1114 allows, git calls 1559, 222.2 past the 1336.8 a ...; tier1 github.com/Knatte18/loomyard/internal/runpusher rose past its cost baseline on neve in its run, and its re-run measured every rise past its allowance again: processes 743, 44.6 past the 698.4 a baseline of 582 allows, git calls 739, 45.4 past the 693.6 a baseline o...; tier1 github.com/Knatte18/loomyard/internal/tendercli rose past its cost baseline on neve in its run, and its re-run measured every rise past its allowance again: processes 1006, 353.2 past the 652.8 a baseline of 544 allows, git calls 1006, 353.2 past the 652.8 a baseli.... No rerun or fixer mends it, so the run stops here; way forward: send the run back to cut each named package's tests to a few broad ones under PATTERN-test-speed, or, for a cost the change must raise, to state it with "lym gate baseline raise <package> --reason <why>", then resume it; each package's budget finding line in the output names what rose; full log: /home/knatte/Code/loomyard-LYMHUB/dobby-pass-gate-remaining-calls/.lym/verify/verify-10.log; the accepted review is kept, so a resume with "lym loom resume" once that is settled hands the finished fix to judgment
```

producer: Code-Burler-Fix
state: blocked
anomaly: escalation-to-human
history_entries: 15
trace_file: /home/knatte/Code/loomyard-LYMHUB/dobby-pass-gate-remaining-calls/.lym/logs/trace-20261219T134531Z-ad501421e10da10e-3556715.log

history:
- Preflight / done / 2026-12-19T13:07:03Z
- Record-Write / done / 2026-12-19T13:07:04Z
- Drift-Baseline / skipped / 2026-12-19T13:07:06Z
- Drift-Await / skipped / 2026-12-19T13:07:08Z
- Drift-Expect / skipped / 2026-12-19T13:07:09Z
- Darn-Write / done / 2026-12-19T13:26:41Z
- Drift-Verify / skipped / 2026-12-19T13:26:42Z
- Code-Bouncer / stuck / 2026-12-19T13:27:09Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-19T13:33:35Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-19T13:41:24Z
- Code-Burler-Fix / stuck / 2026-12-19T13:41:32Z / routed to Code-Bouncer
- Code-Bouncer / awaiting / 2026-12-19T13:41:57Z
- Code-Bouncer / stuck / 2026-12-19T13:43:16Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-19T13:45:29Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-19T13:50:29Z
