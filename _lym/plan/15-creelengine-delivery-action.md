# Card 15 — creelengine-delivery-action

**Create:**
- `plan:internal/creelengine#deliveryStep` -> `type deliveryStep int`
- `plan:internal/creelengine#deliveryAction` -> `func deliveryAction(snap deliverySnapshot, creelHooks bool) (step deliveryStep, inject QueuedInject, notice Message)`
- `plan:internal/creelengine#TestDeliveryAction` -> `func TestDeliveryAction(t *testing.T)`

**Edit:**
- `internal/creelengine#worker.probe`

**Uses:**
- `internal/creelengine#deliverySnapshot`
- `internal/creelengine/doc.go`

**Intent:** Move the delivery action per strand, decided inside `worker.probe` over the snapshot `Store.snapshot` builds (`internal/creelengine/deliver.go`), into the pure `deliveryAction`, per D1 to D3.
The rule, unchanged: the first queued inject with no live hold, or from the hold's owner, is typed; else a hook strand's waiter is woken; else the oldest notice is typed; else the reminder runs.
`deliveryStep` names those four steps.
`probe` keeps every read, lock and liveness check before it, then calls `deliveryAction` and dispatches to `typeInject`, `wakeHookStrand`, `typeNotice` or `remind`, so it reads and acts in the same order (D2).
The wait loop stays in `deliver.go`, which `cmd/lym/daemonwakeups_test.go`'s `unboundedWaitFiles` lists, and no file joins that list.

`TestDeliveryAction` is a tier0 table test in an internal test file of `internal/creelengine` with literal snapshots.
Rows: an inject with no hold; an inject from another sender under a hold skipped for the owner's; every inject held back, so a hook strand is woken; a pane-mail strand with a notice; one with only unread mail, reminded; an empty snapshot, reminded.
It adds about 0.1 seconds to one tier0 run.
It holds the decision the loop-driven cases of `TestScheduler_HookWake` and `TestScheduler_Injects` reach through the scheduler; card 18 cuts those to the cases the table does not hold.

**ImpactSummary:** One unexported worker method calls a new pure rule in the same file; the scheduler's loop, waits and exported API stay as they are.
