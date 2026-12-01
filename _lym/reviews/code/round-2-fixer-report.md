---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The named stand-ins are gone and their tests drive the real listener and server. Differences from the proposed change: the farm server gained a test-only `-test-slots` flag, since this host's server has one slot; the other-protocol status table moved to `farmlisten` as proposed, but `gatecli` keeps a real-listener test for the lock-based liveness and `socket_cause`; the rows with no usable real route are removed and listed below; two `farmlisten` listener rows the review did not name were also removed."
---

# Fixer report, code round 2

## Changes

- `gatecli`: `TestRunFarmAttempt` and `TestRunFarmFallsBackAndRerunsLocally` run on a real listener and farm server.
  A command or a worktree file provokes each outcome, and the leaser, lease, tree, executor and listing are real or pass-through wrappers.
- `gatecli`: the rerun decision is a function of its own, `farmRerunCause`, so slice pressure keeps a test.
  The `execution.farmTree` seam had no user left and is removed.
- `farmlisten`: the relay and socket rows that need a farm run against a built server; `scriptedFarm` and `socketFarm` are gone.
  The down reason is `State.DownReason`, table-tested there.
- `farmserve`: `connectCaller` and the scripted caller end are gone, and so is the `dialer.unpack` seam only they used.
- `cmd/lymfarm`: `-test-slots <n>`, read only beside `-test-root`.
- `internal/testkit/farmkit`: the listener, pairing and server support the three packages share.

What the review left unverified, as measured:

- Low free space during a run: reachable. A program the tier runs remounts the server's RAM root smaller for some seconds.
- Oversized result: reachable, through a memory-guard kill line that names a 70000-character test filter.
- Run held mid-upload: reachable, through the tree function of the real lease client.
- Slice-pressure kill: no route found. It needs a memory limit with under a tenth left and a 1 GB test tree.
- Kernel memory-cap line: no route. A farm run sets no memory cap on its commands or runner.
- Process-cap line: reachable, but not affordable. With the row in the sequential table `gatecli.test` was killed at 5009 MB over 4096 MB.

## What no test covers any more

- The `ProcessCap`, `MemoryCap` and `GuardKill.SlicePressure` copies in `runFarmAttempt`.
- `pressureStop` set when a farm slice-pressure stop is followed by a local one.
- A refused farm from a machine of another name.
- The caller's fallback, no-verdict and rerun handling on Windows, since the farm server is Linux-only.

## Departure from the decision record

Its Verify line for the local rerun asks for a `tier0` test.
That behaviour is now pinned in `tier1`, because a `tier0` pin needs the stand-ins F1 removes and its Constraints say the server and listener are driven for real.

## Left in place

- `connectFarm` in `internal/farmlisten/run_test.go`, under rows that predate this branch.
- The caller end in `internal/farmserve/serve_test.go`, unchanged from `main`.

## Risk for the parent

`gatecli`'s `tier1` tests run close to the 4096 MB limit on a test binary's tree, because the farm servers and their Go builds count toward it.
The gate over the changed packages passed on the final tree, but further farm rows are likely to pass the limit.

Tests that pick a free port and hand it to a `lym` process through the hub config can still lose it to another socket.
Those are in the `farmrun`, `farm` and `pair` integration tests of `gatecli`, and they are not changed.

## Commits

`946a9fad6` and `2a245cdb8` and `0dbf7bfcd` are temporary commits made as restore points for the red checks.
They were on the remote before they could be reworded, so history is not rewritten.
They hold the F1 change; `71413204a` and `7537207ba` are empty or near-empty commits that carry its subject and `Loosened-Check:` trailers.

## Gate repair

After this report was first written, the gate refused comment lines the round had wrapped mid-sentence, and ran no test.
Those comments are rewritten as one sentence per line, in `cmd/lymfarm`, `farmlisten`, `farmserve`, `gatecli` and `farmkit`.
No code changed, and the repair is a commit of its own.

