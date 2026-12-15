---
round: 1
focus:
  - "internal/patternlint/doc.go, new `Bound:` lines: do they state what the record's second option asks for (a task merging its parent branch's own parent must cut the combined growth), and do they agree with `latestParentMerge` in internal/patternlint/lint.go, which counts a merge only when the base holds the merged commit?"
  - "internal/patternlint/doc.go, comment conventions: does the two-line `Bound:` entry match the form of the existing `Bound:` line and the `# Merges of the parent` section, including the second line explaining the cause?"
  - "Commit message: does it describe the option taken (doc bound, behaviour unchanged) without claiming a behaviour change?"
---

Seed: the diff is a two-line doc.go addition chosen from the record's second option. Focus is wording accuracy against lint.go behaviour and convention fit.
