## Goal

```markdown
## The cut

`docs/research/speed/test-time-remeasure-2026-12-06/report.md`, section "What in the gate's fixed cost could be cut":

1. The `lym` build, about 3.1 s on every tier1 and tier2 call over a package whose tests use the binary: the stored binary is keyed by its content hash, so `go build` and its link run on every call. Key it by the source it was built from, so an unchanged tree skips the build.
2. The two `git status` runs, 0.7-0.8 s of every call, about 45 percent of a call with no test: read once before the run, or not at all on a call that carries no pass.
3. `go vet` at tier2 (0.24-0.76 s) when a tier1 call over the same tree already vetted the same packages.

Slot waits cost more than all fixed steps together (46 of 387 calls waited, 2,485 s); that is the farm's and the scheduler's, outside this task.

Measure a call with no test before and after, two runs each, and give both in the change description.

## Measurement calls (orch, 2026-12-06)

Granted without asking: one at a time in the foreground, all with `--host local` and `-count=1`, over this task's packages:
two runs per tier the package has on the base before any edit, a correctness pass per tier after the rewrite with at most 3 fix rounds re-running only the failing tier, and two runs per tier on the final commit.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-06): Drop item 3, the repeated go vet

Decision: Item 3 is dropped from this task and filed nowhere: the gate keeps running the go vet at the head of each tier's command.

Rationale: go vet caches its results, so a repeat costs only 0.14-0.29 s on internal/gatecli; a new per-tier config key and a reinterpretation of every hub's commands costs far more than it saves.

### Added after Discussion (parent, 2026-12-06): No after figures in this task

Decision: Option (c): take no after figures. The change description reports the no-test baseline, the step the change removes (the about 3.0 s lym build) and the tests that show it is skipped on an unchanged tree. Install no branch build and run none against the live hub.

Rationale: Installing the branch's lym is a production change, and a branch build against the live hub writes the hub's config writer file. The task ts-remeasure measures the gate call after this lands.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
