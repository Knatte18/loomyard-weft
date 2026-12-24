## Goal

```markdown
## Operator decision (2026-12-25)

Profile `solid` gives more review than `light` on every recipe, so a darn task under `solid` gets two Code-Review rounds.
This replaces the one-round cap that `9f3c9b021` set on 2026-12-10 for darn and sampler.
The operator knows the measurement behind that cap: over eight darn runs a second round found one high defect, which round one had raised and its fixer had deferred,
and one low defect, at about a tenth of the review's cost.

## Goal

In `internal/runprofile/template.yaml`, the `darn` and `sampler` blocks climb with the profile again:

| Profile | `loom.code.max_bounces` | `loom.code.hard_max_bounces` |
| --- | --- | --- |
| `speed` | 0 | 1 |
| `light` | 1 | 2 |
| `solid` | 2 | 3 |
| `wide` | 3 | 4 |

These are the values from before the cap. `speed` and `light` already hold them.

## What stays

- The `arras` and `tapestry` blocks keep one Code-Review round: there `solid` already gives more plan review than `light`.
- `docs`, `research` and `driver` stay as they are.
- `docs/research` stays as it is: its reports say what was decided then.

## Work

- Change the values, and the template header and `internal/runprofile/doc.go`, which state one round for every profile and why.
- Search for other text that states the one-round cap, and correct it.
- Bring the tests along that `9f3c9b021` changed for the cap: the profile-reconcile tests in `internal/configcli` and `internal/hubreconcile`,
  and `internal/loomcli/riskbudget_integration_test.go`.
- A hub's own `profiles.yaml` follows through the reconcile after an upgrade, where it still holds lym's earlier value. Add nothing for that.

## Done when

`lym board profiles` shows the table's values for darn and sampler, and the tests are green.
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
  - research-preamble-outcome-stale (class decision, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-4c43d0 -->
- Ruled by arbiter on 2026-12-25, on finding F1, at round 1 at Code-Bouncer of run solid-review-rounds: Accept the gap: docs/research stays unchanged, as the board entry's operator decision of 2026-12-25 says, and the study's outcome stands as the record of what was decided on 2026-12-10.
<!-- /lym:ruling arbiter-r1-4c43d0 -->
