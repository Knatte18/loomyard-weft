# Fix gate test worktrees, report landed, drift guard, config restore

Four independent bug fixes, one commit each.

## `lym gate test` runs in a plain git worktree of a hub's repository (#379)

A git worktree made outside the hub, such as one a session creates for a subagent, has no `gate.yaml` of its own, so `lym gate test -C <dir>` refused there.
That left no sanctioned way to run tests in such a worktree.

`loadGate` now looks up the repository's main worktree, through the new `lymcwd.MainWorktreeRoot`, when the directory is in no hub.
When that main worktree belongs to a hub, the call takes the hub's gate config, slots, env and run records.
Its tiers run in the plain worktree, each in its dir under that worktree's root.
Such a call:

- runs explicit targets only, and any other scope form is refused naming explicit targets as the way forward, since the diff, card and green-record logic all read the hub worktree's own state;
- neither reads nor writes the green record, which lives in the hub worktree's wait dir;
- runs on this machine, since a farm run ships the hub worktree's tree.

A worktree whose repository belongs to no hub keeps the old behaviour and reads its own `gate.yaml`.
The gate-config loading moves from `run.go` to the new `gateload.go`, which takes `run.go` under the file-length cap and off the ratchet list.

`TestGateTest_UnsetDirFollowsTheAnchor` gains a plain-worktree step: the tiers run under the plain worktree's root, and a call with no targets is refused.

## `lym report landed` no longer blames every landing (#380)

For a tag with no index row, `ListLanded` ran the full `Compute` to join the tag to its landing commit.
With no `Since`, `Compute` judged the freshness of every fix and unmapped landing in the parent branch's whole history, blaming every file each one touched.
The listing reads only the landing's commit and time.

`Options` gains an unexported `joinOnly`, under which `judgeFreshness` rates no landing, and `ListLanded` sets it.
The kept-records listing now reads each tag's kept directory in one walk through `FilesUnderDirAtRevision`, added to `Reader`, instead of two reads per subdirectory.
`TestListLanded`'s derived-run row adds an unmapped landing with a pre-image and asserts that the listing makes no blame call.
Before the fix, that row blamed the landing's file.

## Drift judge guard: kept ask copies are not the judge's change; a resume opens a new window (#382)

Drift-Verify halted with `escalation-to-human` because the judge guard named `_lym/kept/asks/asks.json` and `ask-1.report.yaml` as the judge's edits.
Only the parent-review ask machinery writes that directory: it mirrors the live ask record and its reports on every write, whatever session the ask belongs to.
`judgeAskCopies` exempted the copies only while every added or changed ask carried the session spawn's seed and kept its place and number.
Any other ask write made both files read as the judge's change: one for another session, or a re-ask that clears an ended ask.

- The guard now exempts every file under the kept ask directory.
  `judgeAskCopies` and its helpers are gone, and the snapshot no longer copies the ask record.
  Another file under `_lym/kept` is still named.
- `resumeJudgeSession` now always restarts the session's window.
  It stamps `CheckedAt` and clears the earlier guard halt and end, where it used to do that only for a lost snapshot.
  It runs before a re-ask, so a re-ask is guarded in the new window as a respawned judge is.
  A second halt then no longer dates its changes against a window that spans both attempts, as the reported halts did, which both started at 12:40:18Z.

The `TestJudgeSnapshot` rows that named ask writes as changes are replaced:
- one row covers asks of other sessions, ended and added;
- one covers an uncommitted ask store;
- one pins that a kept record outside the ask directory is still named.

The commit lists each removed assertion as a `Loosened-Check` trailer.
A new `verify_test.go` case pins the restarted window on a resume over a kept snapshot.

## Hub reconcile keeps config written beside a failed pair commit (#378)

A local override set in a new task worktree while it was being created was gone an hour later.
`reconcileWorktree` snapshots the worktree's config files, including every absent `<module>.local.yaml`, before it writes.
When the commit then failed, it restored the whole snapshot, removing an override another process had written since, because the snapshot recorded it absent.

The walk now takes a second snapshot right after its own writes.
`ownWrites` keeps only the files the walk changed whose bytes on disk still match that snapshot, and a failed commit restores only those.
A file written beside the walk keeps its bytes, and the walk's own writes are still undone.
`TestEnsure_FailedPairCommitKeepsAConfigFileWrittenBesideTheWalk` writes a beam local override in the commit hook and fails the commit with a held index lock.
It asserts that the override survives and the walk's key move is undone.

## Design decisions

- For #379 the plain worktree takes the hub's config, slots and run records rather than reading its own `gate.yaml`, so the hub's memory and slot caps still bound its tiers.
  The narrower scope (explicit targets, local, no green record) avoids reading the hub worktree's diff, plan and green state as the plain worktree's own.
- For #382 the exemption covers the whole kept ask directory rather than attributing each write to its session.
  The code shows no writer of that directory other than the ask machinery.
  The parent-agreement entry reads the live ask record, so no edit there by hand is guarded by the snapshot either way.
  The exact failing condition of the reported halts could not be read back, since their run records were not kept.
  The fix removes every route by which lym's own ask writes are named.
- For #378 the fix keeps the restore rather than refusing `lym config --layer local` during worktree creation, since the restore was what removed the override.

## Merge danger

**Door:** two-way
**Blast radius:** drift
