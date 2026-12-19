## Goal

```markdown
Rerun step 3 of the tenter trial on `cs` once `tent-local-tcp-blocks-vstest` has landed and its release is deployed.
The last report is `docs/research/trial-step3-rer-1b9c97-decisions.md`: `cs` was red because no .NET test ran in a tent, while `sbone` and `lyt` were green and keep tenting on.

## Steps

1. Check that the deployed lym holds the policy with `network.local_tcp: allow`.
2. Remove the cancelled run `cs-quantity-isnegative` and its pair on `cs`.
3. Turn `shuttle.tenting` on in `cs` with `lym config shuttle --layer default --set tenting=true` from its prime.
4. Run step 3 on `cs` as the earlier report did: one task, one run, no repeats.
5. If the tented tests fail again, turn `tenting` off on `cs` and record the failure.

## Report

A new report under `docs/research/` naming the outcome, any refusal or test failure text, and the load during each call.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - midrun-lym-reinstall-unnamed (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
