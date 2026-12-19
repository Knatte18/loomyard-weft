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

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F1 (class decision, severity LOW, open in rounds 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-602679 -->
- Ruled by arbiter on 2026-12-19, on finding F2, at round 1 at Code-Bouncer of run testtiming-redundancy-capped: Option (a): on a Linux host that cannot cap a scope, the per-process data-segment limit from internal/proc is Goal item 2's cap there, the same cap the child test already gets; no tree-wide cap is built, and the code and the F3 wording that states the weaker bound stay as they are.
<!-- /lym:ruling arbiter-r1-602679 -->

<!-- lym:ruling arbiter-r2-4806bd -->
- Ruled by arbiter on 2026-12-19, on finding F1, at round 2 at Code-Bouncer of run testtiming-redundancy-capped: Option (a), as arbiter-r1-602679 ruled: on a Linux host that cannot cap a scope, the per-process data-segment limit from internal/proc is Goal item 2's cap there, the same cap the child test already gets. No tree-wide cap is built, and the code and the wording in cmd/testtiming/main.go and redundancyRunMemory's comment stay as they are.
<!-- /lym:ruling arbiter-r2-4806bd -->
