---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "the proposed wording says a module root in a git checkout stamps, which is false for a linked worktree, whose .git is a file that go 1.26.8 does not take as a root (cmd/go/internal/vcs/vcs.go:218, isDir true); the comment names a checkout with a .git directory instead"
  - id: F2
    disposition: fixed-differently
    reason: "the proposed ending of the sentence is applied, and its opening says the test tree has a .git directory instead of being a git checkout, for the same go condition as F1"
---

## Changes

- F1, `internal/testkit/lymbin/lymbin.go`: the doc comment of `compile` says which default builds start git and that the cost would otherwise differ by host.
  Fixed differently from the proposal, in commits `2e72a5f15` and `741f6f581`.
- F2, `_lym/landing/summary.md`: line 7 says the other host's build stamped nothing and started no git.
  Lines 5, 7 and 13 name a `.git` directory where they said "git checkout".
  Fixed differently from the proposal; `lym loom validate-description` passes.

No test was added or changed, so nothing was red-checked.
`lym gate test --guards ./internal/testkit/lymbin` passed before each commit.
That call ran the guard tests only for this target: the package holds no tier0 test, and its integration test did not run as a target.

The existing `vcs` build-info assertion in `lymbin_integration_test.go` cannot fail in a linked worktree, since go stamps nothing there.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency: no findings.
- fix-proposal, MEDIUM, `compile` comment false for a linked worktree: fixed as proposed (commit `741f6f581`, and the same wording in the summary).
