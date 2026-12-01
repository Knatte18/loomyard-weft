loom halted failed at Finalize

```
landingshed: Finalize: run the fixer session: seatengine: seat "fixer": editdirective: stencilstore: stencil "engine/claude/edit-directive" was written by lym build df850992324ba0a91e4266cafa0675550e8f13b7, which is newer than the running build ae8ad96600064f94a1925095726eede770fafab9, and this process may not render it; way forward: restart the run's driver on the current lym binary, and update that binary first if it is older than the board
```

producer: Finalize
state: failed
anomaly: build-skew
history_entries: 21
trace_file: /home/knatte/Code/loomyard-LYMHUB/area-creel-identity/.lym/logs/trace-20261201T174948Z-243566c05167b2fa-1253886.log

history:
- Preflight / done / 2026-12-01T12:12:18Z
- Record-Write / done / 2026-12-01T12:12:18Z
- Drift-Baseline / skipped / 2026-12-01T12:12:19Z
- Drift-Await / skipped / 2026-12-01T12:12:19Z
- Drift-Expect / skipped / 2026-12-01T12:12:19Z
- Darn-Write / done / 2026-12-01T15:15:20Z
- Drift-Verify / skipped / 2026-12-01T15:15:21Z
- Code-Bouncer / stuck / 2026-12-01T15:15:50Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-01T16:22:35Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-01T16:56:58Z / routed to Code-Bouncer
- Code-Bouncer / stuck / 2026-12-01T16:57:36Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-01T17:03:01Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-01T17:09:31Z / routed to Code-Bouncer
- Code-Bouncer / awaiting / 2026-12-01T17:10:35Z
- Code-Bouncer / stuck / 2026-12-01T17:12:48Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-01T17:17:40Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-01T17:47:10Z / routed to Code-Bouncer
- Code-Bouncer / done / 2026-12-01T17:48:09Z
- Drift-Recheck / skipped / 2026-12-01T17:48:10Z
- Describe / done / 2026-12-01T17:49:46Z
- PR-Review / done / 2026-12-01T17:49:48Z
