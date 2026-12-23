---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
---

# Fixer report, code round 1

## Changes

- F1 (`8adaaf00a`): the rows of `TestPushWithRetry_RetriesOnlyRetryableRefusalsUpToTheBound` that exhaust their retries now pass the error through `mapPlainPushError` and require `ErrPushRetriesExhausted`, not `ErrPushRejected`.
  Red check: with the exhausted-retry branch of `mapPlainPushError` removed, the persistent-refusal and empty-delays rows failed with `push rejected`.
- F2 (`cb27d8466`): the `IdleStore` row of `TestObjectStore_ReleaseReturnsPackIndexMemory` polls `HeadDetached` during the idle period as well as after it, and the comments say so.
  Red check: with `readGoGit` arming the idle release on every read, the row failed, with 10119624 bytes of live heap after the release against a limit of 2811072.
- F3: made the four edits to `_lym/landing/summary.md`.
- F4 (`b18116df9`): rewrote the comment on `rebaseRetryTriggers`.
- F5 (`b3c60b518`): added the blank line under the file comment in the seven files.
- F6: the blast radius line reads `gitrepo`.

The reds were run on the committed tree, the two breaks were edited back, and `git status` was then clean.

Before the commits, `lym gate test --guards ./internal/gitrepo` passed, and `lym gate test --tier tier1 ./internal/gitrepo` passed 252 of 252.
`lym loom lint-comments` and `lym loom validate-description` reported nothing.
The description edits from the self-check came after those test runs and change no code.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, MEDIUM, the reason given for the dropped clean-checkout read was false: fixed (same finding as fix-proposal MEDIUM).
- fix-code-consistency, LOW, the test-line figure was stale after the fixes: fixed, now 6,649.
- fix-code-consistency, LOW, two dropped steps were missing from the list: fixed.
- fix-proposal, MEDIUM, the reason given for the dropped clean-checkout read was false: fixed.
- fix-proposal, LOW, the description claimed more for the F1 assertion than it holds: fixed; it now says the table checks the error mapping and that no test drives a push method through a retry.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
