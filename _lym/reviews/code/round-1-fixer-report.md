---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "One test, not a test with the farm going down: with a real farm, a farm that dies ends its in-flight lease request first, so the call falls back to this machine through placement.cause and the loop never prints the farm-down move line (the attempted test printed \"tier0 runs on this machine, not the farm: ... the connection to the farm on neve was lost\"). The test instead drives the move from the farm to this machine when a local slot frees, and asserts the move line, the cancelled request gone from the farm's queue with the test's lease still held, and the call's passing run on this machine."
  - id: F3
    disposition: fixed-differently
    reason: "The proposed rename of the locked .new file to .lock is not made: this repository supports Windows, where a file with an open lock handle cannot be renamed, and the review names the rename's survival as unverified. queueTicket instead retries the lock of its own uniquely named ticket for up to 100 attempts of 1 ms, since only a probe of the queue can hold it, and only for an instant; the file is removed when every attempt finds it held."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed-differently
    reason: "The row for a holder with no Tier starts the holder a minute in the future, not at now: with a start of now the expected remaining time is 0 whether or not the empty-Tier branch exists, so that row could not fail. The second row is as proposed, with the literal LocalFinish of 80 s worked from the row's records."
  - id: F8
    disposition: fixed
---

# Fixer report, round 1

## What changed

- F1, F7 (`internal/gateslot/chooser_test.go`, commit "fix F1, F7"; a comment added in a later commit):
  `OnlyTheLatestTwentyRunsCount` has 21 older runs at 1000 s before the latest 20 at 10 s.
  Two rows are new: `HolderThatIsNoTierRunFreesNow` and `WaiterOfEverySlotRunsBeforeASingleSlotRun`.
- F5 (`internal/gateslot/pool_test.go`): the held slot's Holder carries `GateKey: "card"`, and the first `Holders()` assertion requires it.
- F6, F8 (`internal/gateslot/priority_test.go`):
  a second waiter starts once the first is listed, `Waiters()` is asserted oldest first, and the second waiter is cancelled before the slot frees;
  the queue directory is listed at the end and holds only the crashed waiter's `.lock` and `.yaml`.
- F3 (`internal/gateslot/priority.go`): `lockNewTicket` retries the ticket's lock and removes the file when it never gets it.
- F2 (`internal/gatecli/farmrun_integration_linux_test.go`): `TestFarmWaitMovesToThisMachineWhenItsSlotFrees` and its helper `startCallWaitingOnTheFarm`.
- F4 (`_lym/landing/summary.md`): `**Door:** one-way`.
  The limits and test sections now describe the one integration test.
  `lym loom validate-description` answers `ok`.

## Red-checks

Each test below was run through `lym gate test` with the code it covers broken, and failed; the code was restored and `git diff` showed only the intended changes.

- `TestChooseMachine/OnlyTheLatestTwentyRunsCount`: the `len(walls) < historyRuns` bound removed; got `LocalFinish:16m40s`, want 10 s.
- `TestChooseMachine/HolderThatIsNoTierRunFreesNow`: the `holder.Tier != ""` branch made always true; got `LocalFinish:1m40s`, want 40 s.
- `TestChooseMachine/WaiterOfEverySlotRunsBeforeASingleSlotRun`: the `count < 1` test of `slotsFor` removed; the run panicked and the row failed.
- `TestHolders_NamesLiveHoldersAndDropsRecordsOfFreeLocks`: the `gate_key` yaml tag set to `-`; the record came back with no gate key.
- `TestWaiters_DescribeEveryWaiterWhoseTicketIsHeld`: the waiter's `.yaml` removal dropped from `dropTicket` left `0-<pid>-1.yaml` and `0-<pid>-2.yaml` in the queue; the sort reversed listed the tier2 waiter first.
- `TestFarmWaitMovesToThisMachineWhenItsSlotFrees` (tier1): the move line's text changed; the call's output no longer held the wanted line.
  The cancellation of the left request is asserted through the farm's queue and could not be red-checked: with `endWait`'s cancel removed the call hangs until the call bound.

The retry in `lockNewTicket` has no test: it needs a probe to lock a ticket between the creator's create and lock, which no public surface can time.

## Gate repair

The verify run failed `TestFarmRunMatchesLocal/PrebuiltCarriesTheCallersIdentity`: the tier6 run, which has no run on record and so ties, ran on this machine, not the farm.
The chooser sends a tied run to the farm only while the farm's queue shows no wait ahead of it,
and the previous farm run's holder had not yet left the queue when the call weighed the two.
The subtest now waits for the farm status to show no holder and no queued request before the call.
It passed three runs in a row at tier1.
It is not red-checked: the failure is a race on the farm's queue draining, which no code change reproduces on demand.

## Self-check

Forks: fix-code-correctness, fix-consistency, fix-proposal, fix-affected-set; all four returned a report.

- fix-code-correctness, LOW: a failed retry leaves an empty `.lock` file behind. fixed: `lockNewTicket` removes the file when every attempt finds it held.
- fix-code-correctness, LOW: the F2 test waits for the farm queue, not for the call's wait record. disputed, premise false: `startWait` writes the wait record before it sends the lease request (`internal/gatecli/farmchoice.go:162`), so a queued request means the record exists; the lens itself found no defect.
- fix-code-correctness, LOW: the Waiters order assertion depends on the second waiter's start time being later. disputed, every fix worse: only a wall-clock step backwards between two `time.Now()` calls (`internal/gateslot/pool.go:255`) flips it, and removing that needs an injected clock in `AcquireSlots`, which no other caller wants.
- fix-proposal, LOW: F7's first row is not as proposed. fixed: F7 is marked fixed-differently above, and the row carries a comment saying why its holder starts in the future.
- fix-consistency: no findings.
- fix-affected-set: no findings.

## Disputed

None of the review's findings.
The two self-check disputes are listed above.

## Deferred

None.

## Rulings

None.
