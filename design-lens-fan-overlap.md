# Measure lens overlap per fan and whether fans can shrink

`lens-fan-overlap` · Task · research, burler, stencil · starting · Worktree-Create

## What was seen (operator, 2026-12-09)

Review and fix rows fork one session per lens (`lym config lenses`, the `fans` map):
`review-discussion`, `review-plan`, `review-code`, `fix-discussion`, `fix-plan`, `fix-code`, `twill-discussion`, `twill-plan`.
`docs/research/tokens/spend-2026-12-02/report.md` puts the Code-Review reviewers at 26 % and fixers at 14 % of a week's spend,
mostly in forks. Several lenses may find much the same, so a fan of seven could do with five.

## What was decided (operator, 2026-12-09)

Find out whether the fans can be shortened by rewriting the lens texts, so fewer lenses cover what the fan finds today.
It is not given that they can: the study answers whether, and proposes a smaller fan only where its findings support one.

## Study

- Over the landed runs of 2026-12-02 to 2026-12-08, read the review rounds' findings with the lens that raised each,
  for every fan above. Cap: at most 40 runs, chosen to cover each fan at least five times.
- Per fan, measure which lenses raise findings another lens of the same fan also raised,
  which lenses raise findings that survive the bouncer or arbiter, and which raise none that do.
- Per fan, judge whether a smaller set of lenses would find what the fan finds today.
  Only where the findings show it, propose that set with its rewritten texts, its fork count before and after,
  and the surviving findings it would have lost; where they do not, say the fan should stay as it is, and why.
- Also say whether the darn writer's subagent fan could be cut the same way.
- Report in `docs/research/`; no lens or code change in this run: the rewrite goes to a task of its own.
