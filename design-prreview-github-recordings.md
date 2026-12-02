# Replay recorded GitHub answers in the PR-review verb tests

`prreview-github-recordings` · Note · enhancement, fabric, shuttle

Depends on: [`pr-review-pair-verb`](design-pr-review-pair-verb.md)

## Seen (2026-12-02)

`pr-review-pair-verb`'s tests hand-write GitHub's answers instead of replaying recordings of real GitHub.
Code-Bouncer flagged it as a BLOCKING design finding (`prreview-tests-hand-write-github`); the operator accepted the gap to land the verb.
Recording real answers needs a tier3 run against real GitHub, an outward act.

## Idea

Record GitHub's answers for the pull-request checkout and review paths once, in a tier3 run the operator approves,
and swap the hand-written answers in the tests for those recordings.
