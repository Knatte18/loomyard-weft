## Goal

```markdown
Imported from [issue #316](https://github.com/Knatte18/loomyard/issues/316).

Seen: after a hard crash, the task branch tip commit and four other loose objects in the prime's .git were empty files. lym batten run <slug> answered 'origin is unreachable, so the catch-up acted on no run' on every try, though every remote answered git ls-remote in about one second. lym beam status showed the real cause: runpusher's git rev-list failed with 'object file ... is empty'. Workaround: move the task branch to the last intact commit with git update-ref, delete the empty objects, git reset to rebuild the index, then lym batten run. Expected: batten reports the git error it hit (corrupt object, bad revision) instead of naming origin, and points at the corrupt ref.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - bolt-pull-reports-local-failure-as-unreachable-origin (class scope, severity MEDIUM, open in rounds 1)
  - records-fetch-failure-path-and-sentinel-untested (class design, severity MEDIUM, open in rounds 1)
  - stalled-fetch-classed-as-local-failure (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
