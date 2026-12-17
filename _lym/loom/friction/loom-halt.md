loom halted blocked at Weave

```
batch 14-live-farm-tests stopped: weaver: batch prompt edit directive: editdirective: stencilstore: stencil "engine/claude/edit-directive" was written by lym build 28a7f514a37af0e384524146f780501a5cc21e29, which is newer than the running build ce423aa8ff9a56197efb05e274f770c813661e58, and this process may not render it; way forward: restart the run's driver on the current lym binary, and update that binary first if it is older than the board; plan directory /home/knatte/Code/loomyard-LYMHUB/lymnet-farm-layer/_lym/plan; state file /home/knatte/Code/loomyard-LYMHUB/lymnet-farm-layer/_lym/weaver/state.json; last report /home/knatte/Code/loomyard-LYMHUB/lymnet-farm-layer/_lym/weaver/reports/14-live-farm-tests-a1.yaml; journal /home/knatte/Code/loomyard-LYMHUB/lymnet-farm-layer/_lym/weaver/journal.md; decision record /home/knatte/Code/loomyard-LYMHUB/lymnet-farm-layer/_lym/discussion/decision-record.md; way forward: fix what the stop names, then re-step the Weave row
```

producer: Weave
state: blocked
anomaly: escalation-to-human
history_entries: 19
trace_file: /home/knatte/Code/loomyard-LYMHUB/lymnet-farm-layer/.lym/logs/trace-20261217T112344Z-22295802fad7764d-517333.log

history:
- Preflight / done / 2026-12-17T10:24:19Z
- Record-Seed / done / 2026-12-17T10:24:21Z
- Ahead-Check / done / 2026-12-17T10:24:25Z
- Ahead-Await / done / 2026-12-17T10:24:29Z
- Drift-Baseline / skipped / 2026-12-17T10:24:32Z
- Parts-Write / skipped / 2026-12-17T10:24:33Z
- Parts-Plan-Write / skipped / 2026-12-17T10:24:34Z
- Plan-Write / done / 2026-12-17T10:59:58Z
- Plan-Bouncer / stuck / 2026-12-17T11:00:44Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-17T11:07:40Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-17T11:11:36Z / routed to Plan-Bouncer
- Plan-Bouncer / stuck / 2026-12-17T11:12:08Z / routed to Plan-Burler-Review
- Plan-Burler-Review / stuck / 2026-12-17T11:20:09Z / routed to Plan-Burler-Fix
- Plan-Burler-Fix / stuck / 2026-12-17T11:22:18Z / routed to Plan-Bouncer
- Plan-Bouncer / done / 2026-12-17T11:23:31Z
- Dependency-Await / done / 2026-12-17T11:23:43Z
- Drift-Await / skipped / 2026-12-17T11:23:44Z
- Drift-Expect / skipped / 2026-12-17T11:23:45Z
- Weave / stuck / 2026-12-17T13:04:21Z
