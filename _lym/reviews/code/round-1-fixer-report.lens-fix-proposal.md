```yaml
lens: fix-proposal
outcome: reported
```

fix-proposal: I challenged the reviewer proposals the fixer carried out as proposed, which were F1, F2 and F3.

**F1, `internal/heddleengine/overview_test.go`, the literal heading-order list.** No finding.
The list includes `OrchPromptFileName`, and the index writes an `ORCH.md` section even when no orch role reader is installed (the review's Rejected item names this). The gate run passed, which bears that out.
The red-check (swapping two `targetViews` rows) failed at `overview_test.go:151` as it should.
A view added to `targetViews` but missing from the literal list escapes only the order check. That is a further improvement the review never asked for, and the fix did not make it worse.

**F2, `_lym/landing/summary.md`, "`ORCH.md` keeps its own intro, which points to `SESSION-PROMPTS.md`".** LOW.
The fix's word "keeps" suggests the intro did not change. Two other places in the same summary say otherwise:
- The Design decisions bullet says "`ORCH.md`'s intro now points to that file, instead of `HEDDLE.md`", so the intro did change in this diff.
- The table row for `ORCH.md` reads "Unchanged", and the new sentence reinforces that reading.

The evidence is `orchprompt.go:24`, where the intro names `SessionPromptsFileName`, and that design bullet.
A reader would notice the disagreement. The claim is accurate otherwise: `orchPromptIntro` names no `OverviewFileName`.
Suggested change: "Each file but `ORCH.md` opens with what it shows and a pointer back to `HEDDLE.md`; `ORCH.md`'s intro points to `SESSION-PROMPTS.md` instead."

**F3, `pattern/PATTERN-heddle-instructions.md:18`, "the files `heddleengine.BoltFiles` lists leave it out".** No finding.
`BoltFiles` holds the index, the four view files and `ORCH.md`.
The view files use `readBoltLayers`, which reads no operator layer (`targetviews.go:111-112`).
`ORCH.md` says so itself at `orchprompt.go:25`: "Each operator's own entries … are left out here".
So the sentence is true for every listed file. The PATTERN file already names code locations such as `internal/heddleengine`, so citing an identifier fits.

I created no throwaway repositories. I made no further tool calls, since my context already held everything this lens needed.
