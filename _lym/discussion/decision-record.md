## Goal

````markdown
Imported from [issue #475](https://github.com/Knatte18/loomyard/issues/475).

## What happened

A run halted `blocked` at Weave because the plan-level verify still failed after Weaver had spent its verify fixers.
The halt reason nevertheless opens by saying a fixer is about to take the failure:

```
the plan-level verify stopped: Weaver hands this failure to a verify fixer, which fixes it and commits; Weaver then runs the verify again. Verify gate failed (evaluation 3; the session may be re-prompted 2 time(s)). [...]; way forward: fix what the stop names, then re-step the Weave row
```

After the re-step the row halted again, this time with `(evaluation 2; the session may be re-prompted 2 time(s))` and the same opening sentence.

## Why it is abnormal

The reason is false at the moment it is shown: no fixer follows and Weaver does not run the verify again.
The "session may be re-prompted" count is equally wrong for a stopped row.
A reader, whether a driver, tackler or operator, can take it that the run is still being repaired, and nothing says the fixer ladder is exhausted.

In `internal/weaverengine`, `runVerify` renders every failure's findings with `verifyFixerWayForward` as the opening line,
and `finishRun` passes those same findings to `verifyStop` when `rung >= len(deps.Ladder)`.

## What to do

When the ladder is exhausted, build the stop cause without the fixer sentence and the re-prompt count.
State that the verify fixers are spent and how many ran, then keep the failing identities and the log location.
Cover the exhausted-ladder stop, on a first entry and on a re-entry, with a test that asserts the reason does not promise a fixer.

Provenance: peer-link-core/loom-halt.md, peer-link-core/loom-halt-2.md
````

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - log-path-clipped-from-spent-fixers-reason (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
