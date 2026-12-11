loom halted blocked at Finalize

```
landing stop: the fixer spent every attempt of Finalize and the landing gate still fails; log: /home/knatte/Code/loomyard-LYMHUB/gitexec-hardening/.lym/verify/verify-13.log; fixer commits: cf7a1686472621def02b7d211cf518f38bb70ea3..c4b36aceed5d4bccf77d5299d86aa9037638b239; way forward: fix the failure on the task branch, then `lym loom resume`
```

producer: Finalize
state: blocked
anomaly: escalation-to-human
history_entries: 19
trace_file: /home/knatte/Code/loomyard-LYMHUB/gitexec-hardening/.lym/logs/trace-20261211T064328Z-cdfe2814ed104622-2566178.log

history:
- Preflight / done / 2026-12-10T19:28:31Z
- Record-Write / done / 2026-12-10T19:28:32Z
- Drift-Baseline / skipped / 2026-12-10T19:28:32Z
- Drift-Await / skipped / 2026-12-10T19:28:32Z
- Drift-Expect / skipped / 2026-12-10T19:28:32Z
- Darn-Write / done / 2026-12-10T19:46:55Z
- Drift-Verify / skipped / 2026-12-10T19:46:56Z
- Code-Bouncer / stuck / 2026-12-10T19:47:46Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-10T19:57:21Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-10T20:04:37Z / routed to Code-Bouncer
- Code-Bouncer / awaiting / 2026-12-10T20:05:27Z
- Code-Bouncer / stuck / 2026-12-10T20:06:15Z / routed to Code-Burler-Review
- Code-Burler-Review / stuck / 2026-12-10T20:09:24Z / routed to Code-Burler-Fix
- Code-Burler-Fix / stuck / 2026-12-10T20:11:53Z / routed to Code-Bouncer
- Code-Bouncer / done / 2026-12-10T20:12:17Z
- Drift-Recheck / skipped / 2026-12-10T20:12:18Z
- Describe / done / 2026-12-10T20:13:53Z
- PR-Review / done / 2026-12-10T20:13:54Z
- Finalize / stuck / 2026-12-11T06:41:22Z
