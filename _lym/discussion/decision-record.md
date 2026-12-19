## Goal

```markdown
## Problem

`testtiming -redundancy` hung Neve on 2026-12-19: its parent process grew to 6.8 GB and filled the user slice's swap.
`testtiming-redundancy-memory` bounds the growth and lets one measurement run at a time.
The parent still runs outside every memory cap: the cap in `cmd/testtiming/resources.go` bounds only the child test binary.

## Scope

1. Run the redundancy measurement's own process in a memory-capped scope, as the child test already is,
   so a runaway is killed inside its cap instead of pushing the user slice into swap.
2. The cap and the one-at-a-time rule hold on whichever machine runs the measurement, a farm host such as Septim included.

Measure the peak RSS of a loomcli redundancy run before and after, and state both in the change description.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-19): Peak RSS left unmeasured

Decision: Run no redundancy measurement from the run. Hand off with both peak RSS figures named as unmeasured in the change description, with a Check by hand step that names the command.

Rationale: A loomcli redundancy run is what hung Neve; the agent shell refuses go run ./cmd/testtiming, and a before checkout outside the worktree needs a cross-run view the run lacks.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
