## Goal

```markdown
## Seen (2026-12-01)

Go test time in gate runs grew over the last two weeks.
An investigation of the gate run records (`_bolt/.lym/gate/runs/*.json`, per-package `elapsed_seconds`, kept two weeks) found three packages over one minute per finalize call:

| Package | Nov 18–22, run alone | Dec 1, run alone | Dec 1, all runs |
|---|---|---|---|
| `internal/fabricengine` | 55 s | 83 s | 150 s |
| `internal/gatecli` | 58 s | 33 s | 86 s, 110–128 s since 16:00 |
| `internal/loomcli` | 61 s | 44 s | 74 s |

- `internal/gatecli` regressed on 2026-12-01: 9bcd3c373 added farm integration tests
  (`TestRunFarmAttempt` 119 s, `TestFarmRunStalledClientIsCancelled` 61 s, `TestFarmRunSeesTheWorktree` 54 s, several more at 32–38 s),
  and e088819e9's `heavytree_test.go` serializes the heavy gatecli tests.
- `internal/fabricengine` grew from 55 s to 83 s run alone; the Sketch `fabric-engine-redesign` cuts its tests.
- Discovered tests grew about 35% since 2026-11-22: tier0 30.9k to 35.1k, tier1 7.2k to 8.3k, tier2 1.0k to 1.7k.

## Idea

Cut each package over one minute in deletion-only work: merge narrow tests into broad catch-most ones and drop tests that cover a single corner,
following the operator decision recorded in `tests-broad-not-every-corner`.
Start with `internal/gatecli`'s farm integration tests, then `internal/loomcli`; `internal/fabricengine` is left to the Sketch.
Bundle packages by module into tasks, so no two parallel tasks change one package.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - read-gate-no-persist-check-dropped (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
