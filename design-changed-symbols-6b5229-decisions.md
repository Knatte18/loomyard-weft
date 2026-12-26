# Decide whether to drop the changed-symbol list for review prompts

`changed-symbols-6b5229-decisions` · Note · feature, burler, quarry

Depends on: [`changed-symbols-review-check`](design-changed-symbols-review-check.md)

Report: `docs/research/changed-symbols-review-check.md`

## To decide

**Drop the changed-symbol list for review prompts** (idea 3 of `docs/research/quarry/tsa-quarry-2026-10-24/report.md`)?
The report recommends dropping it.

- Of 18 defects that reviews let through, the list would have pointed clearly at none.
- It would have come near two, `534f80fae` and `03c507f52`, and in both the reviewers already had the place.
- The `code-affected-set` lens and the fork pre-read already ask for the callers and readers of what a diff changes.

On a yes to dropping it, set the new report to `declined`, in its preamble and its entry in `docs/research/README.md`,
and record in the quarry report that idea 3 is declined too.
Nothing is to be built.

## Worth knowing

In 6 of 22 defects a reviewer or fixer had the right place and judged it harmless, or had the defect and left it.
The report proposes no change for this.
