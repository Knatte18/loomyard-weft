## Goal

```markdown
## Seen

Each landing deploys a new lym build on the hub at once, while the release reaches septim a few minutes later.
In that gap every farm-hosted gate call of a running run is refused with "the farm on septim takes no run of this hub: the farm runs lym build X and this hub's is build Y, and this machine holds no verified release".
The refusal reaches the weaver as a failed card or verify gate with no failing test; it holds and asks the orch, and the run stalls until someone tells it to rerun.
On 2026-12-19 this hit test-cut-loom-plan and test-cut-gate-report twice in ten minutes, after e22526669 and 2cf93d863 landed.

## Idea

When the only mismatch is a release the deploy is carrying to the farm, the gate call waits for that release to arrive and then runs, instead of refusing.
It refuses only when no deploy is in flight, or the wait passes a bound, naming the stuck deploy.
efe698cce did the same for the release gate itself; this widens it to every farm-hosted call.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - farm-update-after-signing-gets-short-grace (class design, severity MEDIUM, open in rounds 1)
  - release-wait-not-tied-to-deploy-in-flight (class scope, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
