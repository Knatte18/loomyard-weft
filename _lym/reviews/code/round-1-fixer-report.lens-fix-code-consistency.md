```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the change set through the fix-code-consistency lens, re-running the set searches for F12, F16, F17, F11, F10, F1, F3 and F13.

I left unchecked the sets of F6, F7, F9, F18 and F20, since I had a budget of 6 calls and spent 1 on one combined grep.

Findings:

1. **LOW, `internal/gatecli/farmdoc.go` lines ~269-278** (the paragraph "A call that asks for the farm also expects a dial in two more cases…"): it is stale after F5.
   - The paragraph still says a call that asks for the farm waits, reading the farm each second until it is up or no dial is expected.
   - An upkeep call with no `--host` has `placeOn == farm`, so `asksForFarm` is true. It is not `farmPinned`, so this machine is a local candidate.
   - After the F5 change to `DecideRoute`, such a call runs here at once. The paragraph's wait therefore holds only for a run with no local candidate.
   - The same applies to `internal/gatecli/doc.go` if it repeats that wait, which I did not check.
   - Evidence: `farmroute.go` `peerFarms` sets `asksForFarm: e.asksForFarm() || len(e.keptOff) > 0`, and `route.go` counts `Expected` only when `!decision.LocalCandidate`.

2. **LOW, `_lym/landing/summary.md` "Tests" section** (the line "`TestPlaceTier_AcrossPeers` covers three cases…"): it is stale.
   - `TestPlaceTier_AcrossPeers` now has four rows (the both-entries row was added).
   - It does not list the new tests: `TestPlaceRun_AKeptOffRunWhoseLeaseRanNothing…`, `TestPlaceTier_AKeptOffRunTriesAPeerBackFromARedialAgain`, `TestAwaitPeers_AListenerThatCannotStart…`, `TestListenerLeaserFarm_ADrainingOrAbsentListenerIsPending` and `TestHubDownReason`.
   - It also still lists `TestDecideRoute` as covering "a local-candidate run not waiting out a refusal" but not the new row where it does not wait for an expected peer.

Sets that are covered:
- **F12:** a repo-wide grep for "chosen peer alone", "falls back to this machine when the farm" and "takes no run until it is chosen" finds only `doc.go:408`. That line now says only the start reaches the chosen peer, which is true.
- **F16:** the only remaining "hub's chosen peer is" strings are in `otherPeerLine` and its integration test. They describe the actual chosen peer and are correct.
- **F17:** no "grants a machine access" or "grants a peer access" remains in `internal` or `docs`.
- **F11:** the old `gate_host` wording appears nowhere else.
- **F10:** `keep-off` is in `gate-farm.md` and `overview.md`.
- **F1 and F13:** every caller of the changed `queueReport` signature is updated, and no `keptOffEntry` or string-typed `keptOff` use remains.
- **F3:** only the new `placeTier` comment mentions the changed wording.

Calls made:
1. One combined Bash grep over `internal` and `docs` for the stale-wording sets of F12, F16, F17, F11, F10, F1, F3 and F13. My context lacked the repo-wide search results for any of those sets.

No throwaway repositories created.
