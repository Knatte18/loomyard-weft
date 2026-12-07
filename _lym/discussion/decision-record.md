## Goal

```markdown
## What was seen

`docs/research/speed/test-speed-remeasure-2026-12-07/report.md` measured `internal/loomcli` at tier1
at 25.1 and 25.0 s before the test-speed changes and 25.9 and 28.7 s after, against a target of 15 s:
the earlier cut (`7a25dac71`) lowered its tier2 time but not its tier1 time.

## Work

- Find where `internal/loomcli`'s tier1 tests spend their time: per test, rig setup against the run itself.
- Cut it as `internal/fabricengine` was cut: move the decisions tier1 tests drive through live rigs into I/O-free code tested as tier0 rows,
  share one rig across the tests that need one, and keep only a few broad tests for what a live rig alone shows.
- Measure on the final commit with `lym gate test --wait --no-carry --host local --tier 1 ./internal/loomcli -- -count=1 -v`,
  two runs against the base and two after, back to back, and give both in the change description.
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
  - F3 (class decision, severity LOW, open in rounds 1)
  - cut-skips-named-methods (class decision, severity MEDIUM, open in rounds 1)
  - no-per-test-setup-run-split (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling parent-106617 -->
- Ruled by parent on 2026-12-07, on finding F1: accept the departure: 7a25dac71 already moved the queued-Finalize and parent-push decisions into tier0 rows, and the split flows over hub copies stand in for one shared rig
<!-- /lym:ruling parent-106617 -->

<!-- lym:ruling parent-1fb546 -->
- Ruled by parent on 2026-12-07, on finding F3: accept the measurements as they stand, with the per-scenario evidence; the change description says the package-level cut is not shown
<!-- /lym:ruling parent-1fb546 -->

<!-- lym:ruling arbiter-r1-7a9bdb -->
- Ruled by arbiter on 2026-12-07, on finding F1, at round 1 at Code-Bouncer of run loomcli-tier1-speed: Keep the change. The departure from the entry's named methods is accepted: 7a25dac71 already moved the decisions into tier0 rows, the measured time was waits and serial chains, and each split flow still shares one hub across its phases.
<!-- /lym:ruling arbiter-r1-7a9bdb -->

<!-- lym:ruling arbiter-r1-4f9a06 -->
- Ruled by arbiter on 2026-12-07, on finding F3, at round 1 at Code-Bouncer of run loomcli-tier1-speed: Accept the measurements as they stand. The per-scenario cut from 7.3 s to 0.4-1.8 s is shown; the package-level figure against the 15 s target is left to a quiet-machine re-measure.
  Follow-up work outside the run, filed as the board note loomcli-tier1-sp-followup-4f9a06 (Re-measure internal/loomcli tier1 on a quiet machine).
<!-- /lym:ruling arbiter-r1-4f9a06 -->
