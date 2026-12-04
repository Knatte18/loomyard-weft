## Goal

```markdown
## Seen (2026-12-04, farm-nuget-test-restore Code-Bouncer round 1, F3)

`farm-nuget-test-restore` changed which packages the hub sends a farm .NET run, so test projects restore offline.
Its proof, a tier2 `--host farm` run on lym-csharp that restores offline and passes, needs the fixed hub binary in production, which a run cannot provide.

## Idea

Once production carries the fix, run tier2 `--host farm` on lym-csharp.
Check that it restores offline, `Microsoft.TestPlatform.ObjectModel` 17.12.0 included, and passes as a local run does.
Record the run in a report, and fix whatever package the hub still leaves out.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-04): Proof calls on lym-csharp

Decision: Run two calls, one at a time in the foreground, from lym-csharp/dotnet at 93bbb45: tier2 --all --host farm, then tier2 --all --host local as the reference. A package fix in this branch gets no further farm call from the run; the orch runs the proof again after the landing reaches production.

Rationale: The entry asks for this proof, which needs the production binary; a run cannot provide a fixed binary.

### Added after Discussion (parent, 2026-12-04): One more farm call after the farm connects

Decision: The orch checked lym-csharp's farm: septim is connected. Make one more call, tier2 --all --host farm from lym-csharp/dotnet; the local run at 20261204T111417Z stands as the reference.

Rationale: Call (1) fell back to Neve because no farm was connected; the proof needs a farm run.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - research-before-state-unevidenced (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
