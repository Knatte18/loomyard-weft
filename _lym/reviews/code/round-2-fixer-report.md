---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
---

## Changes

- F1: the expired branch of `stepOutcome` in `internal/orchengine/watcher.go` takes its text from `resentText`, so a role pointer sent again states the current away state.
  The docstring of `resentText` no longer says "with no id".
  `TestWatcher_ResumeSendErrorResendsOnce` is renamed to `TestWatcher_ResumePointerSentAgainStatesTheCurrentAwayState` and now expires the resent pointer while the operator is away again.
  Red-checked: with `pending.Text` put back, the test ran and failed on the new assertion, which also settles the fact the review left unverified.
  Commit `f3ab415bd`.
- F2: the help of `lym slack` and `lym slack back`, the slack entry of `docs/overview.md` and `## Known limits` of the change description state that a slash command does not end the away, and why.
  No behaviour changed.
  Commit `dc5b1312b`; the change description is a record under `_lym` and is in no commit of this round.
- From the self-check: `contracts/orchrole/orch-role.md` and `internal/slackcli/doc.go` state the same exception.

`lym loom validate-description` answered `ok` after the edit of the change description.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW: the orch role and the slackcli package doc gave the rule without the exception; fixed.
- fix-proposal: no findings.

## Disputed

## Deferred

## Handed to the parent

## Rulings
