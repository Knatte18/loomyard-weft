---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

## Changes

- F1: `checkHostGit` (`internal/shuttleengine/tenterreach.go`) now names the failed check in its wrapper, not the policy as the cause.
  Its doc comment matches.
- F2: `checkHostGit` returns nil when `dotgit.Read(worktreeRoot)` fails with `dotgit.ErrNotRepository`, and its doc comment names that start as unchecked.
  The finding's unverified fact, that no production start in a hub runs from a worktree root with no git data, stays unverified.
  The change does not depend on it: it lets such a start go on, as `tentGuards` does.
  The comment on the hub fixture in `tentingrestart_test.go` and a design decision in the change description follow the change.
  No test row was added, since the finding is not a coverage gap.
- F3: the `RevivalWrap` and `launchWithTenter` doc comments list the host git policy refusal.
- No test was added and no assertion changed, so there was nothing to red-check.

## Self-check

- fix-code-correctness, MEDIUM, refusal statements leave out the no-checkout exemption: fixed.
- fix-code-consistency 1, LOW, the same statements: fixed.
- fix-code-consistency 2, LOW, the package doc's `RevivalWrap` section omits the refusal: fixed.
- fix-proposal 1, MEDIUM, the same statements: fixed.
- fix-proposal 2, LOW, the F3 sentences leave out both exemptions: fixed.

## Disputed

## Deferred

## Rulings
