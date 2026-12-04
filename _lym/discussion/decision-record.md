## Goal

```markdown
## Seen (2026-12-04, farm-dotnet-warm-tree measurement on lym-csharp)

A tier2 .NET run on the farm (septim) restores the source projects but fails to restore the three test projects offline:
`NU1301` names api.nuget.org as unreachable, so a package the test projects need is not among the packages the farm run was sent.
The same run passes locally, 138 of 138.

## Idea

Find which packages the test projects' restore needs that the farm's package set leaves out, such as test SDK and adapter packages pulled in by `Microsoft.NET.Test.Sdk`,
and make the package set the hub sends cover every project the tier builds, test projects included.
Prove it with a tier2 `--host farm` run on lym-csharp that restores offline and passes.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class design, severity BLOCKING, open in rounds 1)
  - F3 (class decision, severity MEDIUM, open in rounds 1)
  - goal-farm-proof-run-not-made (class decision, severity MEDIUM, open in rounds 1)
  - lock-file-projects-send-unread-lower-bounds (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
