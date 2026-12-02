# A tier3 test runs the PR-review verb against real GitHub

`prreview-github-recordings` · Note · enhancement, fabric, shuttle

## Seen (2026-12-02)

`pr-review-pair-verb`'s tests hand-write GitHub's answers, so a change in how GitHub answers goes unnoticed.
Code-Bouncer flagged it as a BLOCKING design finding (`prreview-tests-hand-write-github`); the operator accepted the gap to land the verb.

## Operator decision (2026-12-02)

No recordings: a replayed answer goes stale as silently as a hand-written one.
Instead, a tier3 test runs the verb against real GitHub, on a dedicated test repository, so it always meets GitHub's answers as they are.
Tier3 runs only when asked, such as before a release, since the test reaches the network.

## Idea

- A dedicated test repository on GitHub holding a pull request the test checks out and opens a review on.
- One tier3 test that runs the PR-review verb's checkout and review path against it end to end.
- The hand-written answers stay for the fast tiers.
