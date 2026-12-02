```yaml
lens: fix-proposal
outcome: reported
```

No findings.

I checked F1 to F4 as the fixer applied them and could not build a case where any of the proposed changes is wrong.

- **F3:** "any other stall there not yet chased gets no chase of its own" matches `coverStall` (severe.go:373-385). A stall already chased or held is never covered, and any unchased stall at the same place is covered. The next line still holds: a slow chase covers only slow stalls, and the covered stall is chased on its own interval once the cover ends.
- **F4:** "an older binary drops on its next write ... covers nothing and is covered by nothing" matches the code. Without `Place`, the `by.Place != ""` and `by.Place == stall.Place` test at severe.go:383 never matches. A revert to the older binary therefore leaves no cover in place.
- **F1:** the new "those of its stop and its driver" wording agrees with `readRunStall` and `readStopStall` as the review describes them. I did not re-read those two functions.
- **F2:** a rename only, and it leaves the act and want values unchanged.

One call made:
- Read severe.go:370-399, to confirm F3 and F4 against `coverStall`. My context had only the review's description of it.

I created no throwaway repositories.
