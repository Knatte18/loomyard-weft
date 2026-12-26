## Goal

```markdown
Grounds: `docs/research/energy-analyzer-study.md`, ideas 1 and 3. The operator left the choice to the orch on 2026-12-26.

## The change

1. The `numerics` lens in `internal/lenses/sets/csharp.yaml` also asks for neighbouring parameters of the same primitive type that a caller could swap,
   such as two `double` values of different meaning or unit, where a swap compiles and gives a plausible wrong number.
   It asks for judgement: a harmless pair such as `(int x, int y)` is no finding.
2. `docs/dotnet-hub.md` gets a short section on CA1502, .NET's own complexity limit:
   how a repository turns it on in `.editorconfig` with severity `error`, how it sets the threshold in `CodeMetricsConfig.txt`,
   that the first threshold is the highest value already in the repository, and that a mere warning reaches no agent.
   Turning it on is the choice of each repository's owner. Check each claim against Microsoft's documentation.
3. The report's `status` and `outcome` say what was taken over: ideas 1 and 2 (the skill lines went to the scribe repository by mail), and idea 3 as documentation.
   Ideas 4, 5 and 6 are turned down for now: the figures do not justify the check, and nobody needs the ranking or the duplicate search yet.

No lym code changes.

## Where a C# repository runs its gates

`docs/dotnet-hub.md` also says how to choose `beam.gate_host`, from `docs/research/csharp-farm-trial.md`:
`auto` for a small solution, whose tier takes seconds on the caller's own machine, and `farm` for a large one.
The trial report's `status` and `outcome` say what was decided on 2026-12-26:
this choice; the farm's cache bound stays as it is until two hubs meet it; no verb reports the sending time for now;
and a trial that needs a worktree in a sandbox hub has the orch make it.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - farm-fallback-overclaimed (class design, severity MEDIUM, open in rounds 1)
  - finalize-gate-local-sentence-too-absolute (class design, severity MEDIUM, open in rounds 1)
  - nearer-directory-build-props-hides-threshold (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
