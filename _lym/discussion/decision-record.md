## Goal

```markdown
## Seen (2026-12-04, farm-only-test-failures whole tier runs on farm:septim)

Ten Go tests skip on the farm with "dotnet is not on PATH", while a local run on Neve runs them.
The skips name their cause, so nothing passes silently, but the farm proves less than a local run.

## Idea

Give the farm runner a .NET SDK on PATH, the same version the hub's local runs use, so these tests run on the farm.
Prove it with whole `--host farm` runs of the tiers that hold them, showing none of the ten skip.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-04): Extra farm toolchains and proof runs

Decision: Build the recommended plan: a gate.farm.toolchains key listing extra languages (this hub: [dotnet]); the listener provisions each on the farm from this machine's toolchain beside the hub language's, a run gets each on PATH after the hub's toolchain with its run settings, and for dotnet the run also sends the NuGet packages the worktree's lock files name, with a committed packages.lock.json for the three test packages under internal/gatecli/testdata. Failures from the nested test farm's apt lock stay T7's (farm-test-apt-lock-denied). Proof: at most two calls after the change is committed, lym gate test --host farm --tier tier1 and --tier tier2, whole tiers, one at a time in the foreground. If those calls run the installed lym rather than this branch's build, say so in the change description and count the in-tree tests as the proof.

Rationale: SDK on PATH alone only moves the skips to a new cause; the aim is that these tests run on the farm. Whole farm tiers load Septim, not Neve.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F1 (class decision, severity LOW, open in rounds 2)
  - F2 (class decision, severity LOW, open in rounds 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
