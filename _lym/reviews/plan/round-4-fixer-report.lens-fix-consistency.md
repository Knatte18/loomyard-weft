```yaml
lens: fix-consistency
outcome: reported
```

Checked whether the card 3 and card 4 edits still agree with their sibling cards, the overview and each other.

No findings.

- The only places that name the two missing-layer rows are the rewritten lines in `_lym/plan/03-operator-refusals.md`. No overview line, sibling card or ImpactSummary still describes the old tenter lines or way-forward assertions.
- Card 4's two gate-config writers (`TestForAgent` and `TestCodeRunConfinement`) name the same `configengine.Set` call. This matches the `TestAgentPolicy_…` bullet, which already used it.

I created no throwaway repositories.

Tool calls:
1. One grep over `_lym/plan/0*.md` for the row names, missing-layer wording and gate config mentions. My context did not hold cards 1, 2 and 5–8.
