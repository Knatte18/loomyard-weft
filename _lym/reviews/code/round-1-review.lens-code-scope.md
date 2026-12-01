```yaml
lens: code-scope
outcome: reported
```

Lens: code-scope — per change, the decision it traces to; per decision, the changes that build it.

**Per change → decision**

- **C1** `internal/gateslot/chooser.go` + gateslot `doc.go` "Machine choice" (ChooseMachine, Placement, Choice, runHistory, slotQueue, pickMachine, movesTo) → the pure chooser; the median of the last 20 verdict records by tier and gate key with fallbacks; the local queue from free slots, holder starts and tickets; the farm figure with hold; the farm on a tie; the 10 % margin.
- **C2** `internal/gateslot/priority.go` + `pool.go` `queueTicket(waiterOf(...))` (Waiter, the `.yaml` description, heldTickets, Waiters, stale removal of any rank) + doc.go ticket lines → every waiter, PriorityOther included, holding a ticket gaining tier and gate key; rank-0 outranks nobody; only held tickets counted; unheld ticket of any rank removed past the stale age.
- **C3** `Holder.GateKey` in `pool.go`, set in `tierHolder` (`run.go`) → "Holder gaining the gate key".
- **C4** `farmwire.QueueReport.Hold` + its tag row in `pairing_test.go` → "the farm's figure from its queue report with trim and update holds". No farm server sets it; my grep of `internal/farmserve` and `internal/farmlisten` found no trim or self-update code yet, so the entry's goal can only ask for the reading side.
- **C5** `internal/gatecli/farmchoice.go` (placeTier, weighMachines, startWait, endWait, moveLine), `farmroute.go` `Machine()`→`Farm()` and `acquireFarm` removal, `run.go` `runGreenAware` placement → the estimate before acquiring and once a second while waiting; the margin with the left request cancelled; a started run never moving; D15's Bound (no farm candidate acquires locally).
- **C6** `ExpectedSeconds: wholeSeconds(choice.FarmRunTime)` in the lease request → the farm figure ("the expected run time its caller sent"); forced by C4/C5.
- **C7** `detachfront.go` `longWait`/`callHost` + new `TestLongWait` rows/helpers + gatecli doc lines → the detached front's wait cap counting a call toward a host only when every verdict tier ran there, no-verdict attempts left out, the longer host median.
- **C8** `heldSlots`, the `runWithSlots(..., held, ...)` parameter, the `runInSlots` extraction, the `tierSite`/`tierHolder` helpers, the `copies_test.go` nil argument → forced by C5 (a local grant won in the wait loop must run through the same path).
- **C9** gatecli `doc.go` farm-route paragraph → doc forced by C5.
- **C10** `cmd/lym/daemonwakeups_test.go` adding `farmchoice.go` + `pattern/PATTERN-daemon-wakeups.md` entry → forced by C5's new ticker (the record's constraint and the pattern require it).
- **C11** tests: `chooser_test.go`, `TestWaiters_DescribeEveryWaiterWhoseTicketIsHeld`, the extended stale-ticket test, the `heldTickets`→`heldTicketCounts` test-helper rename (avoids a collision with the new production `heldTickets`), the `TestFarmStatusShowsHostsAndDownReason` fixture (one slot held by a long tier0 run so the call waits on the farm under the chooser) → forced.

No change traces to nothing.

**Per decision → changes**

- Pure chooser in internal/gateslot → C1.
- Median of last 20 verdict records by tier+key, with fallbacks → C1.
- Local queue from free slots, holder starts and tickets → C1, C2.
- Every waiter incl. PriorityOther holds a ticket with tier and gate key → C2.
- Rank-0 ticket outranks nobody → C2.
- Only held tickets counted; unheld any-rank removed past stale age → C2.
- Holder gains the gate key → C3.
- Farm figure from queue report with trim and update holds → C1, C4, C6.
- Estimate before acquiring and once a second while waiting → C5.
- Farm on a tie → C1.
- 10 % move margin with the left request cancelled → C1, C5.
- A started run never moves → C5.
- Detached front's cap per host, longer median → C7.
- Delivers/Exports (ChooseMachine) → C1, C5.
- Added after Discussion "Septim recordings for D9, D11 and the stand-ins" → settles other decisions' stand-ins; asks nothing of D15's goal; no change needed, none is a gap.
- Added after Discussion "Septim runs Ubuntu 26.04" → farm setup; not D15's goal; no change needed, none is a gap.

**Findings**

None.

Tool calls:
1. Grep of `internal/farmserve` and `internal/farmlisten` for trim/self-update code — my context did not show whether a farm-side trim or update exists that should populate `QueueReport.Hold`.
