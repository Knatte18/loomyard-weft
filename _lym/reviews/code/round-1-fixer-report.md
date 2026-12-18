---
dispositions:
  - id: F2
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The proposed one-line doc is over the line limit, and breaking it at its comma failed the comment lint as a wrapped break, so the same content is two sentences."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "The proposed sentence is over the line limit for the description, so it opens with `These are` in place of `These writes are`."
  - id: F7
    disposition: fixed
---

# Fixer report, round 1

## Changes

- **F2** (`c116c8f75`): added the row `OwnerSyncWhoseLockStaysHeldIsRetried` to the deferrals table in `internal/boardengine/ownerset_integration_test.go`.
  Red-checked through tier1: with the `ErrPushLockBusy` branch of `pushOwnerAttempt` removed, the row failed on `SetOwners() error = board: the commit was kept locally and not pushed: fabricengine: push lock busy`, and the other rows passed.
  With the branch restored, every `TestSetOwners` subtest passed.
  This settles the fact the finding named as unverified.
- **F4** (`71305ed5d`), fixed differently: rewrote the `ownerPushRetryWait` doc in `internal/boardengine/ownerset.go` as two sentences.
- **F5** (`4702413f8`): the `PassExitBoardPushDeferred` doc in `internal/dobbyengine/geometry.go` now says "past every retry".
- **F6**, fixed differently: the first paragraph of `_lym/landing/summary.md` names the ahead_of write.
- **F7**: the blast radius in `_lym/landing/summary.md` is `board`.

`lym loom validate-description` passes after the last edit of the description.

## Self-check

- fix-code-correctness, LOW (the F6 sentence is over the line limit): fixed.
- fix-code-consistency: no findings.
- fix-proposal, LOW (the same F6 sentence): fixed, merged with the correctness finding.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
