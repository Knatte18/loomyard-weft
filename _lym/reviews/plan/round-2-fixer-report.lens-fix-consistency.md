```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the fixes to cards 6, 7 and 11 agree with the sibling sections and cross-references they touch.

- LOW — card 6, `ReplayVerdict` paragraph (`_lym/plan/06-replay-classification.md:136`), left stale by the new step 6.
  - Step 6 now says a failed `FieldReplayBaseline` or `FieldReplayEnd` read stops the flow, and that the verdict returns that read's error as the replay's.
  - But the `ReplayResult` list still names only "the class of the action that stopped the flow". It names no read error, so a reader of the verdict paragraph cannot see where a failed read's error goes.
  - Evidence: step 6, "the verdict returns that error as the replay's, a refused restore joined into it", against line 136, "…and the class of the action that stopped the flow."
- LOW — card 6, the **The flow.** facts sentence (`_lym/plan/06-replay-classification.md:92`), left stale by the new step 6.
  - Step 6 has the reader keep a failed baseline or end read's error in `ReplayFacts`.
  - The facts sentence still lists "the baseline and the end tip, with a flag per read" and says nothing about keeping a read's error. Its twin in card 7 does say it: "A read error the pull returns today is kept with the field that met it".
  - Evidence: line 92 against step 6, line 123.

Nothing else is out of step:
- Card 7's facts sentence (line 74), its seam test's phase order (`pre_lock` then `origin`) and its new `TestPullFlow` row all match the reordered step 3.
- Card 11's pair facts (line 82) still list the wired and on-disk names, and its test row matches the two-read step 6.
- Card 6's by-entry seam test still asserts the baseline, and the weft seam test asserts `under_lock` alone, which matches the weft replay reading nothing after the pick.

Tool calls:
- One grep over `_lym/plan/` for every other mention of the changed fields (`FieldReplayEnd`, `FieldReplayBaseline`, `FieldWeftStops`, `FieldWeftFetch`, `FieldSweepJunctions`, `KindCommitsDropped`, stale removal, baseline). My context held only cards 6, 7 and 11, not the overview or the other cards.
