# Cut the gate call's fixed cost: reuse the lym build on an unchanged tree, one git status, no repeated vet

`gate-call-fixed-cost` · Task · enhancement, gate

Depends on: [`python-farm`](design-python-farm.md), [`area-session-daemon-domain`](design-area-session-daemon-domain.md)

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