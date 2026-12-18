loom halted failed at Finalize

```
landingshed: Finalize: read the tips of parent branch "main": fabricengine: read tips of "main": gitrepo: fetch in /home/knatte/Code/loomyard-LYMHUB/farm-release-swa-followup-73d2f5: git exited 128 (run `git -C /home/knatte/Code/loomyard-LYMHUB/farm-release-swa-followup-73d2f5 fetch` for git's own diagnosis); the fetch failed in transit
```

producer: Finalize
state: failed
anomaly: producer-hard-failure
history_entries: 15
trace_file: /home/knatte/Code/loomyard-LYMHUB/farm-release-swa-followup-73d2f5/.lym/logs/trace-20261218T200820Z-2d4474880d90b81f-3137707.log

history:
- Preflight / done / 2026-12-18T19:31:30Z
- Record-Write / done / 2026-12-18T19:31:33Z
- Drift-Baseline / skipped / 2026-12-18T19:31:35Z
- Drift-Await / skipped / 2026-12-18T19:31:37Z
- Drift-Expect / skipped / 2026-12-18T19:31:41Z
- Darn-Write / done / 2026-12-18T19:47:33Z
- Drift-Verify / skipped / 2026-12-18T19:47:48Z
- Code-Bouncer / stuck / 2026-12-18T19:48:44Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-18T19:54:15Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-18T20:05:07Z / routed to Code-Bouncer
- Code-Bouncer / awaiting / 2026-12-18T20:05:54Z
- Code-Bouncer / done / 2026-12-18T20:06:53Z
- Drift-Recheck / skipped / 2026-12-18T20:06:58Z
- Describe / done / 2026-12-18T20:08:14Z
- PR-Review / done / 2026-12-18T20:08:17Z
