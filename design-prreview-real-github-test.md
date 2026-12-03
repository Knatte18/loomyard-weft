# A network-tier test runs the PR-review verb against real GitHub when its code changes

`prreview-real-github-test` · Task · enhancement, fabric, shuttle, gate · running · Code-Burler-Review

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
