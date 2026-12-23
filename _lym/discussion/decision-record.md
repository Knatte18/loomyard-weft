## Goal

```markdown
A beam whose pull request was merged on GitHub still needs extra steps to close (issue #528).

## Seen

A beam's branch was brought up to date with `main` by `lym beam merge-parent`, before its pull request was opened.
The pull request was then squash-merged on GitHub, the repository's merge method.
`lym beam ready <beam>` then refused with "the parent branch holds commits the beam lacks", naming `lym beam merge-parent`.
The only commit the beam lacked was its own squash commit, whose tree equals the beam's head,
so a second merge-in task ran with an empty diff only to let the beam close.

## What to do

1. `lym beam ready` accepts a parent whose only commits beyond the beam are its pull request's merge or squash commit,
   or any commits whose combined tree equals the beam's head; it never asks for a merge-in that changes nothing.
   The landing that follows lands without another merge.
2. Once the beam's recorded pull request is merged, lym detects it and finalizes the beam on its own:
   it records the landing, removes the pair and marks the project done, with no separate ready step.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class design, severity BLOCKING, open in rounds 1)
  - F4 (class decision, severity LOW, open in rounds 1)
  - deleted-head-branch-stops-automatic-landing (class design, severity MEDIUM, open in rounds 1)
  - resolver-rule-contradicts-equal-tree-landing (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-da54ba -->
- Ruled by arbiter on 2026-12-23, on finding F4, at round 1 at Code-Bouncer of run beam-ready-own-squash-merge: Accept the gap: a beam whose recorded pull request is still open lands by the merge of that pull request on GitHub, even when its tree already equals the parent's, and the code stays as it is.
<!-- /lym:ruling arbiter-r1-da54ba -->
