# Bench the Weaver tuning: start context, re-read tokens and test time per batch

`weaver-tuning-bench` · Task · research, weaver · starting · Worktree-Create

## Seen

The Weaver tuning change (Sonnet-first ladder, dag batching, slim batch prompts, journal reads, own-package batch gate) landed without its measurements.
Its decision record asked for three before-and-after figures on one bench run:
the start-of-batch context, the re-read tokens, and the test time per batch.

## Parent decision (2026-11-29)

The orch, as the run's parent, moved these measurements out of `weaver-tuning` into this note:
`weaver-tuning` lands without them, and its reviewers do not raise them again.

## Idea

One Weaver bench run of the landed change on the same bench plan as `docs/research/weaver-bench-revised.md`,
compared with that document's `sonnet[medium]` Weaver row as the before figures.
Report the three figures per batch and in total, with the batch count and the dollars, in a results document beside the bench.
