# Refuse a missing anchor record on subdirectory-anchored hubs

On a hub anchored at a subdirectory, a new task worktree got a stray `.lym/` at its root,
and the run's `worktree-clean` check blocked on it.
The cause is inferred from the code and file timestamps, not observed:
a process, likely the pusher, resolved the worktree before its `.lym-anchor` marker was written,
took the root as the anchor and wrote there.

`Resolve`, `ResolveWorktree`, `ResolveWithin` and `ResolveInside` now return `ErrAnchorNotRecorded` for such a worktree,
with a message that gives the way forward.
This covers the pusher's resolve.

Closes #511

## Design decisions

- The order in which a pair is created is unchanged; a resolve in the window before the marker is written fails.
- The refusal applies only when the hub's prime records a subdirectory anchor.
  The prime, the Bolt checkout and a records sibling still resolve to `"."`.
- `NamedWorktree` still answers `"."` for an unrecorded worktree.
  The new `NamedWorktreeForWrite` refuses one that is on disk,
  and `DobbyGeometry`, the dobby beam directory and the driven describer use it.
- A pair with no records sibling wraps `ErrRecordsSiblingMissing` as well.
  `CodeWorktrees` leaves it out with a warning, and `PairCompleteAt` and task worktree creation report it incomplete.
- The new `ResolveForCleanup` resolves such a pair at its root, so that teardown and orphan listing can still reach it.
- `taskWorktreePresent` still reads such a pair as absent, so that the verbs behind it do not fail on the refusal.

## Limits

- A plain `lym fabric remove` of a half-made pair writes `.lym/` into the code worktree and then refuses it as dirty.
  `lym fabric remove --force` removes it.
- On a hub that still carries the older `-HUB` suffix, the refusal never fires.
- There is no separate guard in the writers under `.lym/`; they rely on the location they are given.

## To check by hand

- `NamedWorktree` writers, `internal/lymcwd/lymcwd.go`: its remaining callers still get the root
  for an unrecorded worktree on disk, so the root is not guaranteed to stay clean.
  Only the dobby paths and the driven describer were moved to `NamedWorktreeForWrite`,
  and the other callers were not all checked for writes under `.lym/`.
- Refusal message, `madeWorktreeAnchorRel` in `internal/lymcwd/lymcwd.go`: check that the way forward it gives is right
  for a missing records sibling, a blank marker and an absent marker.
  No test covers the blank-marker wording.
- No test covers the changed branches in `taskWorktreeComplete`, the orphan-pair listing, the bench-pair loop,
  the run reader, `namedDobbyBeamDir` or `drivenDescriber`.

## Merge danger

**Door:** two-way
**Blast radius:** `lymcwd`
