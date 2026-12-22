```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the two proposals the fix carried out, F2 (the "To check by hand" section) and F3 (blast radius `fabric`), both in `_lym/landing/summary.md`. F1 is a decision finding and was not touched.

1. **LOW. F2, the new `## To check by hand` section: "The last full check did not run … The test passed when run alone during review."**
   - The sentence "during review" breaks the content rule in `loom-final-summary-spec.md`: "**The way there** is never described: no batches, cards, forks, the Master, verify gates, glyph deviations or review rounds."
   - It also contradicts its own section. The spec asks for "anything to check or run by hand that was not run", yet this says the test was run and passed, then asks the reader to run it.
   - `validate-description` returning ok does not cover this content rule.
   - The sentence came from the fix's optional "may add", so dropping it loses nothing required. If the pass counts as having run the test, the whole section has no reason to stay.

2. **LOW. F3, `**Blast radius:** fabric`.**
   - The one word now drops landing. The diff still restores the landing decisions in `internal/landingshed`, including `finalize.go`, and a defect there breaks landing rather than any fabric verb.
   - The spec defines the line as "one word naming what breaks if the change is wrong". `loom-rubric-code-review.md:148` says "A blast radius that names less than the diff can break is a finding too".
   - `landing` named too little and `fabric` swaps one gap for another. A word covering both, such as `hub`, would satisfy the rule.
   - The counter-argument is that landing runs on fabric and `77ef2fb2f` called itself `fabric`. That explains why a fabric break reaches landing, not why `fabric` covers a landing-only break.

Tool calls (no throwaway repository created):
- grep for "blast radius" across the source, docs and stencils: my context lacked the definition of the word.
- grep of the landing and loom stencils for the same rules: the first grep did not show the rubric's rule text.
- Read `loom-rubric-code-review.md:134-151`: my context lacked the description and merge-danger rubric lines.
- cat `loom-final-summary-spec.md`: my context lacked the content rules for the description.
