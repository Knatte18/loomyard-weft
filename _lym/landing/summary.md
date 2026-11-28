# clone --reset passes over the lock files earlier layouts left

A hub made by an earlier binary can still hold lock files beside the files they guarded,
such as `.gitrepo-push.lock` and `board.json.swaplock` at the `_bolt` root, hidden by its git exclude.
The work check of `lym fabric clone --reset` counted them as ignored work, so a plain `--reset` was refused.
It now passes over them, and the reset replaces such a hub.

## Design decisions

- The reset skips the leftovers in its work check.
  No reconcile step removes them beforehand.
- The skipped names are the closed list `earlierLayoutLockFiles` in `internal/fabricengine/clone.go`.
  A file matches by base name at any depth, since record locks sat beside their records under `_lym`.
- The skip applies to the records store and the `_bolt` checkout only.
  In the prime code store an ignored file of a listed name still refuses the reset.
- A wholly ignored directory that holds at least one file, and only files of listed names, is skipped too.
  An empty directory, or one holding any other file, is still named as work.
  A directory's own name never gets it skipped.
- The cost: a file of a listed name that something else put in the records store or `_bolt` is removed
  by the reset without being named.

The package doc and the reset step in `tools/sandbox/SANDBOX-FABRIC-SUITE.md` state the new exception.

## To check by hand

- Confirm that a directory holding only leftover lock files no longer refuses a plain `--reset`
  (`ignoredWork` in `internal/fabricengine/clone.go`).
- Confirm that `ResetProceedsOverTheLockFilesAnEarlierLayoutLeft`, in
  `internal/fabricengine/clone_singlerepo_integration_test.go`, pins the base-name match below a store's root
  through `_lym/runs/old/settle-record.json.lock` beside a tracked record.
- The new test rows were not mutation-checked to see that they fail without the code they pin.
- The edited reset step of the fabric sandbox suite was not run.
- A plain `--reset` against a real hub made by an earlier binary was not run.

## Merge danger

**Door:** two-way
**Blast radius:** fabric
