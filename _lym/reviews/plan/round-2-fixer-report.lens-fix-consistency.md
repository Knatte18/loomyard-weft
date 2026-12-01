```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the round-2 fixes to cards 4 and 11 still agree with their sibling cards, criteria and cross-references, and that no twin of a changed sentence was missed.

No findings.

- **Card 11:** `--no-carry` now appears on the measuring command and in the new reason lines. No other card and nothing in `00-overview.md` names the tier1 measuring command, so no twin was missed. Its ImpactSummary ("documentation only") still holds.
- **Card 4, held-lock rows:** the two rows that keep their wording agree with the arms card 3 keeps. Card 3 line 58 says a live holder is "a change in progress naming the process" and a holder without one is "a change still starting". The test-list sentence at card 4 line 91 still names both rows, and the ImpactSummary now matches the Tests paragraph. No other plan card names the held-lock wording or the empty-marker row being dropped.
- **Card 3:** it does not depend on card 4 dropping the empty-marker row. Its empty-marker rows are core wording rows, plus `TestCheckout`/`TestReconcile`/`OwnMarkerEmpty`, which the change does not touch.
- **Out of scope:** `_lym/plan/lens-review.md:21` still says the held-lock rows assert no wording. That file records an earlier round, not a plan card, so the fix does not reach it.

Tool calls:
1. Grepped `_lym/plan/` for the empty-marker, held-lock, `TestAnchorChange`, `lym gate test` and refusal-function references, to find sibling text the change could contradict. My context did not hold the other cards.
2. Listed `_lym/plan/` and read card 3's Tests section (lines 55–80), to check the move-record arms and the empty-marker rows card 4 depends on. My context did not hold card 3.
3. Grepped `00-overview.md` for D10, the remeasure and the test-wording criteria. My context did not hold the overview.
