loom halted failed at Finalize

```
landingshed: Finalize: run the fix review session: seatengine: seat "fix-reviewer": parentdirective: stencilstore: stencil "parent-directive-parent" was written by lym build a35c0681caa8ac6dd610bb1434646834e2ff80ef, which is newer than the running build 84d4f84c1088ea850f4bdd9946ee649ddc6ccfa1, and this process may not render it; way forward: restart the run's driver on the current lym binary, and update that binary first if it is older than the board
```

producer: Finalize
state: failed
anomaly: build-skew
history_entries: 17
trace_file: /home/knatte/Code/loomyard-LYMHUB/area-claude-first-boot/.lym/logs/trace-20261206T185026Z-18e5662e4392e6c7-3441244.log

history:
- Preflight / done / 2026-12-06T18:09:37Z
- Record-Write / done / 2026-12-06T18:09:38Z
- Drift-Baseline / skipped / 2026-12-06T18:09:39Z
- Drift-Await / skipped / 2026-12-06T18:09:39Z
- Drift-Expect / skipped / 2026-12-06T18:09:40Z
- Darn-Write / done / 2026-12-06T18:26:23Z
- Drift-Verify / skipped / 2026-12-06T18:26:24Z
- Code-Bouncer / stuck / 2026-12-06T18:26:47Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-06T18:32:24Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-06T18:41:36Z / routed to Code-Bouncer
- Code-Bouncer / stuck / 2026-12-06T18:42:03Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-06T18:44:42Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-06T18:48:56Z / routed to Code-Bouncer
- Code-Bouncer / done / 2026-12-06T18:49:20Z
- Drift-Recheck / skipped / 2026-12-06T18:49:20Z
- Describe / done / 2026-12-06T18:50:24Z
- PR-Review / done / 2026-12-06T18:50:25Z
