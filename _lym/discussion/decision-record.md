## Goal

```markdown
## Seen

On Neve on 2026-12-18, with about ten runs in flight, the dobby starts `lym batten run <slug> --continue-pass` for every run
about every 30 seconds (`passArgs` and `spawnPass` in `internal/beamcli/dobbydeps.go`).
Each pass starts `lym batten step <slug> --until-stop --loop-keeper=...` and a `--loop-detached` child,
so one wave is about 30 lym processes that start in the same second, each living 5 to 15 seconds
and spending 1 to 3 seconds of CPU.
`ps` sampled every 5 seconds showed a wave at 08:49:10 and another at 08:49:41.
That is roughly a minute of CPU per wave, about two cores held all the time, with a burst of 30 runnable processes each wave,
on a machine whose test work the farm mostly takes.

## Idea

A pass over a run whose state did not change since the last pass should cost no process.
Let the dobby read each run's state in its own process and spawn a pass only for a run with something to do,
or keep one long-lived loop per run instead of a fresh chain of three processes every 30 seconds.
Measure the result as lym process starts and CPU seconds per hour with ten runs in flight.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F1 (class decision, severity MEDIUM, open in rounds 2)
  - F2 (class decision, severity LOW, open in rounds 2)
  - goal-measurement-not-delivered (class decision, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-004f87 -->
- Ruled by arbiter on 2026-12-18, on finding F2, at round 1 at Code-Bouncer of run dobby-pass-wave-cpu: Accept the gap. The before-and-after per-hour figure for process starts and CPU cannot come from a branch, so it is measured after deploy, and the run neither waits for it nor delivers it.
  Follow-up work outside the run, filed as the board note dobby-pass-wave-followup-004f87 (Measure dobby pass process starts and CPU per hour after deploy).
<!-- /lym:ruling arbiter-r1-004f87 -->

<!-- lym:ruling arbiter-r1-5af1cb -->
- Ruled by arbiter on 2026-12-18, on finding F4, at round 1 at Code-Bouncer of run dobby-pass-wave-cpu: Accept the narrowing. The skip covers the running child under a held Go driver lock, the template default driver. The other unchanged states keep their probe passes in this run.
  Follow-up work outside the run, filed as the board note dobby-pass-wave-followup-5af1cb (Skip probe passes for llm-driven running and spent-halted children).
<!-- /lym:ruling arbiter-r1-5af1cb -->

<!-- lym:ruling arbiter-r2-3f8dc3 -->
- Ruled by arbiter on 2026-12-18, on finding F1, at round 2 at Code-Bouncer of run dobby-pass-wave-cpu: Accept the gap, as ruling arbiter-r1-004f87 does. The per-hour figure for process starts and CPU is measured after deploy under board note dobby-pass-wave-followup-004f87, and the run neither waits for it nor delivers it.
<!-- /lym:ruling arbiter-r2-3f8dc3 -->

<!-- lym:ruling arbiter-r2-1208c0 -->
- Ruled by arbiter on 2026-12-18, on finding F2, at round 2 at Code-Bouncer of run dobby-pass-wave-cpu: Accept the narrowing, as ruling arbiter-r1-5af1cb does. The skip covers the running child under a held Go driver lock, and the llm-driven and spent-halted states stay under board note dobby-pass-wave-followup-5af1cb.
<!-- /lym:ruling arbiter-r2-1208c0 -->
