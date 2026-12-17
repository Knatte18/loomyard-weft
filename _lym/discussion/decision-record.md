## Goal

```markdown
Every test rule judges only the tests a diff adds or changes, so tests already in the tree are never revised, and the gates have grown heavy again.
`internal/fabricengine` ran its full suite in under 20 s after the restructuring, down from about 2.5 min, and now runs over 60 s in a whole-tree finalize call on Neve.

Take the heaviest packages, `internal/fabricengine` first, ranked by their package times in the tier run records and `lym gate report`.
In each, merge narrow tests into broad ones, drop tests whose coverage another test already holds, and move slow tests to a later tier, as `PATTERN-test-speed` asks.
The run stops once `internal/fabricengine` runs within 30 s on Neve and the next two heaviest packages within the 60 s budget.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-17): Prune only; the host confinement change is its own task

Decision: Take (b), not (a). This run keeps to merge, drop and move-to-later-tier, and does not restructure the fabricengine host tests to run in parallel. It finishes the pruning in hand, measures, and lands; fabricengine within 30 s is no longer this run's bar. The parent files the production change, one host step reusing one tenter confinement, as its own entry in gate-speed. Leave granted for three one-at-a-time foreground calls, no repeats: lym gate test --host local --tier 2 for ./internal/fabricengine, ./internal/creelcli and ./internal/gatecli.

Rationale: The serial tenter chain (HostMerge, HostGitRequest, HostGit) sets a floor of about 60 s that pruning cannot pass; parallelising it is fragile under process-wide HOME, XDG_STATE_HOME, PATH and gitexec.StopReflogs. The operator judged this task too big for one darn: the cuts go as a series of smaller tasks.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F2 (class decision, severity MEDIUM, open in rounds 1)
  - gatecli-over-60s-bar-unexempted (class decision, severity MEDIUM, open in rounds 1)
  - tented-merge-answer-assertions-dropped (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-e53fa5 -->
- Ruled by arbiter on 2026-12-17, on finding F2, at round 1 at Code-Bouncer of run test-prune-heavy-packages: Accept internal/gatecli over the 60 s bar for this run; the parent's 2026-12-17 entry (finish the pruning in hand, measure, land; the cuts go as smaller tasks) reaches that bar as well as the 30 s bar of internal/fabricengine.
  Follow-up work outside the run, filed as the board note test-prune-heavy-followup-e53fa5 (Prune internal/gatecli to within 60 s).
<!-- /lym:ruling arbiter-r1-e53fa5 -->
