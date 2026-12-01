# gateslot: queue each tier run where it is expected to finish first

A tier run now waits for its slots on the machine expected to finish it first, this machine's pool or the farm's, and moves when the other machine gets ahead.

## What changes

`internal/gateslot` gains `ChooseMachine`, a pure function over a `Placement`.
It returns a `Choice` holding the machine to wait on, both expected finishes and the run time to send with a farm lease request.

- **Expected finish** is the expected wait plus the expected run time on that machine.
- **Expected run time** on a host is the median `WallSec` of the host's latest 20 records of the same tier and gate key that ran to a verdict.
  Build steps, carried tiers, abandoned runs, no-verdict runs and runs with no command do not count.
  With fewer than 3 such records it takes the host's records of the tier under every gate key, then the other host's figure.
  With no record on either host the two are taken as equal.
- **Local wait** is simulated from the free slots, each holder's start plus the median for its tier and gate key, and the waiters of equal or higher priority.
- **Farm wait** is simulated from the farm's queue report: each holder's start plus the run time its caller sent, and each queued request ahead.
  A hold for a trim or an update, now carried in `farmwire.QueueReport.Hold`, keeps every slot until the last active run's expected end.
- **Choice**: the farm wins a tie.
  A run that already waits moves only when the other machine's finish is earlier by at least 10 % of its own.
  A run with no farm candidate waits locally as before.

`internal/gatecli` (`farmchoice.go`, `run.go`, `farmroute.go`) weighs the two machines before the run waits and once a second while it waits.
On a move it cancels the request it leaves and prints a line saying so.
A grant that arrives while the move happens is kept.
A run that has started never moves.

### Queue tickets in `internal/gateslot`

- Every waiter now holds a queue ticket, `PriorityOther` included; before, it got none.
  A rank-0 ticket outranks nobody, since a waiter is outranked only by a ticket of a rank above its own.
- A description file (`.yaml`) beside each ticket holds the waiter's priority, tier, gate key, slots, pid and start.
  `Pool.Waiters` reads the descriptions of the tickets whose lock a live waiter holds; a held ticket whose description is not yet written is left out.
- An unheld ticket of any rank is removed with its description once it is older than the stale-ticket age, so a crashed waiter counts as ahead of nobody.
- Taking a new ticket's lock is retried for an instant, because a probe of the queue may hold the new file first; a ticket whose lock stays held is removed.
- `Holder` gains `GateKey`, so each local holder's expected run time is the median of its own tier and gate key.

### Detached front's wait cap

`longWait` in `internal/gatecli/detachfront.go` weighs whole calls by call id.
A call now counts toward a host's figure only when every tier it ran to a verdict ran on that host, with its no-verdict attempts left out.
A record naming no host reads as this machine's.
The cap takes the longer of the two hosts' medians.

### Other

- `QueueReport` gains the optional `hold` field; it is omitted while the farm holds nothing, so an older reader is unaffected.
- `PATTERN-daemon-wakeups` and the `gatecli` and `gateslot` package docs describe the once-a-second weighing and the tickets.

## Design decisions

- The chooser is one pure function with no I/O, so a table test pins it; the callers gather records, the pool's waiters and the farm's report.
- The 10 % margin, the 20-record median and the 3-record floor are first values, unmeasured on a two-machine queue.
- Wait records hold no priority and live per worktree, while the tickets already order the hub's waiters, so the local queue is read from tickets, not from records.
- Keying the median by gate key keeps narrow card runs from making whole-tree runs look slow.

## To check by hand

- Latest-20 window: the `OnlyTheLatestTwentyRunsCount` row in `internal/gateslot/chooser_test.go` has not been seen to fail against a broken cap.
- Move while waiting: only the move from the farm to this machine has a test (`TestFarmWaitMovesToThisMachineWhenItsSlotFrees`).
  The move from this machine to the farm, and the move when the farm goes down mid-wait, have none (`internal/gatecli/farmchoice.go`).
- No run against a real farm and a busy local pool was made, so the 10 % margin has not been seen to stop flapping.

## Merge danger

**Door:** two-way
**Blast radius:** gate
