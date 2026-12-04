loom halted blocked at Weave

```
the plan-level verify stopped: gatefixer: read the fixer frame: stencilstore: stencil "gatefix-frame-cold" was written by lym build c665f00d4ed88d4c1e45f7803ad092db8cdb02d9, which is newer than the running build 7164ad350492d701233f00b9a732641903dc1259, and this process may not render it; way forward: restart the run's driver on the current lym binary, and update that binary first if it is older than the board; plan directory /home/knatte/Code/loomyard-LYMHUB/area-seccomp-core/_lym/plan; state file /home/knatte/Code/loomyard-LYMHUB/area-seccomp-core/_lym/weaver/state.json; last report /home/knatte/Code/loomyard-LYMHUB/area-seccomp-core/_lym/weaver/reports/25-area-docs-a1.yaml; journal /home/knatte/Code/loomyard-LYMHUB/area-seccomp-core/_lym/weaver/journal.md; decision record /home/knatte/Code/loomyard-LYMHUB/area-seccomp-core/_lym/discussion/decision-record.md; way forward: fix what the stop names, then re-step the Weave row
```

producer: Weave
state: blocked
anomaly: escalation-to-human
history_entries: 24
trace_file: /home/knatte/Code/loomyard-LYMHUB/area-seccomp-core/.lym/logs/trace-20261203T194507Z-d9ec370ebf64982d-1896112.log

history:
- Motif / skipped / 2026-12-03T18:27:35Z
- Jacquard / done / 2026-12-03T18:27:35Z
- Preflight / done / 2026-12-03T18:27:38Z
- Record-Seed / done / 2026-12-03T18:27:40Z
- Ahead-Check / done / 2026-12-03T18:27:43Z
- Ahead-Await / done / 2026-12-03T18:27:45Z
- Drift-Baseline / skipped / 2026-12-03T18:27:48Z
- Parts-Write / skipped / 2026-12-03T18:27:48Z
- Parts-Plan-Write / skipped / 2026-12-03T18:27:48Z
- Plan-Write / done / 2026-12-03T19:01:36Z
- Plan-Bouncer / stuck / 2026-12-03T19:02:11Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-03T19:15:56Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-03T19:24:39Z / routed to Plan-Bouncer
- Plan-Bouncer / stuck / 2026-12-03T19:25:12Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-03T19:33:17Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-03T19:36:50Z / routed to Plan-Bouncer
- Plan-Bouncer / stuck / 2026-12-03T19:37:45Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-03T19:41:04Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-03T19:43:55Z / routed to Plan-Bouncer
- Plan-Bouncer / done / 2026-12-03T19:44:55Z
- Dependency-Await / done / 2026-12-03T19:45:06Z
- Drift-Await / skipped / 2026-12-03T19:45:09Z
- Drift-Expect / skipped / 2026-12-03T19:45:09Z
- Weave / stuck / 2026-12-04T09:35:10Z
