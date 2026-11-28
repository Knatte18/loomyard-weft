# clone --reset passes over the lock files earlier layouts left

A hub made by an earlier binary still holds lock files beside the files they guarded,
such as `.gitrepo-push.lock` and `board.json.swaplock` at the `_bolt` root.
The exclude lines that binary wrote hide them from git, so the reset's work check saw them as ignored files.
It counted them as work and refused a plain `lym fabric clone --reset` on such a hub.
No current code writes those files, so they hold no work.

## What changes

- **Leftover lock files are skipped.**
  `internal/fabricengine/clone.go` gains `earlierLayoutLockFiles`, the lock file names earlier layouts kept in a checkout's tree:
  `.gitrepo-push.lock`, `board.lock`, `board.push.lock`, the `board.json`, `tasks.json` and `notes.json` swap locks,
  and the generation and settle record locks.
  `mayHoldWork` passes over an ignored file of one of those names in every store: the prime code store, the prime's records store and `_bolt`.
- **`_bolt`'s written list shrinks to the render manifest.**
  `board.lock` and `board.push.lock` were on it, though current code keeps those locks under `.lym/locks`.
  The new list covers them now.
- **Test.**
  A new subtest, `ResetProceedsOverTheLockFilesAnEarlierLayoutLeft` in `clone_singlerepo_integration_test.go`,
  leaves those leftovers in all three stores, ignored by exclude lines as an earlier binary wrote them,
  and asserts that a plain `--reset` replaces the hub.
  On the code before this change, that reset is refused over the leftovers.
- The `fabricengine` package doc and step F12 of `tools/sandbox/SANDBOX-FABRIC-SUITE.md` name the skipped leftovers.

## Design decisions

- **The work check skips the files; the hub is not cleaned.**
  The other way would remove the leftovers in a reconcile step.
  Skipping them changes one check and deletes nothing, and `--reset` removes the whole hub anyway.
- **A file is matched by name anywhere in a store.**
  The review-record locks sat beside their records under `_lym`, not at a checkout root, so the match takes no fixed path.
  A directory entry never matches: only a file of a listed name is skipped.
- **The list is the one the earlier exclude seeding wrote.**
  These are the names `seedWeftArtifactExcludes` added to `.git/info/exclude` before that seeding was trimmed.

## To check by hand

- On a hub still holding the leftovers, as the live loomyard hub's `_bolt` does, run `lym fabric clone --reset` with no `--discard-work`.
  It should proceed, or refuse only over other work.
- **Same name, real content.**
  An operator's own ignored file named, say, `board.lock` in the code store is now removed unnamed.
  Decide whether that is acceptable.

## Merge danger

**Door:** two-way
**Blast radius:** fabric
