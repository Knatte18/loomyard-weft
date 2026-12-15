---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The proposed read through env.reader was replaced by a fresh reader per read, so no per-path cache can serve a stale HEAD; a HEAD that cannot be read counts as no move, so the new reads add no failure to the pull."
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
---

## Changes

- F1 (`internal/fabricengine/hostrecords.go`): `runHostRecordsPull` returns nil with nothing moved when the upstream tip is an ancestor of the branch tip.
  The refusal now names a diverged branch.
  The doc comment and `pattern/PATTERN-tent-git-writes.md` say the same.
- F2 (`internal/fabricengine/hubpull.go`): `runBoardPull` also sets `Grew` when the board's HEAD moved across the pull.
  Fixed differently: it reads HEAD through a fresh `snapshotReader` each time, and an unreadable HEAD counts as no move.
  The first form, with the read failing the side, was challenged by two self-check forks and replaced.
- F3 (`internal/fabricengine/boltpushretry.go`, `pushclassified.go`, `bolt.go`, `pattern/PATTERN-tent-git-writes.md`):
  `retryBoltPush` asks the host for the board pull in place of its fetch and replay inside a tent, and defers when the host skips.
  The push still runs in process.
  The function moved to its own file, because `pushclassified.go` passed its line ratchet; the entry in `cmd/lym/filelength_test.go` is lowered to the file's new length.
  The `Bolt.PushRecorded` doc comment and the pattern entry name the tented retry.
  Unverified, as the review said: whether a tented push reaches the retry before the tent's network exits refuse it.
  The route is harmless if it never does.
- F4 (`internal/fabricengine/broadhostgitrequest_linux_test.go`): the subtest `ARecordsPullFastForwardsTheRecordsBranchAndKeepsUncommittedFiles` gained two assertions, with no new test.
  A pull over an uncommitted change to a path the upstream commit also changes is refused, leaves the tip where it was and keeps the change.
  A pull of a branch ahead of its upstream succeeds and moves nothing.
  Red-checked in tier 1: with the up-to-date check disabled, the ahead case failed at its refusal; with the undo of the branch move disabled, the refused pull failed on the moved tip.
  Both breaks were restored and `git diff` showed only the intended changes.
- F5 (`internal/fabricengine/hostrecords.go`): the error after a failed `ReadTreeMove` names a failed move of the index and worktree with nothing moved, carries the cause, and names committing or dropping a change the cause names, or running the verb again, as the way forward.
- F6 (`_lym/landing/summary.md`): `**Blast radius:** tent`; `lym loom validate-description` passes.
  The file sits under `_lym` and is not part of a commit.

Gate: `lym gate test --guards ./internal/fabricengine` is green after the last edit.
The tier 1 run of `TestHostGitRequest_ActsOnTheOwnBranchFromItsFacts` was green before the red-check.
Commits: F2 first, then F1, F3, F4 and F5 together because they share `hostrecords.go`, the test and the pattern entry, then the self-check fix to F2 and the `PushRecorded` doc.

## Self-check

- fix-code-correctness, MEDIUM: the HEAD pre-read in `runBoardPull` can fail a pull that used to succeed. Fixed as proposed (an unreadable HEAD counts as no move).
- fix-code-correctness, LOW: a failed HEAD read after a successful pull reports the pull as failed. Fixed by the same change.
- fix-code-consistency, LOW: the `Bolt.PushRecorded` doc comment did not name the tented retry. Fixed.
- fix-proposal, LOW: the HEAD reads add a failure to the hub pull. Merged with the two above; fixed by the same change.

All three forks returned a report.

## Disputed

None.

## Deferred

None.

## Rulings

None.
