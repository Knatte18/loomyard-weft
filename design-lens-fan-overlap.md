# Measure lens overlap per fan and propose smaller fans

`lens-fan-overlap` · Task · research, burler, stencil

## What was seen (operator, 2026-12-09)

Review and fix rows fork one session per lens (`lym config lenses`, the `fans` map):
`review-discussion`, `review-plan`, `review-code`, `fix-discussion`, `fix-plan`, `fix-code`, `twill-discussion`, `twill-plan`.
`docs/research/tokens/spend-2026-12-02/report.md` puts the Code-Review reviewers at 26 % and fixers at 14 % of a week's spend,
mostly in forks. Several lenses may find much the same, so a fan of seven could do with five.

## What was decided (operator, 2026-12-09)

Shorten the fans by rewriting the lens texts, so fewer lenses cover what the fan finds today.

## Study

- Over the landed runs of 2026-12-02 to 2026-12-08, read the review rounds' findings with the lens that raised each,
  for every fan above. Cap: at most 40 runs, chosen to cover each fan at least five times.
- Per fan, measure which lenses raise findings another lens of the same fan also raised,
  which lenses raise findings that survive the bouncer or arbiter, and which raise none that do.
- Propose, per fan, a smaller set of lenses with their rewritten texts, merging lenses whose findings overlap
  and dropping a lens whose surviving findings another covers; state each fan's fork count before and after
  and the surviving findings the smaller set would have lost.
- Also say whether the darn writer's subagent fan could be cut the same way.
- Report in `docs/research/`; no lens or code change in this run: the rewrite goes to a task of its own.
