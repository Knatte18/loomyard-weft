## Goal

```markdown
## Seen (2026-12-04, Finalize verify on main)

Every whole `finalize` tier2 run went through `placeTier` (0.65–1.5 s between `wait_start` and `slots_held`, against 3–7 ms for a barred tier4) and `gateslot.ChooseMachine` placed it on Neve.
By the run records the farm's tier2 figure is about 7 s (Septim's targeted runs) against about 350 s here, so the pick should be the farm unless the farm's queue report showed a wait over five minutes.
That report was recorded nowhere, so the cause is unknown.

`finalize-tiers-off-farm` now writes each run's placement into its run record (`placement.choice`: both finishes, run times, waits, both queues) and logs it to the trace as `gate test: tier run placed`.

## Idea

- Read the `placement` of the next whole Finalize tier2 records that stayed local, and find what made the farm's finish the later one.
- Fix the chooser at that cause, with a `ChooseMachine` row for it.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-04): Diagnose from code

Decision: Option (b): diagnose ChooseMachine from code and from any placement or gate report records written before 2026-12-04 09:02 +0100, and fix each cause you can show with a ChooseMachine row that fails before the fix. Do not wait for new records and do not change gate.tiers.tier2.farm. Aim: with tier2.farm true, a whole Finalize tier2 run picks the farm unless the farm is down or busier than Neve.

Rationale: The orch, not the operator, set tier2.farm false to hold tier2 on Neve until farm-only-test-failures reaches production; it goes back to true after the next production update, and the chooser must then send whole Finalize tier2 runs to Septim as the operator wants.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - any-key-fallback-mirror-lockout (class design, severity MEDIUM, open in rounds 1)
  - summary-cause-claims-contradict-run-log (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
