```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the support log's new Round 4 recheck agrees with the text around it and with the sibling figures it touches (fix-consistency lens).

**LOW.** The new "Round 4 — the central estimate's runner-files row rechecked" section contradicts the Round 3 comment-line figure and doesn't reconcile it.
- Round 4 says: "The comment lines left in the measured files are the 1,879 kept in the other files and `doc.go`; the runner files' row keeps none. Cutting all of them leaves the engine near 21,700."
- Round 3, which is unchanged, says: "Cutting every remaining comment line takes off about 2,800 more, which leaves the engine near 19,400."
- Round 4 does withdraw Round 3's 1,900 and 4,800 ("rested on the 5,233 row"). It doesn't withdraw the 2,800 or the 19,400, yet it uses 1,879 in their place. 1,879 is 1,819 + 60, which is Round 3's own floor inputs.
- A reader therefore sees two different counts of the remaining comment lines. Round 4 gives no reason for the difference, such as 2,800 having counted comments in the 3,000-line reader. The Round 3 floor bullets supply the 1,819 and 60 figures.

**LOW.** The deferral's figures are now stale in the decision record and in the round-3 fixer-report's deferral text, which the parent reads alongside this round.
- The review's fix (b) and the round-3 fixer-report give the further code cut as "1,900 to 4,800" lines.
- They give the central estimate as "about 22,300 engine lines and 44,000 to 44,500 fabric lines".
- The corrected figures are now about 4,200 to 6,100 lines, about 23,600 engine lines and 45,300 to 45,800 fabric lines.
- The record itself can't change until the parent decides. The round-4 fixer-report's deferred reason should therefore carry the corrected figures, not repeat round 3's, or the parent decides on the narrower gap.

I made no further tool calls and created no throwaway repositories.
