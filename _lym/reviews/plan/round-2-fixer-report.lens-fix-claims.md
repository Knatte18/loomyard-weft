```yaml
lens: fix-claims
outcome: reported
```

Task: check that the claims the fix added or rewrote in cards 28 and 36 hold against the code.

1. **MEDIUM**: card 28, "Each `TestDecideRedFirstRun` row holds a `verifytree.Result` and asserts the value `decideRedFirstRun` answers over `redFirstRunFactsOf` of it."
   - This contradicts the shared decision on rule moves in `_lym/plan/00-overview.md:90`: "A row builds the package's own fact struct, never another module's output."
   - `verifytree.Result` is another module's type, and the row no longer builds `redFirstRunFacts`.
2. **LOW**: card 36, "Its first-attempt, later-attempt and resume-probe fork-mismatch rows each set the ending to done."
   - The card requires no first-attempt fork-mismatch row. It asks for "one row per step", plus an extra row only for the later attempt's mismatch and the resume probe's.
   - The first attempt's retry step is shared with the died or timed-out arm, so one died row satisfies "one row per step". The sentence assumes a row the card never asks for.

The other claims I checked hold:
- `concludeReview` returns the mismatch error only after a done outcome.
- The arm order card 28 gives matches `redFirstFailure`.
- `redFirstFailure` has no caller outside `redfirstgate.go`, and each passes a failed result.
- The titles are `No bug fixed` and `No test seam`.

Calls:
- One grep for `redFirstFailure` callers, the two title constants, and the overview and cards 37 and 38 on rows and fact structs. My context held only filtered overview lines and no caller search.
