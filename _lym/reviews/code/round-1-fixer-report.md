---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Replaced the bullet as proposed, but wrote \"opening words\" and \"the words that name item 1's run\" in place of \"opening clause\" and \"the clause\": the match stops inside the item's one clause (contracts/stencils/darn/darn-fragment-make-change-gated.md:31)."
  - id: F2
    disposition: fixed-differently
    reason: "Did not use the proposed sentence: \"Its run\" has no antecedent in the description, and \"and removed them\" reads as the subject of the preceding relative clause. The same account is written as two sentences, and the next sentence's \"It\" became \"The commit\"."
---

## Changes

All changes are in `_lym/landing/summary.md`.
It is a run record, so nothing was committed.
No test was added or changed, so no red-check or gate applied.
`lym loom validate-description` answered `ok: true` after the last edit.

- **F1 (fixed differently).**
  The second design-decision bullet no longer claims the match is the shortest distinguishing prefix.
  It says the match is the opening words of the no-gate item, which only the gated fragment carries,
  and stops before the words that name item 1's run.
  The reviewer's "opening clause" was not used, because `beyond the run item 1 names` is part of the same clause as the match.
  A grep of `contracts` and `internal` finds ``Run no `lym gate test` `` in the gated fragment and the two test constants only.
- **F2 (fixed differently).**
  The description now says the two constants were added while `41c7557e0`'s change was being made and removed before it landed,
  so the commit carries neither.
  `git log --all -S gatedReportedFailure` lists no commit, and `git show 41c7557e0` changes only the `gatedNoGateStep` line in each test file.
  That the constants existed before the landing rests on the decision record's filed F2 text, which calls them new and deleted.
  The proposed sentence was not used, for the grammar reason above.

The decision record's rationale still calls the match the shortest line unique to the gated fragment.
The record is outside this fix's write surface.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW (F2 sentence misreads: "Its run" and "and removed them"): fixed with my own change, two sentences with a named subject.
- fix-proposal, LOW (F1 "opening clause" is inaccurate): fixed as proposed, using "opening words".
- fix-affected-set: no findings, no finding left unchecked.

## Disputed

## Deferred

## Rulings
