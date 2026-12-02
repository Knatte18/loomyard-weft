# fabricengine: every verb and exported read uses the snapshot reader

Some verbs already read their snapshot through the shared `snapshotReader` in `internal/fabricengine/snapshotread.go`.
The rest of the engine's verbs now do too, and so do the exported reads that no verb runs.
Each verb's own read method or closure is deleted, along with the `snapshotRead` adapter that let a verb pass one.
`runRule` now takes the reader itself.

## What changes

- These verbs register one read per `fabriccore.Field` on a reader and pass it to `runRule`:
  pull, hub pull, bolt pull, classified push, anchored push's records-side landing, parent tips and fast-forward,
  commit, merge and its lifecycle, handover, replay, code-tip settle, anchor change and pair branch.
  The facts each verb keeps reach the snapshot through the reader's `publishing` copy.
- A field is read once a phase, and again in that phase only when an answer's `Reread` names it.
  A field asked in a later phase is read again under that phase's lock.
- Some fields are walks: the rule asks the same field again in one phase, and each ask reads the next item.
  These are cursor fields:
  - the ended-set ledger walk of pull and bolt pull;
  - hub pull's beam upstreams;
  - merge's conclude, lost-merge and landed probes;
  - replay's three finalize reads;
  - handover's owed-tip ancestry and parent-ahead reads;
  - the classified push's side read, which the rule asks before and after the lock.
- A field whose read fetches its side is asked once a phase, and again only when `Reread` names it.
  That includes a rejected push and a backoff wait.
  A fetch of one tip by SHA or by ref, such as `fetchSHAIfMissing`, is a separate read with no such bound.
- The reader gains three reads:
  - a status read that it keeps per worktree and query until the phase changes or an action list ends,
    so a worktree's status is one `git status` per side and phase;
  - `dirty`, a dirtiness check over that status read;
  - `upstream`, which reads a branch's upstream through the reader's own handles.
  `worktreeDirty` and the reader's `dirty` share one listing renderer.
- Inside the field reads, ref, `HEAD`, upstream and status reads use the reader's handle per directory instead of a fresh `gitrepo.New`.
  A repository whose ref storage is not `files` is still read through git.
- The exported reads no verb runs build a reader for the call:
  - push-owed reads: `RunCommitsAhead`, `RefusedPushStands`, `TipsOnOrigin`;
  - origin reads: `OriginRunStatus`, `OriginRunRecordsFile`, `OriginCodeTip`, `FetchedTaskBranchOnOrigin`;
  - records reads: `PairRecordsSnapshot`, `SlugRecordsTags`, `RecordsBranchFile`, `RecordsBranchHasUpstream`.
  Their helpers `localBranch`, `heldCeiling` and `originRecordsTip` become reader methods.
- The read files move:
  - `pusherreads.go` becomes `snapshotpushowed.go`;
  - `originreads.go` becomes `snapshotorigin.go`;
  - `recordsreads.go` becomes `snapshotrecords.go`;
  - the code-tree reads of `codereads.go` (`CodeDirAt`, `ExportCodeTreeAt`, `CodeFileAt`) move to `fabric.go`.
- The package doc's reader paragraph states the fetch bound, the status bound, the exported reads and the detached child.

## Design decisions

- The engine's git commands, their order and their count change.
  What a successful verb leaves is unchanged:
  - its refs, worktrees, tags, junctions and files;
  - the refusals it makes and when;
  - the error types and sentinels callers test;
  - the locks it takes;
  - the mutation record's entries.
  Some error messages change wording, where a read now goes through the reader's `upstream` or `dirty`.
- The exported names and signatures of the engine stay as they were, so no package outside `internal/fabricengine` changes.
- Merge reads its own pair state into the early or the locked facts by the phase the reader is reading,
  so a read made before the lock never decides what is mutated.
  `TestRecordsWriteLock_MergeInRecordsTheStartsLandedWhileItWaited` pins this.
  The test commits on both sides while merge-in waits on the records write lock,
  and asserts that the recorded starts are those commits.
- A detached child still builds its own reader and reads its own snapshot under its own lock.
- Some reads still open their own repository handle:
  `originNamespaceAt`, `remoteHeadTip`, `showFile`, `treeAnchor`, `ancestryBothWays`, `isAncestorOrEqual`,
  the Fabric handle's own `code` and `records` reads, and helpers kept for callers outside a field read.
  They run no `git status` and read no upstream.
  Moving every `gitrepo.New` into the reader belongs with the runner registry, which hands the reader's handles to the runners.

## To check by hand

- Read the cursor-field list against the rules in `internal/fabriccore`.
  A field registered plain that a rule re-asks in one phase with no `Reread` would answer from its earlier read.

## Merge danger

**Door:** two-way
**Blast radius:** fabric
