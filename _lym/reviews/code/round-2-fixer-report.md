---
dispositions:
  - id: F1
    disposition: fixed
---

## What changed

F1 is fixed in two commits.

Commit `4a8d6d3eb` carries the reviewer's four steps:

- `inspectPair`, `weftBranchExists` and `localBranchExists` take the reader first.
  Callers with a reader in scope pass it: remove's `FieldPair` and `FieldRemovedPair`, the settle's `FieldSettle`, and add's `readBranches`.
  Callers with none pass `newSnapshotReader(l.HubPath, nil)`: `PairParts`, `resolveAddParent`, `runPairBranch`, `RecordsBranchLive`, `resolveWeftBranch` and `pairHasLocalPart`.
- `snapshotReader.branchTip` is now `refTip(dir, ref)` over the full ref name, with a missing ref as an empty SHA.
  `originTargets` reads the tracking refs through it, and `judgeBranch` reads the local tip through `branchTip` and still fails on an absent branch with an `ErrRefNotFound`-wrapped error.
  `originjudge.go` passes the reader built in `reconcileReader.reader`, and `DropLocal` passes a fresh one.
- `snapshotReader.headRef(dir)` reads HEAD in process on files storage and otherwise through the new `gitrepo.HeadBranchThroughGit`.
  That method runs `git symbolic-ref -q HEAD` and reads exit code 1 as a detached HEAD.
  It is pinned in `gitrepoPinnedRunBoundMethods` in `cmd/lym/gitrepoboundary_test.go`.
  `readHead`, `resolveAddParent`, `readBranchFrom` (now `readBranchFrom(reader, dir)`, used by checkout, reconcile and `readBranch`) and `ReadDetachState` use `headRef`.

Commit `c68c33a25` follows the self-check:

- `snapshotReader.headCommit(dir)` reads the HEAD commit in process on files storage and otherwise through git, and answers `gitrepo.ErrNoCommits` for an unborn branch.
  `readHead`, `resolveAddParent`, `ReadDetachState` and `takeoverLanding.readBranch` use it.
  This settles the review's unverified point: on a non-files repository go-git's `CurrentSHA` fails, and with `headRef` now succeeding `readHead` would have read an unborn branch as born.
- The other ref reads of the moved verbs that the self-check found moved onto the reader:
  `recordTrailerSHA`, `setAsideWeftTip` and `deleteWarpBranch` in remove.go;
  `clearStalePushFailures`; the local-tip read in `probeLiveLocalWeft`;
  the tracking-ref reads in `originRecordsTip` and `readCodeTipAt`; and `markedBranchTip`.
- The stale header sentence of weftwiring.go names the reader.

Tests changed or added:

- `TestHeadBranchThroughGit` (tier 1, `internal/gitrepo/gitreads_integration_test.go`) covers a branch, a detached HEAD and an unborn branch.
  Red-checked: with the exit-code match broken to `ExitCode == 99` it failed with `Detached: HeadBranchThroughGit() = ("", false, ... exit 1)`.
  The restore left `git diff` empty.
- `TestSnapshotReader_ReadsARefsNotFilesRepositoryThroughGit` (tier 1, `internal/fabricengine/snapshotread_reftable_test.go`) walks a reftable repository from an unborn branch to a commit and a detached HEAD through `branchTip`, `headRef` and `headCommit`.
  It runs git through `gitexec`, so it adds no fixture builder call to the package's capped count.
  Red-checked: with the unborn branch of `headCommit` returning no error it failed with `HeadCommit() on an unborn branch error = <nil>; want ErrNoCommits`.
  The restore left `git diff` empty.

A later gate flagged two comments in `snapshotread_reftable_test.go`, first as over-long and then as wrapped mid-sentence.
Each is now rewritten as whole sentences, one per line, with no change to the code.

Gate: `lym gate test` over `./internal/gitrepo ./internal/fabricengine ./internal/loomcli ./cmd/lym` passed at tiers 0, 1 and 2.

Not changed, outside the moved verbs: `cleanup.go`, `mergeguards.go`, `landing.go`, `clone.go`, `boardweft.go` and `parenttips.go` still open their own handles for ref and HEAD reads.

## Self-check

- fix-code-correctness, MEDIUM: `readHead` reads an unborn branch as born on a non-files repository. Fixed (`headCommit`, commit `c68c33a25`).
- fix-code-correctness, LOW note: `headRef` adds a `ListWorktrees` failure mode on bare or non-repository directories. No change: fixed as proposed, since the review specifies this design, `branchTip` carries the same check, and the fork found no caller that breaks.
- fix-consistency, LOW: weftwiring.go header sentence stale. Fixed.
- fix-consistency, LOW: twins left on go-git reads in remove.go, `clearStalePushFailures`, remoteleftover.go and detach.go. Fixed.
- fix-consistency, LOW: `landing.go:128` and `clone.go:297` still call `HeadRef`. No change: fixed as proposed; they are not reads of a moved verb, and the fork rated them not findings.
- fix-proposal, LOW: same as the code-correctness note on `headRef`. No change, same reason.
- fix-proposal, LOW: `recordTrailerSHA`'s tip read bypasses the fallback. Fixed.
- fix-affected-set, LOW: `originreconcileended.go:204`. Fixed.
- fix-affected-set, LOW: `remoteleftover.go:189` and `originreads.go:60,180`. Fixed.
- fix-affected-set, not findings: the remaining sites in `cleanup.go`, `mergeguards.go`, `landing.go`, `clone.go`, `boardweft.go` and `parenttips.go`. No change, same reason as above.
- No fork returned no report.

## Disputed

None.

## Deferred

None.

## Rulings

None.
