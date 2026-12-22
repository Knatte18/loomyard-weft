loom halted blocked at Weave

```
the re-entry stopped: runplan: recorded partition does not match the plan: plan cards 25-landingshed-second-cut, 26-pairteardown-second-cut, 27-fabriccli-second-cut, 28-gitrepo-second-cut, 29-measure-after-second-cut are in no recorded batch; way forward: put the plan's card set back as the recorded partition holds it, or run lym weaver reset to start the run over from the plan it started with; plan directory /home/knatte/Code/loomyard-LYMHUB/test-cut-landing-fabric/_lym/plan; state file /home/knatte/Code/loomyard-LYMHUB/test-cut-landing-fabric/_lym/weaver/state.json; last report /home/knatte/Code/loomyard-LYMHUB/test-cut-landing-fabric/_lym/weaver/reports/23-gitrepo-cut-a1.yaml; journal /home/knatte/Code/loomyard-LYMHUB/test-cut-landing-fabric/_lym/weaver/journal.md; decision record /home/knatte/Code/loomyard-LYMHUB/test-cut-landing-fabric/_lym/discussion/decision-record.md; way forward: fix what the stop names, then re-step the Weave row
```

producer: Weave
state: blocked
anomaly: escalation-to-human
history_entries: 40
trace_file: /home/knatte/Code/loomyard-LYMHUB/test-cut-landing-fabric/.lym/logs/trace-20261222T153716Z-bd9c8a7435a23b4e-1445998.log

history:
- Motif / done / 2026-12-19T17:45:07Z
- Discussion-Write / done / 2026-12-19T17:54:18Z
- Discussion-Bouncer / stuck / 2026-12-19T17:54:47Z / routed to Discussion-Burler-Review
- Discussion-Burler-Review / stuck / 2026-12-19T18:04:01Z / routed to Discussion-Burler-Fix
- Discussion-Burler-Fix / stuck / 2026-12-19T18:13:50Z / routed to Discussion-Bouncer
- Discussion-Bouncer / awaiting / 2026-12-19T18:14:56Z
- Discussion-Bouncer / stuck / 2026-12-19T18:17:27Z / routed to Discussion-Burler-Review
- Discussion-Burler-Review / stuck / 2026-12-19T18:24:34Z / routed to Discussion-Burler-Fix
- Discussion-Burler-Fix / stuck / 2026-12-19T18:27:59Z / routed to Discussion-Bouncer
- Discussion-Bouncer / awaiting / 2026-12-19T18:28:55Z
- Discussion-Bouncer / done / 2026-12-19T18:30:05Z
- Arras / done / 2026-12-19T18:30:07Z
- Preflight / done / 2026-12-19T18:30:09Z
- Record-Seed / done / 2026-12-19T18:30:11Z
- Ahead-Check / done / 2026-12-19T18:30:13Z
- Ahead-Await / done / 2026-12-19T18:30:14Z
- Drift-Baseline / skipped / 2026-12-19T18:30:16Z
- Parts-Write / skipped / 2026-12-19T18:30:18Z
- Parts-Plan-Write / skipped / 2026-12-19T18:30:19Z
- Plan-Write / done / 2026-12-19T18:56:04Z
- Plan-Bouncer / stuck / 2026-12-19T18:57:08Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-19T19:08:54Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-19T19:15:01Z / routed to Plan-Bouncer
- Plan-Bouncer / stuck / 2026-12-19T19:16:10Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-19T19:25:10Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-19T19:29:01Z / routed to Plan-Bouncer
- Plan-Bouncer / awaiting / 2026-12-19T19:30:06Z
- Plan-Bouncer / done / 2026-12-19T19:32:32Z
- Dependency-Await / done / 2026-12-19T19:32:42Z
- Drift-Await / skipped / 2026-12-19T19:32:44Z
- Drift-Expect / skipped / 2026-12-19T19:32:45Z
- Weave / stuck / 2026-12-20T10:51:58Z / repeats 1, last at 2026-12-20T10:56:17Z
- Plan-Burler-Review / goto / 2026-12-22T15:28:07Z
- Plan-Burler-Review / stuck / 2026-12-22T15:31:12Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-22T15:35:35Z / routed to Plan-Bouncer
- Plan-Bouncer / done / 2026-12-22T15:37:02Z
- Dependency-Await / done / 2026-12-22T15:37:14Z
- Drift-Await / skipped / 2026-12-22T15:37:17Z
- Drift-Expect / skipped / 2026-12-22T15:37:18Z
- Weave / stuck / 2026-12-22T15:37:20Z
