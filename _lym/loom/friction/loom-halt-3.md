loom halted blocked at Code-Burler-Fix

```
Code-Burler-Fix round 2's gate stopped on a failure that no fix or review round mends: The verify command's only failures are test packages over their time budget or their cost baseline: github.com/Knatte18/loomyard/internal/farmlive; the change under test edits the test or fixture files of github.com/Knatte18/loomyard/internal/farmlive; tier1 github.com/Knatte18/loomyard/internal/farmlive rose past its cost baseline on neve: sleep seconds 64, 8.5 past the 55.5 a baseline of 37 allows. No rerun or fixer mends it, so the run stops here; way forward: send the run back to cut each named package's tests to a few broad ones under PATTERN-test-speed, or, for a cost the change must raise, to state it with "lym gate baseline raise <package> --reason <why>", then resume it; each package's budget finding line in the output names what rose; full log: /home/knatte/Code/loomyard-LYMHUB/peer-service-pairing/.lym/verify/verify-17.log; the accepted review is kept, so a resume with "lym loom resume" once that is settled hands the finished fix to judgment
```

producer: Code-Burler-Fix
state: blocked
anomaly: escalation-to-human
history_entries: 40
trace_file: /home/knatte/Code/loomyard-LYMHUB/peer-service-pairing/.lym/logs/trace-20261218T181753Z-856f8155691f3aad-365598.log

history:
- Preflight / done / 2026-12-18T12:27:09Z
- Record-Seed / done / 2026-12-18T12:27:11Z
- Ahead-Check / done / 2026-12-18T12:27:47Z
- Ahead-Await / done / 2026-12-18T12:27:48Z
- Drift-Baseline / skipped / 2026-12-18T12:27:50Z
- Parts-Write / skipped / 2026-12-18T12:27:52Z
- Parts-Plan-Write / skipped / 2026-12-18T12:27:53Z
- Plan-Write / done / 2026-12-18T12:55:50Z
- Plan-Bouncer / stuck / 2026-12-18T12:56:39Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-18T13:05:51Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-18T13:10:33Z / routed to Plan-Bouncer
- Plan-Bouncer / stuck / 2026-12-18T13:11:03Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-18T13:19:59Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-18T13:23:14Z / routed to Plan-Bouncer
- Plan-Bouncer / stuck / 2026-12-18T13:24:20Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-18T13:27:26Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-18T13:27:42Z / routed to Plan-Bouncer
- Plan-Bouncer / done / 2026-12-18T13:28:06Z
- Dependency-Await / reroute / 2026-12-18T14:54:19Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-18T15:04:39Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-18T15:07:50Z / routed to Plan-Bouncer
- Plan-Bouncer / awaiting / 2026-12-18T15:09:01Z
- Plan-Bouncer / done / 2026-12-18T15:10:31Z
- Dependency-Await / done / 2026-12-18T15:10:43Z
- Drift-Await / skipped / 2026-12-18T15:10:44Z
- Drift-Expect / skipped / 2026-12-18T15:10:46Z
- Weave / done / 2026-12-18T16:57:01Z
- Drift-Verify / skipped / 2026-12-18T16:57:05Z
- Code-Bouncer / stuck / 2026-12-18T16:57:34Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-18T17:03:47Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-18T17:51:39Z / routed to Code-Bouncer
- Code-Bouncer / stuck / 2026-12-18T17:51:43Z
- Code-Bouncer / stuck / 2026-12-18T17:51:52Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-18T17:58:12Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-18T18:13:17Z
- Code-Burler-Fix / stuck / 2026-12-18T18:13:30Z / routed to Code-Bouncer
- Code-Bouncer / awaiting / 2026-12-18T18:14:17Z
- Code-Bouncer / stuck / 2026-12-18T18:16:17Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-18T18:17:50Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-18T18:25:47Z
