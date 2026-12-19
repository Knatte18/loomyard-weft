```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review proposals the fix carried out (fix-proposal lens).

1. **BLOCKING**: F3's "one start per run", changed text `asked := time.Now()` in `placeRun` and `time.Since(since)` in `awaitPeers`.
   - **Problem:** The 2-minute budget counts all time since the run was first placed, including time queued on an up farm, not only time spent waiting for an absent peer.
   - **Case:** A farm-first run queues behind other holders for more than 2 minutes, then a lym binary replace drains the listener. `startDrain` refuses the queued lease, and the failed-grant branch calls `awaitPeers(..., since)`. `decideRoute` sees `Waited >= FarmFirstWait`, so it returns `RouteHere` and the run goes local without waiting for the new listener.
   - **Also affected:** `placeRun`'s handover passes the same `asked`, so it goes local too.
   - **Why it matters:** Before the fix, this run got a fresh window and waited. This is the scenario the change exists for, and F2's kept wait feeds straight into it.
   - **Why tests miss it:** The new drain row in `TestPlaceTier_AcrossPeers` passes `time.Now()` and drains at once.
   - **What would hold:** Keep a per-run total of the time actually spent inside `awaitPeers`' wait loop, and pass that as `Waited`.

2. **MEDIUM**: F1's proposal, changed text `since: cmp.Or(DownSince, Since)`, and the texts that now overstate it.
   - **Problem:** The wait for a down-but-connected farm ends `RedialGrace` (30 s) after the cause was set, not after `FarmFirstWait`.
   - **Case:** A deploy or update is marked while the farm's active runs take more than 30 s to end, or the SSH install is slow (`deployInstallBound` is 10 minutes). The peer reads `RefusedPastGrace`, and `DecideRoute` counts it as unable, so a farm-first run goes local during the redeploy.
   - **Stale texts:** The `FarmFirstWait` comment still says it spans "a farm's update to a deployed build". `farmdoc.go` still says "a farm's update to a deployed build, sends no run here". Both hold only for an update that drops the connection within 30 s of the mark.

3. **LOW**: F1's new `farmdoc.go` sentence, "So a run waits out a cause as young as `farmlisten.RedialGrace`, however old the connection is."
   - Only a farm-first run or a run with no local candidate waits. An `auto` run goes local at once (`DecideRoute`: `holds` is false), as the summary's design bullet says.

I found no case against the F2, F5, F8 or F9 proposals as applied.

No further tool calls, and no throwaway repositories created.
