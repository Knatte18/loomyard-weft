```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the card 6 and card 8 edits against sibling cards, the overview and their own untouched lines.

Two LOW findings:

1. **LOW.** Card 6, `**ImpactSummary:**` (`_lym/plan/06-farm-results-send.md`). F1 changed the Intent's still-to-come wording to describe built code: "`runSession` has", "has its subtest widened", "through card 7's relay". The ImpactSummary still reads "The farm server's run path gains one env entry and an optional send before the run's end". That line twins the reworded `runSession` line and still describes the farm side as future work. The new Intent sentence says the card only checks the built code, and the summary disagrees with it.

2. **LOW.** Card 6, "It adds about 0.1 seconds to one `tier0` run." (`TestResultsFileChunks` paragraph), and the overview's `tier0-budget` decision ("card 6 0.1"). F1 moved `TestResultsFileChunks` from Create to Edit because it already exists at `internal/farmserve/results_test.go:16`. Card 6 still budgets it as an addition, as if this batch adds the test. A reader of the reworded card would notice the cost is already in the tree.

The rest checks out:
- Card 6's "the caller reads the missing file as no verdict (card 8)" agrees with card 8's new incomplete-file text.
- Card 7's "A body that does not decode is dropped … the hub then reads the file as missing" agrees with card 8's gap-drop rule now that `ReceiveResults` returns nil.
- Card 7's receiver contract ("ends the run with the receiver's error as its output error") agrees with card 8's write-failure sentence.
- The overview's "a missing file … has no verdict on the farm" still holds.

No throwaway repositories were created.

Tool calls:
- I listed `_lym/plan` and grepped the overview and card 7 for references to the changed text. My context did not hold the sibling cards.
- I read the overview and card 7's relay paragraph. My context did not hold the overview's shared decisions or card 7's receiver text.
