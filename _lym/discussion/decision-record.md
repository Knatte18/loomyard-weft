## Goal

```markdown
## Seen (2026-12-03, farm-dotnet-live-trial, a534af435)

A self-building .NET tier of the lym-csharp hub, sent to Septim's farm, ended at once with exit 127 and `sh: 1: dotnet: Permission denied`, cold and warm alike.
The tree and the NuGet packages arrived; the failure is in starting the .NET host the hub's listener sent.
The report is `docs/research/farm-dotnet-live-trial.md`.

## Idea

Find why the runner cannot execute the sent .NET distribution, such as a lost execute bit on unpack, a noexec mount of the RAM root or the runner's filter, and fix it,
with a tier2 test that runs a .NET tier through a farm server.

## Measure once it runs

Septim is on (2026-12-03). Once a .NET tier runs on the farm, time one cold and one warm farm run of the lym-csharp hub's manual `tier2` against one local run,
and add the figures to `docs/research/farm-dotnet-live-trial.md`.
`farm-dotnet-warm-tree` is decided on those figures: it is built only if the build time dominates.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-03): Farm .NET timing moves to a follow-up note

Decision: Drop the entry's 'Measure once it runs' section from this task: no timed farm or local calls and no update of docs/research/farm-dotnet-live-trial.md here. The orch files them as a note to run after this lands and the farm is updated.

Rationale: The timed calls run the hub's installed lym and Septim's farm server, which carry this fix only after it lands and the farm updates, so from this branch they would time the old code.

### Added after Discussion (parent, 2026-12-03): A kept toolchain with closed modes is repaired

Decision: When storeToolchain finds a version already kept, it also opens that distribution's modes as it does for a new one (dirs and owner-executable files 0755, others 0644), with a test, so a farm that already holds a 0700 copy, such as Septim's SDK 10.0.115, runs dotnet without a resend or hand removal.

Rationale: The fix must make dotnet start on a farm that already kept a closed copy; leaving that copy closed keeps the entry's fault on every farm that hit it.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - tier2-farm-dotnet-test-missing-without-recorded-drop (class scope, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