The verify command then failed on `TestStartScriptInstallsAndStartsTheServer`: another socket took its free port before the listener bound it.
The test predates this branch; the farm tests this round added open more sockets, which makes the race likelier.
It now starts its listener through `farmkit.StartOnFreePort`, which draws a new port after such a bind.
`TestServerDialsTheNextCandidateAndFollowsAMovedListener` had the same race and does the same, starting its second listener first.
No assertion changed.
This repair is also a commit of its own.

## Gate

On the final tree, `lym gate test --tier 0 --tier 1` over `farmlisten`, `farmserve`, `gatecli`, `gateslot`, `testkit`, `farmkit`, `cmd/lymfarm` and `cmd/lym`:
1825 passed, 0 failed, 1 skipped.

## Red checks

Each ran through `lym gate test` with the covered code broken and failed; the code was then restored.

- `TestRunFarmAttempt`, every row: the failing row's own message, with the no-verdict cases, frame cap, guard kills, stray line, timeout flag, exit code, env line, transfer, failures or fallback broken.
- `TestRunFarmFallsBackAndRerunsLocally`, every row: the release before the rerun removed, and the lease cause and phase farm name broken.
- `TestFarmRerunCauseOfASlicePressureStop`: `pressured` returned false.
- `TestSocketWithAFarm`, every row: activity count, tree-failure close, lost-farm refusals, queued cancel, run cancel, socket cause and drain broken.
- `AFarmLostWhileALeaseWaitsFailsTheLease`, again for its new queue assertion: `drop` kept the queue.
- `TestSocket/ADeadListenersSocketFileIsReplaced`: the removal dropped.
- `TestLeaseOfAFarmOfAnotherProtocolIsRefused`: the protocol check removed; it panicked.
- `TestDownReason/AnotherProtocol`: the protocol case removed.
- `TestRunSession`, oversized result and held upload: the size check and the run cancel removed.
- `TestFarmStatusReadsALiveListenerByItsLock`: liveness without the lock, and `socket_cause` dropped.
- `TestFarmListenerStartsOnceAndDrains`: refusal shown when not live, and its way forward changed.
- `TestFarmStatusShowsHostsAndDownReason`: `expected_seconds` zeroed.
- `TestFarmRunStalledClientIsCancelled`: the overflow closing the farm connection, and output halved.

## Self-check

- fix-code-correctness, LOW, a listener that ends before it writes a record loses its error: fixed.
- fix-consistency, MEDIUM, `run_test.go` rows of this branch still script a farm server: fixed differently. The two rows are removed rather than moved, since a real-server test already refuses a second farm and the lost-farm row now asserts the dropped queue.
- fix-consistency, LOW, unused `farmTree` seam: fixed.
- fix-consistency, LOW, `state.go` header: fixed.
- fix-consistency, LOW, `docs/overview.md` lacks `farmkit`: fixed.
- fix-proposal, MEDIUM, rerun no longer pinned in `tier0`: disputed, every fix worse. A `tier0` pin needs the stand-ins `PATTERN-test-stand-ins` bars; named above.
- fix-proposal, MEDIUM, process-cap row removed without being retried: fixed. It was restored, killed the test binary at 5009 MB, and is removed with that cause.
- fix-proposal, LOW, two slice-pressure lines untested: disputed, every fix worse. A test needs a hand-written farm result.
- fix-proposal, LOW, caller logic covered on Linux only: disputed, every fix worse. No farm server runs on Windows.
- fix-proposal, LOW, garbled `Loosened-Check` line: fixed in a later commit.
- fix-affected-set, MEDIUM, `run_test.go` rows: fixed differently, as the fix-consistency line.
- fix-affected-set, LOW, `farmkit.Pairing` writes a pairing by hand: disputed, every fix worse. The production writer is in `gatecli`, which a kit may not import. The package doc's claim to hold no stand-in is removed.
- fix-affected-set, LOW, two pairing literals left beside the kit: fixed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
