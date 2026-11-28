```yaml
lens: fix-consistency
outcome: reported
```

Scope: whether the fix's changes to cards 4, 7, 8 and 11 still agree with the sibling cards, the overview's decisions and its cross-references.

**LOW: the overview's marker decision still names the old place.** The changed text is card 4's Marker paragraph, which now puts the marker under the anchor's `.lym` through `l.AnchorPath()`. Its twin, the detach-marker decision in `_lym/plan/00-overview.md:45`, still says "a file under the task worktree's `.lym`". On a subpath-anchored hub those are two different directories, and that difference is what F19 is about.

**LOW: card 7's ImpactSummary misses the new `mergeUnlocked` read.** The changed text moves `Finalize.mergeUnlocked` from Uses to Edit and adds the `landed` read before and after `parentMergeTip`. Card 7's `**ImpactSummary:**` lists the Deps seams, the re-signed `recordLanding` helpers and the backstop in `parentMergeTip`. It does not say that `mergeUnlocked`, which card 5 creates, now skips its merge for a run already `landed`.

These siblings agree with the changes:
- Card 9 (lines 102–103) has its leader restore failure end Stuck and leaves completion to "card 8's shed restore". Card 8's Finalize exception and its blocked halt elsewhere still match that.
- Card 9's `memberLandingDeps`, which reads branches "as `loomCLI.wireLanding` reads the run's own", picks up the detached-aware `landingBranches` with no conflict.
- Card 7's line about `Join` clearing `landed` for a task tip past `TaskHead` matches the new `TaskHead` equality condition. So does its row "a run whose task branch gained a commit after it was marked `landed` lands that commit".
- Card 10's and card 12's wording on the marker and the restore names no path and no refusal kind, so neither went stale.

Tool calls beyond my context:
1. A grep of cards 00, 09, 10 and 12 for the marker, restore, `landed`, `wireLanding`, fabriccli and runpusher terms. Those cards were not in my context.
2. A grep of card 12 and the overview for the detach, resume and D5 wording. I needed the full lines the first grep cut short.
