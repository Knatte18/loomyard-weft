loom halted blocked at Code-Burler-Fix

```
Code-Burler-Fix round 2's gate stopped on a failure that no fix or review round mends: The verify command's only failures are test packages over their time budget or their cost baseline: github.com/Knatte18/loomyard/internal/battencli, github.com/Knatte18/loomyard/internal/beamcli, github.com/Knatte18/loomyard/internal/fabriccli, github.com/Knatte18/loomyard/internal/shedverbs; the change under test edits the test or fixture files of github.com/Knatte18/loomyard/internal/battencli, github.com/Knatte18/loomyard/internal/beamcli, github.com/Knatte18/loomyard/internal/fabriccli; tier1 github.com/Knatte18/loomyard/internal/battencli rose past its cost baseline on septim: CPU seconds 46.8, 2.9 past the 43.8 a baseline of 29.2 allows; tier1 github.com/Knatte18/loomyard/internal/beamcli rose past its cost baseline on septim: CPU seconds 18.8, 0.4 past the 18.4 a baseline of 12.3 allows; tier1 github.com/Knatte18/loomyard/internal/fabriccli rose past its cost baseline on septim: CPU seconds 23.3, 0.1 past the 23.2 a baseline of 15.5 allows; tier1 github.com/Knatte18/loomyard/internal/shedverbs rose past its cost baseline on septim: CPU seconds 3.1, 0.1 past the 3.0 a baseline of 2.0 allows. No rerun or fixer mends it, so the run stops here; way forward: send the run back to cut each named package's tests to a few broad ones under PATTERN-test-speed, or, for a cost the change must raise, to state it with "lym gate baseline raise <package> --reason <why>", then resume it; each package's budget finding line in the output names what rose; full log: /home/knatte/Code/loomyard-LYMHUB/dobby-runs-in-process/.lym/verify/verify-4.log; the accepted review is kept, so a resume with "lym loom resume" once that is settled hands the finished fix to judgment
```

producer: Code-Burler-Fix
state: blocked
anomaly: escalation-to-human
history_entries: 14
trace_file: /home/knatte/Code/loomyard-LYMHUB/dobby-runs-in-process/.lym/logs/trace-20261218T192142Z-727ba0ab85e318ac-1970831.log

history:
- Preflight / done / 2026-12-18T18:24:22Z
- Record-Write / done / 2026-12-18T18:24:30Z
- Drift-Baseline / skipped / 2026-12-18T18:24:35Z
- Drift-Await / skipped / 2026-12-18T18:24:48Z
- Drift-Expect / skipped / 2026-12-18T18:24:53Z
- Darn-Write / done / 2026-12-18T18:46:22Z
- Drift-Verify / skipped / 2026-12-18T18:46:27Z
- Code-Bouncer / stuck / 2026-12-18T18:47:11Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-18T18:53:33Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-18T19:11:23Z / routed to Code-Bouncer
- Code-Bouncer / awaiting / 2026-12-18T19:12:16Z
- Code-Bouncer / stuck / 2026-12-18T19:13:15Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-18T19:21:36Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-18T19:48:55Z
