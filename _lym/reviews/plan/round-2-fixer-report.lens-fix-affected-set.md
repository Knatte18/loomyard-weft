```yaml
lens: fix-affected-set
outcome: reported
```

Lens fix-affected-set: re-run each finding's search and check that the fix covers every site.

Findings left unchecked: none.

no findings

- F16: `restoreOnFailure` is called at `replay.go:809`, `:813`, `:823` and `:832`. The first two are the baseline read after the picks and the changed-files read, the third is the by-entry action, and the last is the end read. Card 6's new steps 5 and 6 cover all four. `replayWeft` reads nothing after `cherryPickOnto` (`replay.go:499-509`), and that matches the new `StoreRecords` text.
- F17: `weftAnchorStopBeforePull` has two callers, `pull.go:301` and `parenttips.go:349`. The second is inside `fastForwardWeft`, which card 9 keeps whole as the `ActionWeftPull` runner (card 9, line 51), so its early stops still run before any fetch. Card 7's step 3 is the only site that needed the change.
- F18: `scanOnDiskJunctionNames` has three callers. Only `reconcile.go:631`, through `applyStaleRemoval` at `:286`, is in the reconcile sweep, and card 11's step 6 now covers it. The other two, `unwire.go:46` and `remove.go:528`, belong to other verbs that card 11 does not recast.

Tool calls made:
1. A grep for the callers of `weftAnchorStopBeforePull`, `applyStaleRemoval`, `scanOnDiskJunctionNames` and `restoreOnFailure`. My context showed only their definitions.
2. A grep of the plan for the weft-stop fields, plus a read of `parenttips.go:335-365`, to check the second caller of `weftAnchorStopBeforePull`, which my context did not show.
3. A grep of card 9 for `fastForwardWeft` and `ActionWeftPull`, to see how card 9 treats that second caller. My context did not hold card 9.
