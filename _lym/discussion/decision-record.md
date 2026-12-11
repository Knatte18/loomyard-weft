## Goal

```markdown
## Seen

On 2026-12-11 the landing gate of `board-note-slug-path-escape` failed with no failing test.
Every test it ran passed on the farm machine septim.
Three node tests skipped with "node is not on PATH", the first being `internal/farmlisten` `TestNPMLockContract`, and the gate turned those skips into a failure.

The hub's `gate.farm.toolchains` listed `typescript`, but the loomyard repository has no `package-lock.json`.
`farmDependencies` (`internal/gatecli/farmchoice.go`) then carries no typescript dependency and only warns
that the farm run gets no dependency of a language besides the hub's.
`farmPrograms` (`internal/gatecli/farmroute.go`) still counts node as carried,
so `failOnCarriedToolSkips` fails the run on the node skips.
The orch worked around it by dropping `typescript` from the hub's `gate.farm.toolchains`.

## Idea

`farmPrograms` counts a toolchain's programs as carried only when `farmDependencies` carries that toolchain,
so a skip for a program the farm never got does not fail the gate.
A test covers a hub that lists `typescript` with no `package-lock.json`.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class decision, severity MEDIUM, open in rounds 1)
  - dependency-read-not-path-signal (class decision, severity MEDIUM, open in rounds 1)
  - farmdoc-stale-carried-toolchains (class consistency, severity MEDIUM, open in rounds 1)
  - gate-farm-doc-stale-carried-toolchains (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-8a4e8d -->
- Ruled by arbiter on 2026-12-11, on finding F1, at round 1 at Code-Bouncer of run farm-node-carried-without-lock: Keep the code: the board entry's Idea prescribes the dependency read as the carried-toolchain signal, and the gap it leaves (a readable lock with no provisioned toolchain, or a missing lock hiding a lost toolchain) is accepted for this task.
  Follow-up work outside the run, filed as the board note farm-node-carrie-followup-8a4e8d (Judge farm-carried programs from provisioned toolchains).
<!-- /lym:ruling arbiter-r1-8a4e8d -->
