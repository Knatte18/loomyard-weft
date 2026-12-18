loom halted blocked at Code-Burler-Fix

```
Code-Burler-Fix round 1's gate stopped on a failure that no fix or review round mends: The verify command's only failures are test packages over their time budget or their cost baseline: github.com/Knatte18/loomyard/internal/shedengine; the change under test edits the test or fixture files of github.com/Knatte18/loomyard/internal/shedengine; tier1 github.com/Knatte18/loomyard/internal/shedengine rose past its cost baseline on septim: CPU seconds 11.6, 0.6 past the 11.0 a baseline of 7.3 allows. No rerun or fixer mends it, so the run stops here; way forward: send the run back to cut each named package's tests to a few broad ones under PATTERN-test-speed, or, for a cost the change must raise, to state it with "lym gate baseline raise <package> --reason <why>", then resume it; each package's budget finding line in the output names what rose; full log: /home/knatte/Code/loomyard-LYMHUB/halt-note-flattens-stop-report/.lym/verify/verify-4.log; the accepted review is kept, so a resume with "lym loom resume" once that is settled hands the finished fix to judgment
```

producer: Code-Burler-Fix
state: blocked
anomaly: escalation-to-human
history_entries: 10
trace_file: /home/knatte/Code/loomyard-LYMHUB/halt-note-flattens-stop-report/.lym/logs/trace-20261218T185831Z-1af17833d91b32ce-1511476.log

history:
- Preflight / done / 2026-12-18T18:47:44Z
- Record-Write / done / 2026-12-18T18:47:46Z
- Drift-Baseline / skipped / 2026-12-18T18:47:48Z
- Drift-Await / skipped / 2026-12-18T18:47:50Z
- Drift-Expect / skipped / 2026-12-18T18:47:52Z
- Darn-Write / done / 2026-12-18T18:54:42Z
- Drift-Verify / skipped / 2026-12-18T18:54:44Z
- Code-Bouncer / stuck / 2026-12-18T18:55:02Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-18T18:58:29Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-18T19:02:22Z
