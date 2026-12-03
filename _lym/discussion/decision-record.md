## Goal

```markdown
## Seen (2026-12-03, farm-dotnet-live-trial)

`lym gate test --tier 0 --host farm` in the lym-csharp hub ran on the caller's machine.
`farmRoute` in `internal/gatecli/farmroute.go` keeps every tier with `shared_build` off the farm, and `--host farm` does not override that.
The gate printed nothing to say the call stayed local, and the run records carry no host.

## Idea

Refuse `--host farm` on a tier the farm cannot take, naming the reason, or at least print that the run stays local and why.
Weigh whether a shared build could run on the farm for a .NET hub, whose tiers all share one build today.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - gate-host-farm-claim-wider-than-code (class design, severity MEDIUM, open in rounds 1)
  - stays-local-line-untested (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
