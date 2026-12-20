---
dispositions:
  - id: F1
    disposition: fixed
  - id: F4
    disposition: fixed
---

# Round 1 fixer-report

## Changes

Commit `031715aaf` (F1, F4):

- F1: when the lock wait runs out, `Renderer.read` (`internal/heddleengine/render.go`) reads the layers again without the lock and keeps them when that read succeeds.
  The docs of `read` and `Render` say so, and so does the change description.
  The refusal assertions in `TestRender` and the CLI flow now run over an undecodable `heddle.json`, and the CLI step is renamed.
  A blank store renders after the wait.
- F4: with the lock held, `TestRender` renders over a whole override file with the setting on and checks the override text.
  The fix's unverified fact: `writeHeddleConfig` already sets `heddle.yaml` in the fixture.

Commit `42650ba78` (self-check fixes):

- The refusal names the failed read's cause.
- `read`'s doc says one read cannot tell a lasting absent or blank file from one caught in mid-move.
- `ReadWaitsForTheBoltLock` also asserts that an absent override file with the setting on waits for the lock.
- The held-lock subtest is renamed to `HeldBoltLockFailsOnlyARenderWhoseStoreDoesNotRead`, and `requireFinished`'s timeout message no longer claims a release.

Red-checks, each run through the gate, failed with the code broken and the code was restored:

- Post-wait read removed: `TestRender`'s held-lock subtest refused over the blank store.
- `overridesWhole` negated: the same subtest timed out on the render over the whole override file.
- Refusal replaced by an empty success: that subtest got no error over the undecodable store,
  and `TestHeddleCLI`'s refusal step got exit 0.
- `overridesWhole` dropped: `ReadWaitsForTheBoltLock` finished while the lock was held.
- Cause dropped from the refusal: the held-lock subtest did not find the decode failure.

## Self-check

- fix-code-correctness, LOW, timeout message names a release that never happens: fixed.
- fix-code-correctness, LOW, dropping `overridesWhole` breaks no test: fixed.
- fix-code-consistency, LOW, subtest name no longer matches its assertions: fixed.
  The `Loosened-Check` trailer of `031715aaf` cites the old name, `HeldBoltLockFailsOnlyARenderWhoseStoreIsNotWhole`.
- fix-proposal, LOW, one post-wait read does not establish a lasting state: fixed differently.
  The doc and the change description now state the limit.
  The window itself stays: closing it needs a lock that every rewrite of the Bolt working tree holds, which is F2's second choice.
- fix-proposal, LOW, the refusal drops the read's error and says the file was not read: fixed.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
