loom halted failed at Finalize

```
landingshed: Finalize: run the fix review session: seatengine: seat "fix-reviewer": editdirective: stencilstore: stencil "engine/claude/edit-directive" was written by lym build 1ab8c53b598e417c3b30b754c17cfbdeb84a182d, which is newer than the running build 5bb4178ecb56363608cdcd13b70630c05313dcf3, and this process may not render it; way forward: restart the run's driver on the current lym binary, and update that binary first if it is older than the board
```

producer: Finalize
state: failed
anomaly: build-skew
history_entries: 14
trace_file: /home/knatte/Code/loomyard-LYMHUB/board-raddle-wai-followup-38217f/.lym/logs/trace-20261211T155529Z-ee181361d1cb3a5c-1239661.log

history:
- Preflight / done / 2026-12-11T15:35:17Z
- Record-Write / done / 2026-12-11T15:35:18Z
- Drift-Baseline / skipped / 2026-12-11T15:35:20Z
- Drift-Await / skipped / 2026-12-11T15:35:20Z
- Drift-Expect / skipped / 2026-12-11T15:35:20Z
- Darn-Write / done / 2026-12-11T15:41:27Z
- Drift-Verify / skipped / 2026-12-11T15:41:28Z
- Code-Bouncer / stuck / 2026-12-11T15:42:03Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-11T15:45:10Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-11T15:53:59Z / routed to Code-Bouncer
- Code-Bouncer / done / 2026-12-11T15:54:19Z
- Drift-Recheck / skipped / 2026-12-11T15:54:19Z
- Describe / done / 2026-12-11T15:55:28Z
- PR-Review / done / 2026-12-11T15:55:29Z
