## Goal

```markdown
## Goal

Measure what the P3 `test-speed` tasks gained, with figures the machine's load cannot swamp.
Each task measured its own before and after on Neve while six to eight other runs shared the machine, at a 1-minute load near 40 on 12 cores.
The spread between two runs of one side was wider than the difference between the sides, so none of them shows a speed-up or its absence.
The report decides which packages get a follow-up task (operator, 2026-12-06).

## Packages

Every package a P3 task changed:
`internal/gatecli`, `internal/loomcli`, `internal/landingshed`, `internal/runpusher`, `internal/loomcore`, `internal/fabriccli`,
`internal/battencli`, `internal/beamcli`, `internal/boardengine`, `internal/reedengine`, `internal/reedcli`, `internal/hubreconcile`,
`internal/configsync`, `internal/pairteardown` and `internal/boardcli`.

## Method

- Before is the main commit just before the first P3 landing; name the exact commit in the report.
  After is main at the run's start.
  Build the before side in a bench worktree made from the task's worktree with `lym fabric add`.
- For each package, run before and after back to back as a pair, so both sides meet the same load.
  Each package gets two pairs at tier1, and the packages whose task measured tier2 get two pairs at tier2 as well.
- Every call is `lym gate test --wait --no-carry --host local --tier <n> <package> -- -count=1`, one at a time in the foreground.
- Record the 1-minute load from `/proc/loadavg` before each call, and the package's `ok` line time and the call's wall time after it.
- Cap: at most 2 pairs per package and tier, plus 4 spare calls for a failed call that needs one re-run.

## Report

A research report under `docs/research/speed/`, indexed in `docs/research/README.md`, with:

- one row per call: package, side, tier, test time, wall, load;
- per package, the change the pairs show, and whether it exceeds the spread within each side;
- the packages that still miss their task's target, each with what its tests still spend time on, as the base for a follow-up task.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - loomcli-slow-test-step-account (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
