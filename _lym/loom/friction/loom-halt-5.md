loom halted blocked at Finalize

```
halted while waiting for the parent lock on "main" held by scoper-none-silent-nested-module, as "lym loom pause --after Finalize" asked; way forward: run "lym loom goto --to Finalize", then "lym loom resume"
```

producer: Finalize
state: blocked
anomaly: escalation-to-human
history_entries: 21
trace_file: /home/knatte/Code/loomyard-LYMHUB/hubforge-batten-beam-board-fab/.lym/logs/trace-20261218T153735Z-1a32436707aec4d3-119607.log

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
- Finalize / stuck / 2026-12-18T15:28:17Z / repeats 1, last at 2026-12-18T15:36:01Z
- Finalize / goto / 2026-12-18T15:36:34Z
- Finalize / stuck / 2026-12-18T15:36:41Z
- Finalize / goto / 2026-12-18T15:37:05Z
- Finalize / stuck / 2026-12-18T15:37:15Z
- Finalize / goto / 2026-12-18T15:37:34Z
- Finalize / stuck / 2026-12-18T15:37:42Z
