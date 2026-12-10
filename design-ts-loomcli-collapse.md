# loomcli tests fabric-style: few broad flows over shared rigs, decisions at tier0

`ts-loomcli-collapse` · Task · sketch, loom, testkit · starting · Worktree-Create

Decision record: [Sketch](decision-ts-loomcli-collapse.md)

## Aim (operator, 2026-12-10)

Do for `internal/loomcli` what the fabric redesign did for `internal/fabricengine`:
cut the number of tests hard and keep a few broad flows over shared, prebuilt rigs,
with the decisions tested at tier0 in the package that owns them.
The target is tier1 under 15 s and tier2 under 30 s with room, not at their edge.

## What is known

`docs/research/speed/test-speed-deep-analysis-2026-12-10/report.md`, section "internal/loomcli":
its tests start about 34,000 git processes in one tier1 run, 25,691 of them in eighteen landing flow tests,
and each queue test about 1,500.
Its rank 3 proposes four queue flows: one run that lands alone, one batch, one failed batch that bisects and one index row,
each from a registered run template, with the stencils reconciled once per binary,
and the phases that walk every leave-out cause, bisection stop and guard left to `internal/landingshed`.
It left unread whether `internal/landingshed`'s tests drive its real collaborators, which decides what is lost.

## For Discussion

- Every group of `internal/loomcli`'s tier1 and tier2 tests, not only the queue flows:
  which decisions move to tier0 in `internal/loomcore`, `internal/landingshed` or `internal/runpusher`,
  and which few broad flows remain.
- What `internal/landingshed`'s tests prove today, and what each cut flow's checks lose.
- The rig: run templates and prebuilt hubs shared across flows.
- The split into tasks, if the work splits.
