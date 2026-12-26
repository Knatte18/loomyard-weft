## Goal

```markdown
A landing gate runs a failure once more on the same head. When that passes, the landing commit lists the test under `## Flaky test failures`, and nothing else reads those lists.

1. Read the lists in the landing commits on `main` since the last landed round of this job, or of the last 14 days when there is none.
2. Leave out each test that has since been fixed or removed.
3. Take the rest, the most frequent first, find the root cause of each and fix it. The cause may be a race in production code: then that is what to fix.
4. Never loosen an assertion, raise a time limit, add a retry or skip a test to make it pass, and never replace real behaviour with a recorded stand-in.
5. File a note for a cause too large for this run, with what was found.

The change description names each test, how often it stood in the lists, its cause and what was done. When no test is left after step 2, change nothing and say so.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - bugfix-commits-lack-root-cause-trailer (class design, severity MEDIUM, open in rounds 1)
  - kept-off-lease-expectation-unchecked (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
