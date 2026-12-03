# Study: wall time Weaver would save by running batches in parallel

`weaver-parallel-study` · Task · research, weaver · running · Friction-Reflect

## Question

How much wall time would Weaver save by running independent batches in parallel, and how much more if its batcher were shaped for parallel runs?
The note `weaver-parallel-cards` holds the idea; `docs/research/weaver-bench-revised.md` ran its cards one at a time and never measured this.

## Method

Read what landed Weaver runs left; run no LLM and change no lym code.

- For each run: its plan's cards, the batches the `dag` batchifier (`internal/batcher/dag.go`) made, and each batch's wall time, its gate included.
- Serial time: the batches' sum, as the run took it.
- Batch-level floor: the longest chain of batches that depend on each other, with the dependency graph `dag` derives from the cards' refs.
- Card-level floor: the same over single cards, which bounds what a batcher packing for width rather than for context would reach.
  Estimate a card's time from its batch's time shared over its cards, and say so in the report.
- The gain is serial time minus each floor, in minutes and as a share.
  Name what the floors leave out: the merge of parallel worktrees, parallel gates on the gate slots, and the CPU load.

## Cap

The ten latest landed runs that ran Weaver, and fewer when fewer left their batch timings;
the report names each run used and each skipped with the reason.

## Output

A report under `docs/research/` with the per-run table, the totals and a verdict on whether `weaver-parallel-cards` is worth building, and with which batcher.
