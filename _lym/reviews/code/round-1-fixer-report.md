---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: The proposed single-line text was split into two sentences, because the comment linter refuses a wrapped sentence break; the content is the same.
---

## Changes

- F1, commit `83a633ce0`: `internal/testkit/lymbin/farm_integration_linux_test.go` gains a `skipRecorder` type embedding `testing.TB` whose `Skipf` records the message and then skips the embedded test.
  `TestStartRootFarm_SkipsUnderNoNewPrivs` passes it to `StartRootFarm` and checks the recorded message against the literal from the review.
  Red-checked: `TestStartRootFarm_SkipsUnderNoNewPrivs` through `lym gate test --tier 1`, with "under no_new_privs" removed from the `Skipf` message in `farm_linux.go`.
  The subtest still skipped, and the message assertion failed.
  The message is restored and `git diff` showed only the intended test change.
- F2, commit `04739ea0b`: the doc comment of `TestFarmRunOfADotnetFixtureOnARootModeFarmUnderUmask077PassesItsTests` now names the no_new_privs skip, in a sentence of its own.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal: no findings.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
