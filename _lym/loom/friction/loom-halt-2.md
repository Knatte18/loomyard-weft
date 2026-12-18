loom halted failed at Finalize

```
landingshed: Finalize: read the tips of parent branch "main": fabricengine: read tips of "main": gitrepo: fetch in /home/knatte/Code/loomyard-LYMHUB/gate-place-ignores-host-load: git exited 128 (run `git -C /home/knatte/Code/loomyard-LYMHUB/gate-place-ignores-host-load fetch` for git's own diagnosis); the fetch failed in transit
```

producer: Finalize
state: failed
anomaly: producer-hard-failure
history_entries: 15
trace_file: /home/knatte/Code/loomyard-LYMHUB/gate-place-ignores-host-load/.lym/logs/trace-20261218T200804Z-84cec62f571312e4-3120068.log

history:
- Preflight / done / 2026-12-18T19:19:44Z
- Record-Write / done / 2026-12-18T19:19:49Z
- Drift-Baseline / skipped / 2026-12-18T19:19:55Z
- Drift-Await / skipped / 2026-12-18T19:19:59Z
- Drift-Expect / skipped / 2026-12-18T19:20:03Z
- Darn-Write / done / 2026-12-18T19:37:29Z
- Drift-Verify / skipped / 2026-12-18T19:37:33Z
- Code-Bouncer / stuck / 2026-12-18T19:38:05Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-18T19:43:18Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-18T19:56:19Z / routed to Code-Bouncer
- Code-Bouncer / done / 2026-12-18T19:56:39Z
- Drift-Recheck / skipped / 2026-12-18T19:56:45Z
- Describe / done / 2026-12-18T19:58:00Z
- PR-Review / done / 2026-12-18T19:58:06Z
- Finalize / stuck / 2026-12-18T20:07:59Z
