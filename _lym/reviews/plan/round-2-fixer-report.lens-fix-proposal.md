```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the proposals the fixer carried out as proposed (F12; also the proposal-derived parts of F11).

LOW: card 36 (`36-shedadapters-producer-rules.md`), the new sentence "Its first-attempt, later-attempt and resume-probe fork-mismatch rows each set the ending to done."
- **Problem:** no sentence in the card requires a first-attempt fork-mismatch row. The sentence before it adds only the later-attempt and resume-probe rows beyond "one row per step".
- **Concrete case:** the retry step covers both a died or timed-out first attempt and a first-attempt mismatch. An implementer can give it its one row as a died first attempt. `decideHalf` could then read `done` before the first-attempt mismatch and every row the card lists by name would still pass.
- **Why it matters:** this is the arm F12 is about. Card 38 may delete the flow rows that catch it today, as the review says.
- **Evidence:** card text "one row per step; `TestDecideHalf` also has a row for the later attempt's fork-count mismatch and one for the resume probe's."
- **Suggested wording:** "also has a row for the first attempt's, the later attempt's and the resume probe's fork-count mismatch".

I built no other breaking case:
- **F12 ordering:** the new arm order gives the same result as `Call` and `probeLiveReview` do today.
- **F11:** the value per arm agrees with `redFirstFailure`'s switch order, and `heldResult` is always a failed run.

No tool calls made and no throwaway repositories created.
