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

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
