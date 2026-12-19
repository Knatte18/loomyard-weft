```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the round-1 fix's code changes (fix-code-correctness lens).

1. **BLOCKING**: the F3 change, `asked := time.Now()` in `placeRun` with `time.Since(since)` in `awaitPeers`, spends the farm-first budget on time when the run was not waiting for a peer.
   - **What counts against it:** `since` starts at the first placement, so it includes time queued on a healthy farm for slots and the time of a farm attempt before the handover.
   - **Case:** a farm-first run queues 3 minutes behind other leases, then the listener drains because the lym binary was replaced. The F2 `keep` holds the wait until the drain refusal arrives. The failed-grant branch then calls `awaitPeers` with `time.Since(asked) > FarmFirstWait`, so `DecideRoute` returns `RouteHere` and the run goes local without waiting for the new listener.
   - **Regression:** before the fix, this call gave the run a fresh 2 minutes. This defeats F2 and the change's main goal.
   - **Handover:** `placeRun`'s second `placeTier` is affected the same way after a long upload or farm attempt.
   - **Tests:** every new `placeTier` call passes `time.Now()`, and the new `TestAwaitPeers` row asserts only the spent case, so nothing catches this.
   - **Direction:** add up only the time spent inside `awaitPeers` waits, for example a `*time.Duration` carried per run, instead of measuring from a start time.

2. **MEDIUM** (arguably BLOCKING): the F1 dating makes a deploy or update wait at most `RedialGrace` (30s) from when the cause was set, not until the new build connects.
   - **Code:** `deployRelease` marks `Down` before an SSH install that is bounded at 10 minutes. `report` marks "takes this machine's release once its active runs end", which also has no short bound. Past 30s, `decideRoute` sets `RefusedPastGrace` and a farm-first run goes local.
   - **Contradicting text:**
     - `farmdoc.go`: "a farm's update to a deployed build, sends no run here".
     - `route.go`, the `FarmFirstWait` comment: "It spans ... a farm's update to a deployed build".
     - `route.go`, the `DecideRoute` comment: "a farm's update sends no run here".
   - **Where the fix lands:** the fixer's new `farmdoc.go` sentence, "a run waits out a cause as young as `farmlisten.RedialGrace`", sits beside the first of these and limits it to 30s. F1's premise, that the run does not wait for the new build, is therefore only partly resolved.

I found nothing else: the changed `placeTier` and `awaitPeers` signatures are updated at every caller I saw, `stampDownSince` runs under `h.mu`, and the parent's runs showed each new assertion failing with its fix removed.

Tool calls made: none.
