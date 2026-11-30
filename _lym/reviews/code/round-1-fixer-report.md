---
dispositions:
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The proposed text marked every partly dropped finding fixed-differently, which overrode the dispute and deferral rules for the rest of the fix key; the committed text keeps both open."
  - id: F4
    disposition: fixed-differently
    reason: "The proposed wording says before the round's commit, but the task-branch fix scope commits per finding or group; the committed text says before the change is committed."
---

## What changed

- F2: commit `7195d92cc` carries a `Root-Cause:` trailer naming the two defects the range removes.
- F3 (fixed differently): `contracts/stencils/burler/burler-step-fix.md` now drops the messaging part of a `fix` key and weighs the rest as any other fix.
  A finding whose remaining change is made is `fixed-differently`; one with no change left is `deferred`, unless disputed.
  Not made: the proposed sentence that gave `fixed-differently` to every such finding, since the ordered disposition rule in the same file can make the rest disputed or deferred,
  and `internal/shedadapters/bouncerverify.go` sends a BLOCKING `fixed-differently` to the verifier as a claimed fix.
  Commits `7195d92cc` and `6943cba2f`.
- F4 (fixed differently): red-check step 3 restores the code before the change is committed and uses `git diff` only where the fix-scope rules allow git.
  Not made: the proposed "before the round's commit", since the task-branch fix scope (`internal/burlerengine/prompt.go`) commits per finding or group.
  Commit `7195d92cc`.
- `_lym/landing/summary.md`: the bullet on a `fix` key that asks for a message matches the new rule; `lym loom validate-description` passes.

No test was added or changed, so there was nothing to red-check.
`lym gate test ./internal/burlerengine ./contracts/stencils` passed on tier0 after the last edit.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-affected-set: no findings.
- fix-proposal, LOW (F3's text overrides dispute and deferral for the rest of the `fix` key): fixed as proposed, in `6943cba2f`.

## Disputed

## Deferred

## Rulings
