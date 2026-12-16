loom halted failed at Finalize

```
loop-exited: loop 5710038114deda6c ended without an envelope; its output is in /home/knatte/Code/loomyard-LYMHUB/account-ledger-lock-order/.lym/shed/account-ledger-lock-order/steps/loop.log; step Finalize was in flight under trace 9a6c933672718090; loop exit: lym shed: loop 5710038114deda6c received signal terminated and ends without an envelope | lym shed: loop 5710038114deda6c process 3183666 exited: signal: terminated; loop log: time=2026-12-16T13:58:54.837+01:00 level=WARN msg="shed: loop received a terminating signal and ends without an envelope" trace=1268a15bafbde99e loop_id=5710038114deda6c signal=terminated
status error: shedverbs: step Finalize interrupted (loop-exited); way forward: read loop.trace_copy and loop.stderr_path, apply the interrupted rule under loop.interrupt_policy, then re-run lym shed step account-ledger-lock-order --until-stop
```

producer: Finalize
state: failed
anomaly: interrupted-stop
history_entries: 15
trace_file: /home/knatte/Code/loomyard-LYMHUB/account-ledger-lock-order/.lym/logs/trace-20261216T123602Z-9a6c933672718090-3225457.log

history:
- Preflight / done / 2026-12-16T11:51:06Z
- Record-Write / done / 2026-12-16T11:51:09Z
- Drift-Baseline / skipped / 2026-12-16T11:51:11Z
- Drift-Await / skipped / 2026-12-16T11:51:14Z
- Drift-Expect / skipped / 2026-12-16T11:51:15Z
- Darn-Write / done / 2026-12-16T11:56:45Z
- Drift-Verify / skipped / 2026-12-16T11:56:48Z
- Code-Bouncer / stuck / 2026-12-16T11:57:16Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-16T12:00:32Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-16T12:00:47Z / routed to Code-Bouncer
- Code-Bouncer / stuck / 2026-12-16T12:30:55Z
- Code-Bouncer / done / 2026-12-16T12:34:46Z
- Drift-Recheck / skipped / 2026-12-16T12:34:48Z
- Describe / done / 2026-12-16T12:35:58Z
- PR-Review / done / 2026-12-16T12:36:01Z
