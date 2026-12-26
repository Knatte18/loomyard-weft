```yaml
lens: fix-code-correctness
outcome: reported
```

Task: checking the fix's changed code for correctness.

**BLOCKING: the F6 fix does not work when the keep-offs are in place as the farm connects, which is the usual case.**

- **Changed text:** the case reorder in `listenerLeaser.Farm` (`internal/gatecli/farmleaser.go`), and `admitHub` returning `rowRefusals` when every row is kept off (`lymnet/farmserve/peers.go`).
- **Trace:** the hub has rows `go` and `python`, each kept off by its own entry, and then the farm connects.
  1. `beginProvision` calls `admitHub` and gets `AdmitRowKeptOff` with the `go` refusal.
  2. `provisionStartRefusal` (`lymnet/farmserve/provisionrule.go:27`) returns that refusal as the down cause, so the farm sends `ProvisionState{Down: <go refusal>}`.
  3. The listener's `recordProvision` stores it in `Farms[0].Down`.
  4. In `Farm()`, the case `ReleaseDown == "" && (BuildDown != "" || Down != "")` comes before both queue cases, so the new `RowRefusals[l.row]` case is never reached.
  5. Its cause is `record.DownReason(live)`, which returns `Down` (`lymnet/farmlisten/state.go:169`).
- **Result:** a Python run is still told the `go` cause, with `lym peer keep-off --remove go` as the way forward. This is exactly the F6 defect.
- **Scope of what does work:** the reorder helps only when the keep-offs were added after the farm was provisioned, so that `Down` is empty.
- **Server side too:** `queueLease` uses `c.down` ahead of `admitLease(request)`, so a lease that queues behind the provision would also get the `go` cause. `requestLease` checks the request's own row first, so a direct request gets the right one.
- **Possible fix:** in `Farm()`, check `RowRefusals[l.row]` ahead of the `Down` case as well. A row the operator keeps off is refused whatever else is down.
- **No test catches it:** none builds a farm record with both `Down` and `RowRefusals` set.

No other findings. I traced the F1, F2, F3, F4 and F5 code with its callers and found it sound. In particular, `DependencyArchive.Write` only reads files, so an expired dependency bound after F3 does not break sending the run's own archive.

Tool calls made:
1. One `grep` of `State.DownReason`, `DependencyArchive.Write` and `provisionStartRefusal`. My context held none of the three bodies.

No throwaway repository was created.
