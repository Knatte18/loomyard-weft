# Bench the Discussion, Plan and Code-Review fans on Sonnet against Opus

`sonnet-fan-bench` · Task · research, burler, lenses · starting · Worktree-Create

## Question

Can the review fans of Discussion, Plan and Code-Review run on Sonnet instead of Opus and still find what Opus finds?
An earlier bench found a single Sonnet reviewer finds less than Opus;
this bench tests whether the fan, with its lenses, makes up for it (operator, 2026-12-10).

## Cap

- Inputs: two landed arras runs from `docs/research/arras-code-perch-yield.md`'s sample,
  each with at least one high- or medium-impact Code-Review finding.
- Perches: Discussion review, Plan review and Code-Review, each with its full lens fan.
- Models: `claude-sonnet-5-5` for the reviewer and every fork, at the effort the perch uses today.
  Opus is not run again: the runs' recorded Opus rounds are the baseline.
- Repeats: one round of each perch per input, six rounds in all.

## How

The writer replays each perch's first round from its pane on the run's recorded artifact,
in bench worktrees made with `lym fabric add` from the task's worktree.
Compare each Sonnet round's findings with the recorded Opus round's:
the findings each found and missed, by severity and impact, and the cost and time of each.

## Report

`docs/research/` gets the report with a recommendation per perch: Sonnet, Opus, or a further bench.
