# lym beam ready merges the beam PR at once, even when the parent's pull_request is review

`beam-ready-merges-at-once` · Note · bug, landing, batten

Imported from [issue #361](https://github.com/Knatte18/loomyard/issues/361).

## What happened

A beam's members had all landed and its pull request to the parent branch was open.
The operator wrote, in their language, "the beam is done and can start its landing", meaning: the landing may begin, and the beam's pull request waits for them to review it.
The orch ran `lym beam ready <beam>`.
The beam's dobby landed the beam at once: it squash-merged the beam's pull request on GitHub, with the operator's credentials and no review, before the operator had looked at it.

The parent (the prime) has `beam.pull_request: review`.
`landingshed.ResolvePullRequest` marks every beam's landing `MergeAtOnce`, whatever the mode: "A beam always lands by squash on GitHub with no review."

## Why this is a trap

- "Ready" reads as "ready for review", not "approved, merge now".
  Nothing in the verb's name says it merges into the parent branch.
- It breaks what `pull_request: review` means everywhere else.
  A task landing under `review` waits at its pull request until the operator approves or merges it; a beam landing into the same parent does not wait, so the parent's most consequential merge is the one with no review gate.
- An orch that relays the operator's "start the landing" has no verb that starts the landing and stops at the pull request.

## Proposal

1. When the parent's `pull_request` is `review`, `lym beam ready` opens or updates the beam's pull request and waits, as a task's landing does, until the operator approves or merges it on GitHub or ends the review on their word.
   `trail` and `off` keep today's merge at once.
2. Rename the verb, or add one, so its name says it merges, such as `lym beam land` or `lym beam approve`, and keep `ready` for "ready for review" if it stays.
3. `lym beam ready`'s help and its way-forward line state that it merges the beam's pull request into the parent at once.
