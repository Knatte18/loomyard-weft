```yaml
lens: fix-claims
outcome: reported
```

Task: check the claims this fix added or rewrote, against the code and the sources it cites (fix-claims lens).

- **LOW.** Changed text: D8 says "refuses the peer when the pidfd polls readable, which it does once the sender has exited, reaped or not (Constraints)". The new Constraint does not back the "reaped" half.
  - It says only that the pidfd "polls readable (`EPOLLIN`) once the last thread … exits and the process becomes a zombie, and gives `EPOLLHUP` once it is reaped".
  - pidfd_open(2) on Neve, as quoted in context, documents `EPOLLHUP`, not `EPOLLIN`, after the reap.
  - The kernel's `pidfd_poll` does report `EPOLLIN` together with `EPOLLHUP` once the task is gone. I recall this and did not read it here.
  - So a daemon built to the cited text could test `POLLIN` alone and depend on behaviour nothing cited states. The fix is to have D8 refuse on `POLLIN` or `POLLHUP`, or to have the Constraint state that a reaped pidfd also polls readable, marked unverified.

No other claim fails. The checks that passed:
- The launcher and server environment sentences in D3 are design statements and consistent with the watchdog and launcher spawn path.
- The same-domain `/proc/&lt;pid&gt;/environ` premise and the ` (deleted)` suffix stay marked as unverified, the suffix in the Constraints.
- pidfd readable at zombie for a pidfd without `PIDFD_THREAD`: pidfd_open(2) on Neve, lines 105-120 of the man output in context.
- A cgroup holding only zombies is removable: cgroups(7) on Neve, line 308.
- "Polling sends no signal" holds.
- In the `lym area stop` order, "ends only what those verbs left, and the supervisor with its host-side children" agrees with D9's `kill-scope` and with the D17 addition.

Further tool calls made: none.
