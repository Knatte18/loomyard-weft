---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The flow test at the plain worktree was extended as proposed, but it asserts the printed bar line under --host farm instead of that a stand-in leaser gets no Request. The call runs in a helper process, and runTest builds its execution itself, so neither path takes an injected leaser. A record that shows a local run would not tell the cases apart, since with no listener a broken wiring also runs locally. The bar line names the plain worktree only when the wiring holds."
---

## Changes

- F1 (`f4cb6b524`): cut the clause "since a farm run ships the tree of a worktree of the hub" from the `farmBar` doc comment in `internal/gatecli/farmroute.go`.
  The fix's unverified fact, whether another true reason exists: none found.
  `runFarm` packs `worktreeTree{root: e.request.root}`, which in a plain worktree is the plain worktree's root,
  and the lease request's `Worktree` is documented as what the farm's queue report shows (`internal/farmwire/runmessages.go`).
- F2 (`8f4973512`): extended the plain-worktree flow in `TestGateTest_UnsetDirFollowsTheAnchor` (`internal/gatecli/test_integration_test.go`).
  The plain call now runs with the farm on and `--host farm`, and the test asserts the output line saying tier6 stays on this machine because the call runs in a plain git worktree.
  Red-checked: with `plain: plainRoot != ""` removed from `runTest`, `lym gate test --tier 1 ./internal/gatecli -- -run '^TestGateTest_UnsetDirFollowsTheAnchor$' -v` ran the test and it failed on that assertion.
  The line was restored, and `git diff` then showed only the test change.
  Tier0 and tier1 of `./internal/gatecli` passed with the change.
- Self-check (`cc7a5a116`): rewrote the comment above the farm listener start in `runTest` (`internal/gatecli/run.go`), which gave the same false reason as F1's clause.
  Tier0 of `./internal/gatecli` passed.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, LOW (the comment in `runTest` still gives the reason F1 removed): fix as proposed, in `cc7a5a116`.
- fix-proposal, LOW (same comment): fix as proposed, merged with the fix-consistency finding.
- fix-affected-set, LOW (same comment): fix as proposed, merged with the fix-consistency finding.

## Disputed

None.

## Deferred

None.

## Rulings

None.
