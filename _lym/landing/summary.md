# Fold heddlecli's hub tests into three flows to cut processes

`internal/heddlecli` ranks among the costliest Go test packages by the processes and git calls its tests start.
Its subtests each copied a hub, from a prime-anchored template, one with a pair, or one anchored at `backend`.
Three ordered flows under `TestHeddleCLI` now each copy the prime-anchored hub once and check many outcomes on it.
Only `cli_integration_test.go` changes; no production code does.

| `internal/heddlecli` | before | after |
|---|---|---|
| processes | 283 | 159 |
| git calls | 283 | 159 |
| top-level tests | 1 | 1 |

What to know when reading the tests:

- The former subtests are steps of a flow, run in order on shared state.
  The first failing step ends its flow, so later steps in that flow go unchecked in that run.
- A step is not a subtest: `-run` selects a flow but not one step, and each step's name is logged as it starts.
- The worktree-render flow adds its pair and moves it to the `backend` anchor.
  Rendering at a subdirectory anchor is therefore checked from that pair, no longer from a prime anchored at `backend`.
- The refused-render check now requires the exclude file to be unchanged,
  because earlier renders in the flow leave anchor-prefixed lines in it.
- The exclude-seeding check now matches whole lines.

## Merge danger

**Door:** two-way
**Blast radius:** heddlecli
