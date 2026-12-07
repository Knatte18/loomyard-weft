# loomcli tier1: skip waited-out push backoff and lock poll, split flows

`internal/loomcli`'s tier1 run spent most of its time in a few serial flow tests over live hubs.
The longest, `TestParentPush_PlainRunsOnThePrime`, took 24.6 s, and 14.6 s of it was two scenarios sleeping out a real push backoff.
This change removes the production waits the flows sat through and splits the longest queued-Finalize flows in two.

## What changes

- **The done write's board push backs off on a told sleep.**
  The parent step's done write opened the hub's board with the real push backoff of about seven seconds.
  A board origin that refuses pushes made each failing done write wait it out.
  `runpusher.BoardDoneWrite(hubPath, backoffSleep)` now builds the done write;
  the parent seams pass nil, which keeps the real backoff, and the parent-push fixture passes a sleep that returns at once.
  It opens the board through the new `boardengine.HubConfig`, which `boardengine.OpenHub` now uses too.
- **The parent lock wait polls on a told timer.**
  A Finalize run waiting for the parent lock polls from a one-second floor.
  `landingshed.ParentLockDeps.Sleep` now feeds the guard's wait; production leaves it nil, a real timer.
  The queue fixture passes a ten-millisecond timer, so the phases that hand the lock to another run and back no longer wait out the floor.
  `TestWire_EverySeamFilled` lists `Landing.Lock.Sleep` as nil by design.
- **The five longest queued-Finalize flows run as two flows each.**
  Each flow ran all its phases over one hub, one after another, so the longest flows set the package's time.
  Each is now two flows over a hub of its own, which run side by side:
  `TestFinalizeQueue_SingleRunFlow` and `TestFinalizeQueue_SingleRunLockAndBackstop`;
  `TestFinalizeQueue_LandsABatch` and `TestFinalizeQueue_BatchLeavesOutRuns`;
  `TestFinalizeQueue_BatchMeetsAMovingParent` and `TestFinalizeQueue_BatchGivenUpForItsLeader`;
  `TestFinalizeQueue_BisectsAFailedBatch` and `TestFinalizeQueue_BisectionStops`;
  `TestFinalize_IndexRowOverRealParents` and `TestFinalize_IndexRowOfHandLandings`.
  No phase changes what it asserts.
  The spent-fixer bisection phase now adds its own waiting run, which an earlier phase of the same hub used to leave behind.

## Measurements

Every call ran `lym gate test --wait --no-carry --host local --tier 1 ./internal/loomcli -- -count=1 -v`, one at a time in the foreground.
Base is `239b08d26`, run from a separate checkout; after is this change's final commit.
The calls ran back to back in the order base, after, after, base, so drift in load cancels across the pairs.
Load is the 1-minute load average read from `/proc/loadavg` just before each call.
Test is the time on go's `ok` line.
Slowest is the slowest top-level test of the call.

| Call | Side | Load | Test (s) | Slowest test (s) |
|---|---|---|---|---|
| 1 | base | 28.8 | 41.1 | `TestParentPush_PlainRunsOnThePrime` 30.5 |
| 2 | after | 21.2 | 20.9 | `TestFinalizeQueue_BatchLeavesOutRuns` 9.1 |
| 3 | after | 17.9 | 40.8 | `TestFinalizeQueue_BatchLeavesOutRuns` 21.8 |
| 4 | base | 22.4 | 25.9 | `TestParentPush_PlainRunsOnThePrime` 22.0 |

The machine was shared with other work throughout, and its load swung between about 15 and 34.
Base took 41.1 and 25.9 s, and after took 20.9 and 40.8 s, so the spread within each side is wider than the cut.
Call 3 ran while the summed time of all top-level tests reached 313.6 s, against 161.1 s in call 2, so it measured contention, not the tests.
The 15 s target is not met by either after call.
An earlier diagnostic call on the base, at load 5.1, took 32.7 s, and its slowest test was `TestParentPush_PlainRunsOnThePrime` at 24.6 s.

What the change does cut shows in the slowest test, which bounds the package's time once the cores are free:
`TestParentPush_PlainRunsOnThePrime` fell from 30.5 and 22.0 s at base to 8.6 and 19.1 s after.
Its two scenarios with a refused board push took 7.3 s each in the diagnostic call and 0.4 to 1.8 s after.
The longest queued-Finalize flow took 18.2 and 12.3 s at base, and 9.1 and 21.8 s after.

## Design decisions

- The tier1 time was waits and serial chains, not decisions left in live rigs:
  the earlier cut already moved the queued-Finalize and parent-push decisions into I/O-free code with tier0 rows.
  So this change moves no further decision code; it removes the two waits and shortens the chains.
- Splitting a flow costs one more hub copy, which takes well under a second against the seconds the split saves on the critical path.
  The flows that stay whole, such as `TestParentPush_PlainRunsOnThePrime`, carry state from one scenario to the next.
- The test sleep for the lock wait is a short real timer, not a no-op, so the wait never spins while it waits for the lock record to change.

## Merge danger

**Door:** two-way
**Blast radius:** landing
