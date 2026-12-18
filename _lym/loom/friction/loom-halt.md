loom halted blocked at Weave

```
batch 09-start-engine stopped: weaver: batch prompt edit directive: editdirective: stencilstore: stencil "engine/claude/edit-directive" was written by lym build 47abf96d228305f5459b16602b6a8fa83878b4c5, which is newer than the running build 46dab74f33b19ec579e7854b9dbb84636de3f547, and this process may not render it; way forward: restart the run's driver on the current lym binary, and update that binary first if it is older than the board; plan directory /home/knatte/Code/loomyard-LYMHUB/peer-start-root-steps/_lym/plan; state file /home/knatte/Code/loomyard-LYMHUB/peer-start-root-steps/_lym/weaver/state.json; last report /home/knatte/Code/loomyard-LYMHUB/peer-start-root-steps/_lym/weaver/reports/09-start-engine-a1.yaml; journal /home/knatte/Code/loomyard-LYMHUB/peer-start-root-steps/_lym/weaver/journal.md; decision record /home/knatte/Code/loomyard-LYMHUB/peer-start-root-steps/_lym/discussion/decision-record.md; way forward: fix what the stop names, then re-step the Weave row
```

producer: Weave
state: blocked
anomaly: escalation-to-human
history_entries: 19
trace_file: /home/knatte/Code/loomyard-LYMHUB/peer-start-root-steps/.lym/logs/trace-20261218T122620Z-42c6968766942678-1008772.log

history:
- Preflight / done / 2026-12-18T11:35:58Z
- Record-Seed / done / 2026-12-18T11:36:05Z
- Ahead-Check / done / 2026-12-18T11:36:10Z
- Ahead-Await / done / 2026-12-18T11:36:16Z
- Drift-Baseline / skipped / 2026-12-18T11:36:25Z
- Parts-Write / skipped / 2026-12-18T11:36:35Z
- Parts-Plan-Write / skipped / 2026-12-18T11:36:42Z
- Plan-Write / done / 2026-12-18T12:05:08Z
- Plan-Bouncer / stuck / 2026-12-18T12:05:39Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-18T12:13:42Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-18T12:20:24Z / routed to Plan-Bouncer
- Plan-Bouncer / stuck / 2026-12-18T12:21:04Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-18T12:25:46Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-18T12:25:55Z / routed to Plan-Bouncer
- Plan-Bouncer / done / 2026-12-18T12:26:12Z
- Dependency-Await / done / 2026-12-18T12:26:19Z
- Drift-Await / skipped / 2026-12-18T12:26:21Z
- Drift-Expect / skipped / 2026-12-18T12:26:22Z
- Weave / stuck / 2026-12-18T13:23:52Z
