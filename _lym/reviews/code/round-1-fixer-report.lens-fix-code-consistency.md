```yaml
lens: fix-code-consistency
outcome: reported
```

Task: I checked the fix's change set for agreement with its surroundings and for coverage of each finding's set.

**Sets left unchecked:** none. F1's writers of `Down` and `BuildDown` all reach `recordHeld`, and the F3 callers and F5 texts are covered. F4 and F10 are single-site edits.

**Findings:**

1. **BLOCKING. The F3 change counts queue time against the peer wait, so a long-queued farm-first run no longer waits out a listener drain.**
   - **Changed text:** `placeRun`'s `asked := time.Now()`, passed to `placeTier` and then `awaitPeers` as `time.Since(since)`.
   - **Evidence:** `since` is taken before any slot wait, so `Waited` includes time queued for a farm lease or for local slots.
   - **Failing case:** a farm-first run queues for more than `FarmFirstWait` (2 min) on a busy farm, then the listener drains. `startDrain` refuses the queued request (`drain.go`), so the failed-grant branch calls `awaitPeers`. It reads with `keep ""` and a spent budget, so it returns `RouteHere` and the run goes local at once.
   - **Handover too:** `placeRun`'s second placement returns local the same way. Before this change, each `awaitPeers` call started at zero and waited here.
   - **Contradicted text:** `RouteFacts.Waited` says "how long the run has already waited for a peer", and `FarmFirstWait` says it bounds the "whole wait for peers".
   - **Way out:** add up only the time spent inside `awaitPeers`' wait loop across the run's calls, and test a run that was placed long ago but has not yet waited. The current `AFarmFirstRunWhoseWaitIsSpentDoesNotWaitAgain` row pins the elapsed-since-placement reading.

2. **LOW. F9's term change stopped at `farmdoc.go`.**
   - **Changed text:** `farmdoc.go` now says "expects the farm" for the wider set that includes farm-first.
   - **Evidence:** `farmroute.go:69` (the `asksForFarm` field comment) and `farmroute.go:83-84` (the `Farm()` comment, "for a call that asks for the farm") still use "asks for the farm" for that wider set. `peerFarms` sets the field for farm-first and kept-off calls.

3. **LOW. The package doc does not mention F2's new keep rule.**
   - **Changed text:** `decideRoute` now keeps a farm-first run's wait on a peer whose listener drains, and `farmchoice.go` documents it.
   - **Evidence:** the matching sentence in `farmdoc.go`, "While the farm is so, a run waiting on it keeps its weighing…", still covers only a farm expected to dial.

**Tool calls:**
- I searched the repository for farm-first and tier texts, to check F5's set, which my context did not list.
- I searched for wait, "dated from" and `DownSince` wording across `internal`, `lymnet`, `docs` and `cmd`, to check F1's and F8's sets beyond the files already read.
- I searched the `gatecli` and `farmcore` sources for the pending-listener errors, `FarmFirstWait` and "asks for the farm", to check the F2, F3 and F9 twins in their edited form.

I created no throwaway repositories.
