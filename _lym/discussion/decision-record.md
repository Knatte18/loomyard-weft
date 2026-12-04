## Goal

```markdown
## Seen (2026-12-04, a whole tier2 run on Neve)

`internal/fabriccli` takes 92 s and `internal/hubreconcile` 41 s of a 364 s tier2 run.
Their git and clone scenarios take 30–47 s each, such as `TestCommand_CloneAndReconcileOverAClonedHub`, `HubMutationScenario` and the `TestEnsure_*` tests,
each building a hub from scratch.

## Idea

Give both packages a shared hub fixture built once per package and cloned per test, as `fabricengine` got,
so each test starts from a copy instead of building its hub.
Keep every assertion; measure each package before and after on the same machine and put both numbers in the change description.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-04): Narrowed scope: the remaining fresh hub builds, measured

Decision: The entry's premise is overtaken: both packages already copy a template hub. The scope is to move fabriccli's remaining NewHub/NewOneRepoHub/CloneSecond calls to copies where a test does not need a fresh clone, and to cut the number of distinct template keys each test binary builds. TestCommand_CloneAndReconcileOverAClonedHub keeps its own bares. Every assertion stays. Measurement leave: four calls, one at a time, in the foreground: 'lym gate test --tier 2 --host local ./internal/fabriccli' and the same for ./internal/hubreconcile, once on the base and once after the change. If the measurement shows no real gain, the run reports that and changes no code.

Rationale: The writer found the template copies already landed in 8f162500a; the 30-47 s per test is template build wait and contention, so only measured changes are worth landing.

### Added after Discussion (parent, 2026-12-04): Two more fabriccli measurements against a base checkout

Decision: Leave for two more fabriccli calls, back to back: 'lym gate test --tier 2 --host local ./internal/fabriccli' on HEAD, then the same in the base checkout /home/knatte/Code/loomyard-base-e1cad7cdc (detached at e1cad7cdc, made by the parent, kept until Code-Review ends). Note the load average beside each number. If the pair still does not compare, report the numbers as they stand with the load named.

Rationale: The earlier after-call ran at load average 48 and does not compare with the base; a separate checkout keeps the task branch free of revert commits.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class decision, severity MEDIUM, open in rounds 1)
  - code-landed-without-package-gain (class decision, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
