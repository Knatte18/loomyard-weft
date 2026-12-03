# Study: where a jacquard run spends its implementer phase

`implementer-time-breakdown` · Task · research, weaver, webster · starting · Worktree-Create

Depends on: [`weaver-parallel-study`](design-weaver-parallel-study.md)

## Question

Where does the implementer phase's time go?
`lym report timing` gives the median Weaver or Webster phase of a jacquard run as over two hours, about 20 to 27 minutes a batch,
and the operator found that much slower than expected.
`kde-window-placement-build` spent 14h47m awake in its implementer phase over three batches, with its machine sleep already counted apart.

## Method

Read the kept records and journals of landed runs; run no LLM and change no lym code.

- Split each batch's wall time into: the implementer agent's own turns, the gate runs and their waits for a gate slot,
  the gate fixers (`lym report fixers`), and waits on someone else, such as a usage-limit block, a halt or a lock.
- Name what stalled `kde-window-placement-build` in its implementer phase, with the evidence.
- Name the largest share and where it can be cut, such as fewer gate runs, smaller gate scope or the farm's gate slots.
- Build on the report of `weaver-parallel-study` rather than repeating its batch timings.

## Cap

The ten latest landed runs that ran Weaver or Webster, `kde-window-placement-build` among them, and fewer when fewer left the records;
the report names each run used and each skipped with the reason.

## Output

A report under `docs/research/` with the per-run split, the medians per implementer and the stall's cause.
