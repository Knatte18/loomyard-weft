# Report: a changed-symbol list would not have caught missed defects

Adds `docs/research/changed-symbols-review-check.md` and its entry in `docs/research/README.md`.
No code or prompt changes.

An earlier study, `docs/research/quarry/tsa-quarry-2026-10-24/report.md`, proposed that review prompts list the symbols a diff changes.
The new report tests that idea on 18 defects that reviews let through and a later fix corrected.
Its answer is no: do not build the list.

- The list, with where each symbol is used, would have pointed clearly at none of the 18.
- It would have come near two, and in both the reviewers already had the place in front of them.
- In 9 of the 18 the fault is inside a function the diff itself wrote or rewrote.
  Most of the others run through a record, a text, a race or unchanged code.
- The review prompts already ask for the callers and readers of what a diff changes.

## Design decisions

- Four further defects are left out of the 18, because the review had already described them.
  The report lists them apart.
- The report's status is `open`, since nobody has acted on it yet.
  The earlier study's report is unchanged.

## To check by hand

- The verdicts are one reader's judgement of past reviews.
  The commits those reviewers read no longer exist, so the landed commits stand in for them.

## Merge danger

**Door:** two-way
**Blast radius:** docs
