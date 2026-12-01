# gate test: queue each tier run where it is expected to finish first

Until now a tier run that could go to the farm always queued there, even while this machine's slots were free and the farm was busy.
With this change the run waits on the machine expected to finish it first, and it moves when the other machine gets 10 % ahead.

## What changes

- **The chooser.** `gateslot.ChooseMachine` is one pure function.
  For each machine it adds the expected wait to the expected run time, and picks the earlier finish, the farm on a tie.
  A run that already waits moves only when the other machine's finish is earlier by at least a tenth of its own.
  With no farm candidate it answers this machine.
- **Expected run time.** The median `wall_seconds` of the host's latest 20 runs of the same tier and gate key that reached a verdict.
  Build steps, carried tiers, abandoned runs, `no-verdict` attempts and runs with no command are left out.
  With fewer than 3 such runs it takes the host's latest 20 runs of the tier under every gate key,
  then the other host's figure; with no run on either host the two count as equal.
- **Expected wait.** A simulation of each machine's queue.
  Locally each held slot frees at its holder's start plus the run time of its own tier and gate key;
  then every waiter of the run's priority or above takes its slots in turn.
  On the farm the queue report gives each holder's start and the run time its caller sent,
  and queued requests of the run's priority or above wait ahead.
  A farm hold for a trim or an update keeps every slot until the last holder's expected end.
- **Queue tickets.** Every waiter now holds a queue ticket, `PriorityOther` included.
  Beside each `.lock` ticket a `.yaml` file describes the waiter: priority, tier, gate key, slot count, pid and start.
  `Pool.Waiters` lists the waiters whose ticket is held.
  An unheld ticket of any rank is now removed with its description once it is a minute old;
  before, only tickets ranked above the prober were.
  A rank-0 ticket still outranks nobody.
- **Holder records** carry the call's `gate_key`, so a holder's expected run time is that of its own tier and key.
- **The wait loop** (`internal/gatecli/farmchoice.go`).
  The run reads its run records once.
  It weighs the two machines before it waits and once a second while it waits,
  reading the pool's holders and tickets and the farm's last queue report from the listener's state.
  A move cancels the request it leaves and prints one line naming both expected finishes.
  A grant that arrives while the left request is being cancelled is kept, and a run that holds its slots never moves.
  The wait record and the `slots` phase name the machine the run waits on at that moment.
  A farm lease request now sends `expected_seconds`, the run time expected on the farm.
- **The detached front's long cap.** `longWait` now weighs each host apart.
  A call counts toward a host only when every tier record it has with a verdict names that host,
  its `no-verdict` attempts left out; the longer of the hosts' medians decides.
- **Wire.** `farmwire.QueueReport` gains `hold`, the trim or update the farm holds new runs back for.

## Design decisions

- **The farm server sends no hold yet.**
  The trim and the self-update that take a hold come later, so the field stays empty and the chooser's hold branch is idle until then.
  The field and the chooser's reading of it are in place so those changes only set it.
- **Tickets of equal priority count as ahead whatever their arrival.**
  The pool polls and gives no FIFO order among waiters of one priority, so arrival order says nothing about who gets the next slot.
- **A holder that is no tier run frees now.**
  The non-tier holders (a card's verify run, a drift command and the like) keep no run records to estimate from.
- **The run's own entries never count ahead of it:** its own tickets by pid, and its own farm request by worktree and tier.
- **When the pool cannot be read**, a run that has not started waiting goes to the farm, as every eligible run did before;
  a run already waiting stays where it is.
  When the farm stops answering while the run waits, the farm is no candidate and the run moves to this machine.
- **The records are read once per tier run**, not each second, since two weeks of records can be thousands of files.
- `runWithSlots` takes an optional lease already held, so a run that won its local slots in the wait loop runs through the same path as one that acquired them there.
- The once-a-second weighing is declared among the unbounded waits in `PATTERN-daemon-wakeups` and its guard's file list.
  It spawns nothing, so it does not back off.

## What the tests cover

- `TestChooseMachine`, one table:
  - a free slow machine against a busy fast one, and a busy fast one that frees first;
  - the per-gate-key median, every key of the tier below 3 runs, the other host's figure, no runs anywhere, the latest 20 only;
  - runs with no verdict, carried, abandoned, build and command-less runs left out;
  - local tickets of higher and equal priority ahead, lower and the run's own not;
  - an Other-priority call behind Other-priority waiters, and a holder above a lowered slot count blocking nothing;
  - farm requests of the run's priority or above ahead, lower and the run's own not, and a farm hold;
  - the tie to the farm, the 10 % margin both ways, and no farm candidate.
- `TestWaiters_DescribeEveryWaiterWhoseTicketIsHeld`: an Other-priority waiter is listed with its tier, gate key and slots,
  a crashed waiter's unheld ticket is not, and the ticket is gone once the wait ends.
- `TestAcquire_UnheldTicketOutranksNobodyAndAStaleOneOfAnyRankIsRemoved`: stale tickets of rank 2 and rank 0 are removed with their descriptions.
- `TestLongWait` gains rows for a call split across hosts, the longer host median deciding,
  a host with fewer than 3 calls, and `no-verdict` attempts left out.
- `TestRunFarmFallsBackAndRerunsLocally` runs unchanged through the new wait loop:
  an idle farm and a free local slot with no history tie, so the run goes to the farm as before.

## Limits a reviewer should weigh

- No test drives a wait that moves between the two machines; the move decision is pinned in the chooser's table alone.
- The margin of 10 %, the 20-run median and the 3-run minimum are first values, unmeasured on a two-machine queue.
- The local simulation ignores the drain lock, so a multi-slot waiter's hold on new single-slot acquires is not modelled.

## Merge danger

**Door:** two-way
**Blast radius:** gate
