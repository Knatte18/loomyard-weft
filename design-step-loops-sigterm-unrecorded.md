# Step loops of separate runs terminated by SIGTERM at the same instant, sender unrecorded

`step-loops-sigterm-unrecorded` · Task · bug, shed · draft

Depends on: [`step-loop-idle-stalled-unbounded`](design-step-loop-idle-stalled-unbounded.md)

Imported from [issue #477](https://github.com/Knatte18/loomyard/issues/477).

## What happened

The step loops of two unrelated runs, in two worktrees, received SIGTERM one millisecond apart, and both runs halted `failed` with anomaly `interrupted-stop`.

```
lym shed: loop 5710038114deda6c received signal terminated and ends without an envelope
time=2026-12-16T13:58:54.837+01:00 level=WARN msg="shed: loop received a terminating signal and ends without an envelope" loop_id=5710038114deda6c signal=terminated
```

```
lym shed: loop 3d25d5288f2b3b63 received signal terminated and ends without an envelope
time=2026-12-16T13:58:54.838+01:00 level=WARN msg="shed: loop received a terminating signal and ends without an envelope" loop_id=3d25d5288f2b3b63 signal=terminated
```

One loop was running `Finalize`; the other had `Drift-Await` in flight with the status file reading `Weave`.

## Why it is abnormal

Something ended several runs' loops at once, and neither the halt reason nor the quoted loop log names the sender or the cause.
The notes do not show whether lym, the operator or the host sent the signal.

## What to do

- Find what signals step loops across worktrees at once (hub or driver restart, update, memory cap, a test reaching live processes).
- Record the cause where lym itself stops a loop, so the halt names it and a deliberate stop is not reported as a failure.

Provenance: account-ledger-lock-order/loom-halt-2.md, peer-ssh-entry-link/loom-halt.md
