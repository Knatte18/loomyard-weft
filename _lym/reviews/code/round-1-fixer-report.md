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
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
---

# Round 1 fixer report

## Changes

- **F1.** `stopAll` refuses inside a tent after the slug check and before it starts the detached stop; the beamcli package doc says so. Commit `8df7d7e63`.
- **F2.** `HubDeps` returns the prime's `ErrNoBrokerRequest` refusal and still warns on every other wiring error; the tendercli package doc names the verbs that refuse. Commit `c1b8979b5`.
- **F3.** The `PATTERN-strand-broker` bullet and its Held-by line are reworded as proposed. Commit `488fe1555`.
- **F4.** `EndSession` and `EndForCancel` refuse inside a tent as their first step. The package's tests set no tent mark, and its untagged `TestMain` unsets it. `teardown.go` sat at its file-length ratchet entry, so the busy-driver refusal builders moved to the new `internal/pairteardown/busy.go`, and the entry is removed since the file is now under the cap. Commit `eca4601de`.
- **F5.** `start` refuses inside a tent after it resolves its targets and before the reconcile. Commit `8df7d7e63`.
- **F6.** The overview names the `InProcessReed` route. Commit `e09c1592a`.
- **F7.** The `Root-Cause:` trailer is on commit `8df7d7e63`.
- **F8.** `wireLocation`'s refusal names the operation. Commit `d4806be05`.

No test was added or given a new assertion, so no red-check was run.
No test drives the new tent checks from a tented process.
F4's finding says the gone-worktree branch failed on the refused socket grant.
That was not run here, and one fork read `hasSession` as treating a tmux exit 1 as an absent session, so the old path may have reported nothing ended instead.
The refusal is right in either case.

The change description `_lym/landing/summary.md` now lists the direct tent checks and `HubDeps`'s refusal; `lym loom validate-description` passes.

Gate: `lym gate test --gate code-burler-fix` passes on the final tree (tier1: 6001 passed, 0 failed, 33 skipped; guard step: 195 passed).
One earlier run of the same tree failed outside any test: tmuxkit found a `lym loom pusher` process left running by `internal/loomcli` after `TestAwait_AheadAwaitParksMergesAndSettlesOverARealHubDriftRecap`.
The re-run passed, and no change of this round touches `internal/loomcli`.
The gate skips the file-length guard, so `TestFileLength_*` was run by itself on the F1–F8 tree and passed.
`lym loom lint-comments --base 03c507f52` passes.

## Self-check

- fix-code-correctness, MEDIUM, teardown tests would depend on the shell's `LYM_TENTED`: disputed, premise false. `internal/pairteardown/testmain_integration_test.go` carries no build tag, so its `TestMain` runs in every tier, and `tmuxkit.Main` unsets `LYM_TENTED` (`internal/testkit/tmuxkit/tmuxkit.go:620`).
- fix-code-correctness, LOW, `RemoveHandedOverPair` and `RemoveOrphanPair` act before the tent refusal: disputed, premise false. Their only production callers are the dobby's seams (`internal/beamcli/dobbydeps.go:789`, `:792`), and the dobby runs on the host.
- fix-proposal, MEDIUM, the overview's sentence contradicts the narrowed pattern rule: fixed as proposed (`f7add8d56`).
- fix-proposal, LOW, the pairteardown doc's tented pull request sentence describes an unreachable path: fixed as proposed (`72751dcfb`). `closeOpenPullRequest` keeps its tented argument as its own guard on a GitHub write.
- fix-code-consistency, LOW, the same pull request sentence: fixed, merged with the line above.
- fix-code-consistency, LOW, the change description is incomplete: fixed as proposed.
- fix-code-consistency, LOW, `pairSessionLive` and `otherPairSessions` list sessions with no tent check: fixed with an own change (`beef04ee3`). `pairSessionLive` now refuses inside a tent, which also stops a tented `lym batten cancel` before it commits a cancel intent that `EndForCancel` would then refuse to finish. `otherPairSessions` is reached only through `EndSession` and the removal that follows it, so `EndSession`'s check covers it.

## Disputed

None of the review's findings.

## Deferred

None.

## Rulings

None.
