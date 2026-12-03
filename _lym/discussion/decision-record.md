## Goal

```markdown
## Seen (2026-12-03)

The OSL46 hubs are .NET repositories with NuGet packages, and `farm-language-seam` was built so they can use a farm.
No real .NET hub has yet run a gate tier on the farm.

## Idea

A trial, run as darn with profile `research`:
the `lym-csharp` hub on neve runs one of its gate tiers on Septim's farm and the same tier locally.
The report gives, per side, the wall time, the time spent sending packages, the restore and build times and the test results,
and says whether the farm's results match the local ones.
Its outcome decides whether `farm-dotnet-warm-tree` is built.

Run cap: two farm runs (cold cache, then warm) and two local runs of one tier, plus one rerun of a run that fails for a reason outside the trial.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-03): Leave for the trial's measurements

Decision: The writer may make the four planned lym gate test calls in lym-csharp/dotnet, tier0 --all --no-carry: two on --host farm (cold, then warm) and two on --host local, one at a time in the foreground, plus at most one rerun of a run that fails for a reason outside the trial. The orch sets up lym-csharp's farm pairing; the writer edits no config of that hub.

Rationale: The operator released the trial under project farm-dotnet-proof; the run cap in the entry's body is the bound.

### Added after Discussion (parent, 2026-12-03): A self-building tier for the farm calls

Decision: farmRoute keeps every shared_build tier off the farm, and lym-csharp's tier0 and tier1 both use the shared build. The orch added a manual tier2 to lym-csharp: tier0's filter with shared_build false and a command that builds itself. The remaining runs are tier2 --host farm cold, tier2 --host farm warm and one tier2 --host local, one at a time; no other rerun. The report keeps call (a) as the finding that a shared_build tier stays local with no notice.

Rationale: Without a self-building tier the trial gives no farm figures; one extra local run of the same tier makes the comparison fair. tier0 stays as it is, so the hub's normal gates are unchanged.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - dotnet-denial-cause-placed-untraced (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
