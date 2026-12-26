```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the review's proposals that the fixer carried out as proposed.

**LOW**: the new bullet in `pattern/PATTERN-peer-join.md` under "Review alone holds these bounds", and the matching sentence in `docs/security.md` (F6). Both overstate which old key files are unmarked.
- The pattern bullet reads "Key files that callers left before the bound on them existed carry no mark, so they stay and are not counted."
- Only callers that proved a key lost their mark before this change. `_lym/landing/summary.md` says "a caller that proved a key left its file for good: the proof removed the mark that the cap on such files counts."
- A file left by a caller that never proved a key still has its mark. That mark reads as `Proved: false`, so `dropMarkedPastCap` counts and removes it.
- In `security.md`, "such callers" points back to unknown callers in general, so it makes the same overstatement.
- Saying "callers that proved a key" in both places fixes it.

I found no concrete case where the F1–F5 or F7 proposals are wrong or break something elsewhere.

No further tool calls and no throwaway repositories.
