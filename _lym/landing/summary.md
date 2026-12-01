# Cut fabric engine code the core already decides or duplicates

The fabric restructure moved verb rules into `internal/fabriccore` but left `internal/fabricengine` at about its old size.
This change deletes the engine code that only re-states, forwards or copies what the core already holds.
Behaviour is unchanged: errors, their wording and git effects stay as they were.

## What goes

- **Dead code:** `FirstParentCommits` and its two errors, `Fabric.CodeTreeAt`, `IsPushRejected` and `fabriccore.TrailerCommitsOf` with `LoggedCommit`.
  `Fabric.PushWeft` had only test callers, so it moves to `export_test.go`.
  `removeWeftWorktree` loses its remote-delete branch and result struct, which no caller enabled or read.
- **A rule decided twice:** the engine's own Finalize narrowing of the ended set (`finalizeEntered`, `finalizeEnteredRead`) is gone.
  `withoutFinalizeEntered` now drives the core's `NextFinalizeRead` and `LiveEnded` with the replay's existing reads, and `runReplay` takes `fabriccore.NarrowedSlugs`.
- **Forwarders:** `isOwedClass`, `pushStep`, `recordsConflictWayForward`, `joinOrNone` (now `fabriccore.JoinOrNone`), `unifyConflictPaths`, `mergeIn`, `parentHoldsTaskWork`, `pullLocked`, `dirtyDetail`, `cloneResetCommand`, `syncedToUpstreamReason`, `archiveOwnerSides`, `foreignMergeStatePresent` and `junctionNames`.
- **Structs copied field by field into core types:** `fabriccore.CloneArgs` (callers take `fabriclayout.CloneOptions`), `pairState`, `warpProbeResult`, `originLayout`, `weftBranchCheckout`, and the copies inside `remoteOutcome`.
  `SetAsideCommit` and `ReplayOutcome` become aliases of `fabriccore.ReplaySetAside` and `fabriccore.ReplayResult`, and `PullOutcome` embeds `fabriclayout.PullResult`.
  `TeardownOutcome.ArchiveSkipped` and `IntegrateOutcome.Replayed`/`.Skipped` had no production reader and are deleted.
- **Duplicated helpers merged into one each:**
  - the first-error and last-error keepers, the push-lock acquire and the upstream-state mapping;
  - the first-parent log parse, the commit-range prologue and the origin record status;
  - the junction facts read, the sibling-worktree census, the probe clone, the records-anchor reads, the ledger created stamps and the origin records tip lookup.
- **Doc narration** that restated rules the core owns, in the engine's `doc.go` and in verb doc comments.
  Each symbol keeps its contract.

## Size

Lines of the Go files in the fabric packages, from the commit before this change to this change:

| Package | Production lines | Test lines |
|---|---|---|
| `internal/fabricengine` | 35 773 → 34 976 | 48 310 → 48 336 |
| `internal/fabriccore` | 11 768 → 11 717 | 9 321 → 9 311 |
| `internal/fabriclayout` | 2 297 → 2 297 | 624 → 624 |
| `internal/fabriccli` | 4 930 → 4 930 | 7 531 → 7 531 |
| Sum | 54 768 → 53 920 | 65 786 → 65 802 |

Before the restructure the sum was 40 442 production and 65 368 test lines.

## Design decisions

- Fabric stays above its pre-restructure size.
  Getting below it needs about 14 300 production lines cut,
  while a file-by-file audit of the engine against the core found about 1 000 to 1 500 lines removable without changing behaviour.
  What remains in the engine is git reads, locks, guards, the executor and error wording.
  This change makes only the confident cuts; the uncertain ones and a deeper engine redesign are left for separate work.
- `PushWeft` moves to `export_test.go` rather than being deleted,
  since three tests push a one-repository hub's records side through it, and the production push path adds retries and failure records those tests do not pin.
- Shared trailer validation stays inline, since a helper would cost as many lines as it saves.
  `ensureWeftLockDir` stays too, since inlining it saves almost nothing across its call sites.
- Two test assertions go with the fields they read: the replayed and skipped lists in `TestIntegrateWeft` and the archive-skipped text in `TestTeardownResult`.
  The rest of each test is unchanged.

## Merge danger

**Door:** two-way
**Blast radius:** fabric
