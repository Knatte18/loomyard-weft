# Card 14 — creelengine-delivery-action

**Create:**
- `plan:internal/creelengine#deliveryStep` -> `type deliveryStep int`
- `plan:internal/creelengine#deliveryAction` -> `func deliveryAction(snap deliverySnapshot, creelHooks bool) (step deliveryStep, inject QueuedInject, notice Message)`
- `plan:internal/creelengine#hookWakeFacts` -> `type hookWakeFacts struct`
- `plan:internal/creelengine#hookWakeStep` -> `type hookWakeStep int`
- `plan:internal/creelengine#judgeHookWake` -> `func judgeHookWake(facts hookWakeFacts) (next hookWakeStep, answered bool)`
- `plan:internal/creelengine#TestDeliveryAction` -> `func TestDeliveryAction(t *testing.T)`

**Edit:**
- `internal/creelengine#worker.probe`
- `internal/creelengine#worker.wakeHookStrand`

**Uses:**
- `internal/creelengine#deliverySnapshot`
- `internal/creelengine/doc.go`

**After:**
- `1-boardengine-hold-judgement`

**Intent:** Move the delivery action per strand, decided inside the `worker` methods of `internal/creelengine/deliver.go`, into two pure functions, per D1 to D3.

`deliveryAction` is `worker.probe`'s dispatch over the snapshot `Store.snapshot` builds.
The rule, unchanged: the first queued inject with no live hold, or from the hold's owner, is typed; else a hook strand's waiter is woken; else the oldest notice is typed; else the reminder runs.
`deliveryStep` names those four steps.
`probe` keeps every read, lock and liveness check before it, then calls `deliveryAction` and dispatches to `typeInject`, `wakeHookStrand`, `typeNotice` or `remind`, so it reads and acts in the same order (D2).

`judgeHookWake` is `worker.wakeHookStrand`'s ring, bell or nothing decision.
`hookWakeFacts` holds the claimable ids, the wake mark and the waiter flag that `Store.hookWakeState` returns, the time now, the idleness reading once made, and the last waiter end once read.
`hookWakeStep` names nothing, read the idleness, read the last waiter end, ring and bell, and `answered` says the standing ring is to be marked answered.
The rule, unchanged: an empty set does nothing; a set already belled and not ringable does nothing, with no idleness read; a probe reading a turn in progress after a ring marks it answered;
a ringable set rings when no turn is in progress and, after a ring, a turn ended since or the pane decided; a belled set does nothing more;
within `ringAnswerWindow` of a ring that is unanswered or woke a turn with no end since, no bell; with no ring unanswered, no bell while a waiter is live or within `bellGrace` of the last waiter's end; else the bell.
`wakeHookStrand` keeps its signature and becomes the read loop: it calls the judge, marks the ring answered when told to and records that in the facts, makes the read the step names and calls the judge again,
so `Delivery.Idle` and `Store.lastHookWaiterEnd` are read only when the rule asks, in today's order (D2), and an `Idle` error still ends the probe with no action.
`ringHook` and `typeBell` stay as they are.

The wait loop stays in `deliver.go`, which `cmd/lym/daemonwakeups_test.go`'s `unboundedWaitFiles` lists, and no file joins that list.

`TestDeliveryAction` is a tier0 table test in the new internal test file `internal/creelengine/deliveryaction_test.go`, with two sub-tables of literal facts.
Dispatch rows: an inject with no hold; an inject from another sender under a hold skipped for the owner's; every inject held back, so a hook strand is woken; a pane-mail strand with a notice; one with only unread mail, reminded; an empty snapshot, reminded.
Wake rows: an empty set; a ringable set on a strand with no turn rings; a new post after a ring rings again; the same set is not re-rung; a turn in progress rings nothing; a turn read after a ring marks it answered;
an answered ring draws no bell while its waiter is live; no bell within `ringAnswerWindow`; an unanswered ring past the window bells at once; no bell while a waiter is live or within `bellGrace`; the bell after the grace; a belled set does nothing.
It adds about 0.1 seconds to one tier0 run.
It holds the dispatch, ring and bell decisions the loop-driven cases of `TestScheduler_HookWake` and `TestScheduler_Injects` reach through the scheduler.
It holds nothing of `ringHook`'s claim and pause read, so the cases that turn on those stay.

**ImpactSummary:** Two unexported worker methods call new pure rules in the same file; the scheduler's loop, waits and exported API stay as they are.
