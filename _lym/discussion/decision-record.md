## Goal

```markdown
Code-Review spends findings on a change description that the Describe row then writes anew.

## What was seen

In the last retro, 22 of 110 Code-Review findings, in 15 of 16 reviewed runs, were about the change description,
and the fix round edited it for each.
The Describe row then writes the description without reading the earlier one, so what the review added is lost.
In five runs the reviewed description named changed tests no verify call had run, and the landed one named them in only one of those.

## The change

- In `contracts/stencils/loom/loom-rubric-code-review.md`, drop the bullets "The change description", "Merge danger"
  and "Changed tests left unrun", with the section that lists those tests, where a Describe row follows the review.
  Keep the review of the description in a recipe where no Describe row follows.
- Give the Describe writer the list of changed tests left unrun that the rubric gets today,
  through `internal/landingshed/describe.go` and `contracts/stencils/landing/landing-template-describe.md`,
  so the landed description names them.
  The list must hold for the tree Describe describes: a test a later verify call ran is not on it.
- Keep the rubric's bullets that read the description as evidence about the code:
  the unrecorded parent correction, and the step that edits the task's own board entry.

`landing-template-describe-review.md` already checks the door, the blast radius and the claims against the diff, so that check is not lost.

Operator decision (2026-12-23): do proposal 2 of the retro.
Source: `docs/research/retro/retro-20261223-153109/report.md`, proposal 2.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - describe-reviewer-lacks-unrun-list (class consistency, severity MEDIUM, open in rounds 1)
  - no-test-record-reaches-describe (class scope, severity MEDIUM, open in rounds 1)
  - weaver-pass-clears-unrun-record (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
