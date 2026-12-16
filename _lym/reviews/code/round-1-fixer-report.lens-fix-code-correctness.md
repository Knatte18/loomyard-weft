```yaml
lens: fix-code-correctness
outcome: reported
```

Lens fix-code-correctness: trace the changed code step by step, check the callers of changed signatures, and check whether the new tests fail with the defect in place.

**Findings**

1. MEDIUM — `handFarmPairing` and `handFurtherPeers` (`internal/gatecli/farmssh.go`, `internal/gatecli/pair.go`): the login to a further peer has no time bound.
   - `startFarmOverSSH` wraps its ctx in `context.WithTimeout(ctx, sshStartBound)` (`farmssh.go:523`) before it builds the pairing and logs in. The new `handFarmPairing`, called from `handFurtherPeers`, receives the raw `pair` ctx.
   - `pair.go` has no `WithTimeout` or `WithDeadline` (grep found none).
   - `cmd.Run()` of the SSH login therefore has no bound for each further peer, and `lym gate farm pair` can hang on an unresponsive further peer while it holds the farm start lock.
   - The review asked for a failure of one peer to be a line and never a failed pairing. A hang is neither.
   - Evidence: `farmssh.go:523`, and `handFurtherPeers` calling `handFarmPairing(ctx, ...)` with the unbounded ctx.
   - Fix: wrap the ctx per peer in `handFurtherPeers`, or move the timeout into `handFarmPairing`.

2. LOW — `placeRun` after `rerunOnPeer`: a fallback from the rerun makes the whole tier run again on another peer.
   - `rerunOnPeer` calls `runFarm(..., &rerun)`, and that call can return `runEnd{fallback: ...}` when the rerun's own farm attempt ran nothing (Identity read fails, lease withdrawn).
   - That `runEnd` travels back through the outer `runFarm` to `placeRun`. There `end.fallback != ""` marks the first granting peer failed and places the tier again from the start.
   - The tier then runs a third time on a peer, after the first attempt's record was already written.
   - The "one rerun" bound and the stored placement become inconsistent.
   - A narrower handling would report the rerun's fallback as a failed attempt instead of re-placing it.

3. LOW — coverage gap (not a defect): no test covers `handFurtherPeers`, the per-peer `farmThrottle` at the grant in `placeRun`, the F14 barred-with-unreadable-pool weighing, or the F15 message. Nothing here breaks wrong code or loses data, so I rate it LOW.

**Checked and holding**
- `placeRun` loop: `failed[placed.farmPeer]` is always set, because `placed()` takes the peer from the `peerFarm` that held the wait.
- `placeTier` and `lostBriefly`: after a brief refusal the stale `decision` sends one more request, then `awaitPeers` refreshes it. A refusal past the grace gives `RouteFail`, so there is no livelock.
- `startPendingListener`: it fires only for a run with no local candidate, and a start failure replaces the cause and gives `RouteFail`.
- `closeOnceKeptOffEnds`: both rereads in `reportQueue` call it, and the timer path returns before `timer.Reset`. Both `queueReport` callers use the new two-value return.
- `DecideRoute`: a local candidate with an expected peer gives `RouteHere`. No `RouteWait` is left that nothing can end.
- `weighMachines` with a barred machine and an unreadable pool works, since `newSlotQueue(0)` takes `max(slots, 1)`.
- `markRerun` is identical to the lines it replaced in `rerunAfterFarm`.
- Red-check evidence from the fixer's runs: each new test failed with its code broken. `TestAwaitPeers_AListenerThatCannotStart…` and the draining row failed only after the 10-second ctx bound was added.

**Calls I made (1 of 6)**
- `grep` of `sshStartBound`, `awaitFarmForward`, and `WithTimeout`/`WithDeadline` in `farmssh.go` and `pair.go`: my context did not show whether the `pair` ctx carries a deadline.

No throwaway repositories created.
