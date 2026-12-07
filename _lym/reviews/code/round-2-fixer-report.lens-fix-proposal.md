```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fixer carried out (F1, F3, F10).

**LOW: `_lym/landing/summary.md`, "To check by hand" (F1 and F10 carried out)**
- **Summary:** the bullet still calls `e328e33a8` "the final code", but this fix moved eight fallback rows after it.
- **Evidence:** the unchanged bullet reads "In the runs on the final code, without a key, tests that a gate runs also took 30 to 41 s." The fixer changed the table's lead-in to "On `e328e33a8`, after side only; the scripted fallback rows moved after it", so the two now disagree. F10's option (a) only amended the headline near line 7 and left this sibling.

I built no other case against the proposals:
- **F1(1):** one live runner-crash row and the on-farm budget re-run stay, as proposed.
- **F1(2):** no step was moved or dropped.
- **F3:** the replacement sentence matches the weights the review cites.

No further tool calls, and no throwaway repositories created.
