## Goal

```markdown
## Idea

The farm keeps one working tree per hub, with its `obj/` and `bin/` directories, so a .NET tier run builds incrementally instead of from scratch.

## Why it is apart

`farm-language-seam` split it off: it is a performance step independent of correctness,
and it touches the run-directory lifecycle and the tree store, the riskiest farm code.
The seam has landed (`17b00ba3a`).
Measure a cold .NET tier run on the farm first, and build this only if the build time dominates.

## Trial result (2026-12-03, farm-dotnet-live-trial)

The live trial (`docs/research/farm-dotnet-live-trial.md`) has landed, but no farm run ran a test, so no farm build time was measured.
It found two faults: `dotnet` does not start on the farm (`farm-dotnet-exec-denied`), and a `shared_build` tier never reaches the farm.
`farm-host-silent-local` has since landed (`3a2f0a419`): a call that asks for the farm now prints why such a tier stays local,
but a shared build still does not run on the farm.
The trial's second warm run sent no packages and almost no tree, so the farm already kept both between runs;
re-measure the build time once a .NET tier runs on the farm before building this.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-04): Measurement calls

Decision: (a): three calls, one at a time, foreground, --host on each, from lym-csharp's dotnet directory on Neve: tier2 --host farm cold, tier2 --host farm warm on the same tree, tier2 --host local. Read restore, build and test time from the run logs. The calls only read that checkout: no edit, commit or board write there. Build the warm tree only if build dominates the farm wall; otherwise write the stop report with the figures.

Rationale: The body's condition needs the measurement, and the system-libs fix that makes a farm .NET run possible has just landed.

### Added after Discussion (parent, 2026-12-04): Measurement calls after the farm reconnect

Decision: Call 1 stayed local because no farm was connected; the farm on septim is connected now. Run the three calls again (farm cold, farm warm, local); call 1 does not count. If the farm run fails because the installed lymfarm predates a13411626 and lacks the .NET system libraries, stop and write the stop report naming that.

Rationale: The farm had dropped its connection to the lym-csharp listener; lym gate farm start shows it connected again.

### Added after Discussion (parent, 2026-12-04): Close as no-build

Decision: (b): land the stop report with the local figures (9.1 s and 11.4 s, 138 of 138) and the farm restore failure as the reason; build no warm tree. The restore fix is its own task, farm-nuget-test-restore, whose proof run on the farm gives the .NET farm time.

Rationale: A halted run holds one of six run slots on an overloaded Neve; the measurement cannot run before the restore is fixed, and the restore fix belongs to another task.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - summary-warm-tree-gain-bound-unsupported (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
