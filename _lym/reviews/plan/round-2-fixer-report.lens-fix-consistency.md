```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the F11 and F12 edits to cards 28 and 36 agree with their surroundings.

**Findings**

1. **MEDIUM.** Card 28, Intent: "Each `TestDecideRedFirstRun` row holds a `verifytree.Result` and asserts the value `decideRedFirstRun` answers over `redFirstRunFactsOf` of it."
   - This contradicts the overview's shared decision "staged rule functions", which applies to card 28: "A row builds the package's own fact struct, never another module's output."
   - A `verifytree.Result` is another module's output type.
   - Either the rows build `redFirstRunFacts` (plus a `Result` only for the `redFirstFailure` assertion), or the shared decision needs an exception for card 28.

2. **LOW.** Card 36, Intent, last sentence: "Its first-attempt, later-attempt and resume-probe fork-mismatch rows each set the ending to done."
   - The row list above it never requires a first-attempt fork-mismatch row. It asks for "one row per step", plus an extra row for the later attempt's mismatch and one for the resume probe's.
   - A first-attempt mismatch answers the same retry step as a died or timed-out first attempt. The one retry row could therefore be a died row, leaving no first-attempt mismatch row for the sentence to refer to.
   - The "also has a row for" sentence should name the first attempt's mismatch too.

No other disagreement found. The overview's net test counts and tier0 budget are unaffected. A grep of cards 24, 29, 37 and 38 for the changed names and terms returned nothing.

Tool calls:
- `sed` of `00-overview.md` lines 80–160: my context held only grep hits from the overview, not the shared decisions' text.
- `grep` over cards 24, 29, 37 and 38: my context had not shown cards 29, 37, 38 or 24.

No throwaway repositories created.
