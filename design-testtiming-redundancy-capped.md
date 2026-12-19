# Run testtiming -redundancy in a memory-capped scope on any machine

`testtiming-redundancy-capped` · Task · bug, tools, gate · starting · Worktree-Create

Depends on: [`testtiming-redundancy-memory`](design-testtiming-redundancy-memory.md)

## Problem

`testtiming -redundancy` hung Neve on 2026-12-19: its parent process grew to 6.8 GB and filled the user slice's swap.
`testtiming-redundancy-memory` bounds the growth and lets one measurement run at a time.
The parent still runs outside every memory cap: the cap in `cmd/testtiming/resources.go` bounds only the child test binary.

## Scope

1. Run the redundancy measurement's own process in a memory-capped scope, as the child test already is,
   so a runaway is killed inside its cap instead of pushing the user slice into swap.
2. The cap and the one-at-a-time rule hold on whichever machine runs the measurement, a farm host such as Septim included.

Measure the peak RSS of a loomcli redundancy run before and after, and state both in the change description.
