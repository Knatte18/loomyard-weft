---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: prebuildLym now re-reads the source key after storePrebuilt and calls indexSource only when it equals the key read before the build, logging otherwise; the PrebuildLym doc says such a build is not indexed, and the row SourceEditedDuringTheBuildIsNotIndexed drives the edit through the go wrapper.
  - id: F2
    status: resolved
    answer: The attempt.Stamp line is gone from internal/farmserve/runner.go, gaterun.Attempt carries no Stamp and RunAttempt's LymBuild sets none, so a farm prebuild runs no go env, go list or hash; the change description carries the farm-builds-every-time bullet.
  - id: F3
    status: resolved
    answer: The index outcome, the report preamble and the change description now say a call that runs on this machine reads git status once, and the description says a farm-routed call reads it a second time.
  - id: F4
    status: resolved
    answer: The predicate drops only records whose first argument is env, so a stray go list record leaves three records and fails the length check; commit cbbfe3c84 carries a Loosened-Check trailer naming the test and the observed records.
  - id: F5
    status: resolved
    answer: A failed marshal or AtomicWriteBytes now removes the run's tree.json, so runRequest finds no identity and readStartTree runs git status itself; the doc comment says so.
  - id: F6
    status: resolved
    answer: PrebuiltDir in internal/gateslot/pool.go, the gateslot package doc and FarmPrebuiltDirName in internal/lymdirs/dirs.go each say the store holds an index entry per source key.
---

No new finding reaches BLOCKING, and this incremental round raises no finding below it.
Every round-1 finding is resolved, as the frontmatter says.

## Focus verdicts

- **Mid-build edit in `prebuildLym`.**
  The re-key after `storePrebuilt` closes the case F1 named: an edit that lands before `go build` reads the file and stays leaves the second key unequal, so nothing is indexed.
  The new row in `TestPrebuildLymKeyedBySource` drives that case through the wrapper, which edits `main.go` as `build` starts, then undoes the edit and expects a build.
  A residual remains, listed under Rejected; it is not BLOCKING.
- **Farm key.**
  The farm no longer sets a stamp (`internal/farmserve/runner.go` sets only `BuildFlags`, and `RunAttempt`'s `LymBuild` has no `Stamp`), so `sourceKey` returns "" at once.
  The farm pays no key cost and gets no reuse, as the change description now says.
- **`rewriteTreeIdentity` failure.**
  On a failed write the old `tree.json` is removed, `readRunFile` finds nothing, `frontTree` stays nil and `readStartTree` runs `verifytree.DirtyPaths` itself.
  A green record can then be written for untested content only if the removal fails too, which is logged; that is the bound of an unwritable run directory, not a defect of this hunk.
- **Widened record filter.**
  It drops only `env` records.
  A stray `go list` record would make three records and fail `len(records) != 2`.
  The `Loosened-Check:` trailer on cbbfe3c84 names the test and an observed cause: the stand-in's records show one env record and no list record.
- **`git status` on a farm-routed call.**
  `runTest` reads the start tree once.
  `runFarmAttempt` still calls `worktreeTree.Identity`, whose `HasUncommittedChanges` runs `git status --porcelain` a second time.
  The research index, the report preamble and the change description now limit the once-only claim to a call that runs on this machine, so the docs hold.

## Checks run

- Timed the source key's `go` runs over this worktree: `go env -json` under 0.01 s, and `go list -deps -trimpath -json=… ./cmd/lym` 0.06 s over 398 non-standard packages and 3,528 files.
  The re-key F1 added costs about that much again on a build that misses the index.
- Confirmed `pruneStore` removes every stale entry but the kept binary, so `source-` index entries and `.partial-` leftovers age out with the binaries.
- Confirmed `BuildStamp` has one production caller, `startTree.lymStamp`, so it is reachable from `main`.

## Rejected

- An edit made and undone while the build runs is still indexed: key A is read, the file changes to B, `go build` reads B, and the file returns to A before the re-key, so B's binary sits under A's key.
  It needs a revert within the few seconds of the build, such as a stash and pop; LOW, and outside an incremental round's BLOCKING bar.
- The stamp in the key comes from the start tree, read before the slot wait, while `go build` stamps HEAD as it is at build time.
  A commit made during a long slot wait therefore indexes a binary stamped with the new commit under the old commit's key.
  Only a call back on the old commit with the same content can be handed it, and only its VCS stamp is wrong; LOW, so not raised.
- A farm-routed call could take its `buildvcs.Identity` from the start tree and drop its second `git status`.
  Round 1 settled the scope by narrowing the docs (F3), and the gap is not BLOCKING, so it is not raised again.
