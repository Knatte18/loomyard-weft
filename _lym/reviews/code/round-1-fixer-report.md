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
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
---

# Round 1 fixer-report

## What changed

Each finding is one commit, or one commit for the findings that share a changed file.
The self-check's changes are commits of their own, since they reach files an earlier commit changed.

- F1, `internal/gitrepo/treepack.go`: `WorktreeChanges` now compares the worktree's raw bytes, kind and executable bit with the tree's entries.
  It reads the entries with `ls-tree -r -z`, hashes regular files with `hash-object --no-filters --stdin-paths`, and compares a symlink's target with its blob.
  A tree path the worktree lacks is removed, whatever the index flags say.
  Files the index or the untracked listing names and the tree lacks are changed.
  Submodule entries stay out.
  A path that `--stdin-paths` cannot carry (a newline, a carriage return or an opening double quote) is listed as changed without hashing.
  `TestWorktreeChangesAndWriteFilesTar` gained an assume-unchanged file edited in the worktree and a skip-worktree file absent from it.
  The timing of the hashing on this repository's worktree is not measured.
- F2, F3, `internal/gatecli/doc.go`: the budget re-run runs on the farm under the attempt's own lease;
  pair keeps the `--listen` host or the written host and writes it with a free port on a taken one;
  a wildcard listener has the farm dial the host name and every non-loopback address, and a listener on one address gives that address.
- F4, `farmrun_integration_linux_test.go`: `TestFarmRunSeesTheWorktree` commits `gone.txt`, deletes it from the prime's worktree and asserts the farm's tree lacks it.
  It also asserts that the farm's RAM root holds one hub's `held` list, which a whole-tree run never writes.
  The review's first route worked: the rig's RAM root path is reachable through the server's `/proc` root.
- F5, `_lym/landing/summary.md`: `**Door:** one-way`; `lym loom validate-description` reports ok.
  The file is under `_lym`, so it is not committed.
- F6, `runsession.go`, `connection.go`: `runSession.release` takes `emptied`, and `endRun` releases the directory and slots when it is false.
- F7, `treestore.go`: `treeStore` counts the checkouts in progress under `mu`.
  A failed `TakePack` or `CheckOutTree` removes the store's directory when no other checkout runs, and otherwise only its `held` list.
  `TestTreeStoreIsMadeAnewAfterAFailedCheckout` is new.
- F8, `treestore.go`, `farmwire/conn.go`, `farmattempt.go`: the bound moved to `farmwire.MaxPackBytes`, and `runFarmAttempt` sends the whole tree for a pack over it.
- F9, `farmattempt.go`, `tierrun.go`, `farmroute.go`: `tierResult.sentBase` records the base tree of a finished farm attempt.
  `followUpLease` answers with no missing modules and that base tree first in `Trees`, and the budget re-run runs under it.
  `TestFollowUpLeaseAnswersWhatTheEarlierRunLeftOnTheFarm` is new.
- F10, three file headers in `farmlisten` and `gateslot`: each names a lease and the runs under it.
- F11, `pair.go`: `runFarmPair` strips one pair of brackets from `--listen` before the port check.

## Gate repair

The gate flagged six comments in `connection.go`, `treestore.go`, `gatecli/doc.go` and `treepack.go` that wrapped mid-sentence or ran to 120 characters.
Each is now one sentence per line, with no change to its wording beyond the break.

A second gate run failed `TestGitrepoBoundary_PinnedRunCallSites`, since F1's new method `treeFiles` calls the git runner.
`treeFiles` is now in the pinned run-bound list in `cmd/lym/gitrepoboundary_test.go`.

## Red-checks

Each test below failed with the code it covers broken, and passed again once the break was restored.
`git diff` was empty after each restore.

- `TestWorktreeChangesAndWriteFilesTar`: the blob comparison replaced by one that never differs; the assume-unchanged file, the edited file and their tar entries went missing.
- `TestTreeStoreIsMadeAnewAfterAFailedCheckout`: `discardBroken` kept the store; `Stat(store)` still found it.
- `TestFarmRunSeesTheWorktree`: `removeTreePaths` given no paths; the farm's test saw `gone.txt`.
  The `held` assertion is not red-checked on its own.
- `TestFollowUpLeaseAnswersWhatTheEarlierRunLeftOnTheFarm`: `MissingModules` left as it was; every row failed.
  A break of the tree order is not checked.
- `TestEndRunKeepsTheLeaseOnlyWhenTheDirectoryWasEmptied`: `|| !emptied` removed; the not-emptied row found the lease and its slot still held.
- `TestStartRunOfALeaseTheFarmNoLongerHoldsEndsWithNoResult`: the empty run end removed; the first break hung the test until the tier's timeout, so the test now bounds its wait, and the second break failed it at once.
- `TestWorktreeChangesCountsTheExecutableBitOnlyWhileFileModeIsOn`: `trustsExecutableBit` made always true; the file-mode-off row listed `run.sh`.

## Self-check

Four forks ran; each returned a report, saved beside this file as `round-1-fixer-report.lens-<lens>.md`.

- fix-proposal, MEDIUM: a lease released for an unemptied directory leaves the caller's follow-up run waiting; fixed with my own change.
  `startRun` answers a start of a lease the farm no longer holds with an empty run end, which is not the reviewer's F6 change.
- fix-code-correctness, LOW: the same hang; fixed by that change.
- fix-code-correctness, LOW: no test pins the `!emptied` branch of `endRun`; fixed with `TestEndRunKeepsTheLeaseOnlyWhenTheDirectoryWasEmptied`.
- fix-proposal, LOW: a worktree with `core.fileMode` off lists every file as changed; fixed with my own change.
  `WorktreeChanges` leaves out the executable-bit comparison while that setting is off.
- fix-proposal, LOW: `discardBroken` wipes the store for any pack failure; disputed, see below.
- fix-code-correctness, LOW: `discardBroken` can fail a run whose grant named a tree of the wiped store; disputed, see below.
- fix-consistency: no findings.
- fix-affected-set: no findings.

## Disputed

- F7 follow-ups of the self-check, ground `every fix worse`: the premise holds, a pack failure that the caller caused wipes the store.
  A store cannot be told broken from a pack that was bad, since `repo.TakePack` returns one error for both (`internal/farmserve/treestore.go:100`, `:105`).
  Keeping the store on a failure leaves the broken store that F7 recovers from, and the cost of wiping is one full pack from the next run.
  The run that held the wiped tree falls back to a local rerun once, the exposure a trim has too.

## Deferred

None.

## Rulings

None.
