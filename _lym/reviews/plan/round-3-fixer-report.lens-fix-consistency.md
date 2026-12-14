```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the F22 change set.

1. **LOW**, `00-overview.md` Shared Decisions and tier0 budget, and `01-release-wire-names.md`, after the card 3 insert.
   - These frozen texts still use the old card numbers, so "card 6 adds `lym farm refuse-release`" now points at `farm-offers-release` in the Card Index.
   - "Card 5's step 3" points at `farm-takes-pushed-release`, and "card 3 about 1.1" at the new `refuse-waiting-leases`.
   - The only correction is the note in `03-refuse-waiting-leases.md` Intent. An implementer of cards 4–9 reads the overview and their own card, and may not see it.
   - The validator forbids editing those texts, so the fixer-report may be the only other place to record this.

Nothing else disagrees: card 3's Card Index line, `After` and `causeRefusal` wording, and card 8's `repinHeld` rename, agree with their siblings as shown in context.

No further tool calls; no throwaway repositories created.
