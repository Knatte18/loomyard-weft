## Goal

```markdown
## Seen (2026-12-02)

`pr-review-pair-verb`'s tests hand-write GitHub's answers, so a change in how GitHub answers goes unnoticed.
Code-Bouncer flagged it as a BLOCKING design finding (`prreview-tests-hand-write-github`); the operator accepted the gap to land the verb.

## Operator decision (2026-12-02)

No recordings: a replayed answer goes stale as silently as a hand-written one.
Instead, a test runs the verb against real GitHub, on a dedicated test repository, so it always meets GitHub's answers as they are.
It sits in a network tier of its own, which `Finalize` runs only when a landing touches the verb's packages:
it catches our own faults before the merge and costs nothing otherwise.
A change on GitHub's side shows at the next landing that touches the verb.
Tier3 is not used: it holds the LLM tests and runs only by hand.

## Idea

- A dedicated test repository on GitHub holding a pull request the test checks out and opens a review on.
- One test in the network tier that runs the PR-review verb's checkout and review path against it end to end.
- `Finalize` runs the network tier with the scope of the landing's touched packages, so the test runs only when the verb's code changed.
- The hand-written answers stay for the fast tiers.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-03): The real-GitHub test reads Knatte18/lym-test PR #2

Decision: The test pins Knatte18/lym-test, PR #2 from branch dummy-r2-greet, as named constants; the run creates no repository. When the PR is gone the test fails naming it, and a dedicated repository is then the operator's call. The run ships no hub config write or reconcile: the orch writes tier4 and its place in gate.gates.finalize after landing, from the change description. The read runs unauthenticated when neither GH_TOKEN nor GITHUB_TOKEN is set, so no token goes into config.

Rationale: Creating a repository is outward-facing and needs the operator; lym-test already holds a same-repo open PR. The hub-wide gate config lies outside the task's worktree.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - github-stand-ins-called-recordings (class consistency, severity MEDIUM, open in rounds 1)
  - narrowed-diff-only-loses-guard-step (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
