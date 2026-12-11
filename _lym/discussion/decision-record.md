## Goal

```markdown
Three dobby engine bugs in `internal/dobbyengine`, each with a one-line fix.

## A failed board-tidy notice aborts every dobby tick until an orch appears

`internal/dobbyengine/loop.go:928-930` returns the error of `tidyStep` from `tick`,
and `settleTidy` (`tidy.go:369-371`, `:384-386`) returns an error when its `Notice` fails;
the hub wiring `requirePosted` (`internal/beamcli/dobbydeps.go:129-137`) turns "no orch strand recorded" into such an error.

With a tidy report written and no orch live, every tick returns before the intake step, `landBeams`,
the `deps.Tick` hook that ticks the autonomy module, and `d.owesAll = false`.
A beam flagged ready never gets its landing request, the autonomy module goes stale,
and with `owesAll` left true `planPass` sees a start trigger on every tick and spawns full passes again.
The describe step beside it logs its error and goes on.

Fix: log the tidy step failure once per episode, as the describe step does, instead of returning it.

## A beam whose parent another machine owns never lands after the adopt its notice asks for

`internal/dobbyengine/land.go:125-131`: when a ready beam's parent is owned by another machine the dobby posts a notice asking for `lym adopt`,
recorded through `postLandNotice` with an empty `LandState`.
`recordLand` (`land.go:185-193`) treats a step that is neither refused nor a review wait as closing the episode,
and `land.go:125` returns early for a closed episode.

After the operator adopts the parent the reading passes with no owner,
but the closed step stops the dobby from ever asking for the landing;
the beam waits until its ready flag drops and is set again, which `lym beam ready` cannot do since the flag is final.
A refusal from `Land` itself stays open and retries.

Fix: record the owned-elsewhere notice as an open step, like a refusal.

## A run-watch line dropped after three failed posts hides its stop for good

`internal/dobbyengine/runwatch.go:188` records the reading as `watch.Last` before the line is posted,
and `:377-380` drops the line after three failed posts, one probe apart.
The same stop then compares equal to `watch.Last` on every later tick and is never owed again.

A creel or orch outage of three probe intervals hides a halted run from the orch until the run changes again.

Fix: restore the previous reading as `watch.Last` when a line is dropped.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - age-dropped-watch-line-hides-stop (class design, severity MEDIUM, open in rounds 1)
  - dropped-line-test-misses-prior-running-reading (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
