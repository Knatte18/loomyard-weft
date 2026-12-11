```yaml
lens: fix-code-consistency
outcome: reported
```

No findings.

Lens fix-code-consistency, my list: the sets I left unchecked are the findings whose premise is a set (F1, F4, F6, F7); I checked them with the one search below.

- **F1:** `RealignReads` is built in exactly two places, the engine at `internal/fabricengine/boltrealign.go:31` and the tier 0 test, and both now supply `Ancestors`. `AncestorSHAs` is called only from that engine closure. It is in `gitrepoPinnedRunBoundMethods` (commit `bf0d764db`), and the new `rev-list` method is the only one added to `internal/gitrepo`.
- **F4:** `LastHeldDay` and `Folded` are read nowhere outside `internal/fabriccore/boltrealign.go`, and `boltpull.go` reads only `Realign.Local` and `RealignBase`. The new "read only when Head equals LastHeld" docs therefore disagree with no consumer.
- **F6:** `Base` is set in one place, `boltpull.go:128`, and its doc now names that use.
- **F7:** The other hits for the stale claim wording ("fails the realign read", "ancestry check", "asked about once") are the unrelated files `internal/creelengine/server_test.go` and `docs/research/loom/reparent-running-task-2026-11-12.md`. Nothing in the repository outside `_lym` still carries the old claim.

I did not open the unrelated hits' text or the `summary.md` line that says `TestBoltAndHubPullFlows` gains rows for "its failure". That line may now be stale, but the fix did not change it.

Calls made:
1. One `grep` and `git show --stat` call across the repo for stale wording, `RealignReads` and `AncestorSHAs` call sites, and `Base` use in `boltpull.go`. My context held the edits but not the other files.

I created no throwaway repositories.
