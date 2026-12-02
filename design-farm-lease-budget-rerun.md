# A farm lease hosts the budget re-run of its own attempt

`farm-lease-budget-rerun` · Note · enhancement, gate

## Seen (2026-12-02)

`budget-package-check`'s D3 asked the farm route's budget re-run to hold its farm attempt's lease until the re-run ends and add no other slot holder.
The farm protocol carries one run per lease: `internal/gateslot/farmlease.go` ends a lease once its `Run` returns.
The run therefore landed option (a) of its Code-Review finding F1 on the parent's ruling:
after a farm attempt whose verdict stands, the budget re-run releases the lease and takes this machine's tier slots through `acquireSlot`.

## Idea

A farm lease hosts a follow-up run, so a farm attempt's budget re-run runs on the farm under the same lease, as D3 first asked.
This changes the farm protocol in `internal/farmwire`, `internal/farmserve` and `internal/farmlisten`, and `runFarm` then calls `checkBudget` before `release()` with a rerunner that runs the narrowed run through that lease.
