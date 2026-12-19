```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals as carried out (F1–F5).

**Findings**

1. **LOW**: `internal/gatecli/farmchoice.go`, the `farmPinned` doc, and the `GateHostFarm` doc in `internal/beamsetting/beamsetting.go` (the F3 proposal of appending an exception).
   - `farmPinned` now says its runs "never run here", and the next sentence says a release gate call "still runs here".
   - `beamsetting.go` says a tier run runs here "only when its tier cannot go to a farm", then adds a second case.
   - In each, the absolute kept from the old text is false. Fold the exception into that sentence ("never run here, save …").

2. **LOW**: `lymnet/farmcore/listener.go`, `ReplaceListener` returning `ReplaceLeave` for `AwaitsOwnRelease` with `ActiveRuns > 0` (the F1 proposal, "keep `ReplaceLeave` while runs are active").
   - `ActiveRuns` counts the whole listener. Take two peers: A awaits the release, and B is already on the installed build and relaying a run.
   - `replace-listener` then answers `leave`. That listener has no drain cause (same binary, same config), so it never ends on its own.
   - A is not offered the signed release until its connection drops, and its stale mark keeps sending release gate calls to this machine.
   - The case is narrow, because B needs the new build at deploy time. The `farm.go` help text already says "left as it is". Closing it would need the listener to re-report a newly held release, so record it as a limit rather than change the code here.

I found nothing wrong with the F2, F4 or F5 proposals.
- For F1, a lost farm's record is cleared (`accept.go:390`), so a disconnected farm leaves no mark, and `HeldFarms()` covers the further peers.
- For F4, the `refused` term cannot block a deploy. Before signing, `holds` is false because the installed `lym` no longer matches the held release.

**Tool calls:** one grep of `lymnet/farmlisten` for farm record clearing and the `ReplaceListenerVerb` advice in `deploy.go`. My context did not include `accept.go` or `deploy.go`. I created no throwaway repositories.
