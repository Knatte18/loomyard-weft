```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I traced each function and error path the diff changes.

**Cases run**

| Function or branch | Case run | Result |
|---|---|---|
| `moveWeft`, move succeeds | unwire, content move | correct |
| `moveWeft`, unwire or content move fails before the commit | undo list; a failed undo step | correct |
| `moveWeft`, failure after the commit | content move, `seams.runFail(true)`, `.lym` move after an integration | correct |
| `moveWeft`, lock directory or write lock fails | `rollback` with no lock | correct |
| `moveWeft`, integration with no recorded tip, read succeeds | unwire, read, record write, integrate | correct |
| Same, read fails or no upstream, undo succeeds | original cause returned | correct |
| Same, read fails or no upstream, an undo step fails | | **wrong (F1)** |
| `recordLymDirs`, the Lstat of the old `.lym` fails | rollback | edge difference (F2) |
| `AnchorRollback`, `NewLym` read before the restore | the restore leaves the ignored `.lym` | correct |
| `settleLymDirAfterLanding` | nothing to move, move succeeds, move fails | correct |
| `wireAtTarget`, `AnchorWireRule` | wire fails, regeneration fails | correct |
| `start`, `refusal` | no marker, empty marker, `.lym` already at the new anchor | correct |
| `resume`, `changeLanded`, `recoverUnlanded` | other target, integration with an empty tip, both `.lym` present | correct |
| `AnchorChangeKind`, `AnchorChangeLanded` | From equal to To, integration with From equal to To | correct |
| `CommitRule`, `commit` | path read error, never-committed path, secret hit (`Error()` text), nothing to commit | correct |
| Same | warp commit fails (a head reread still runs, in-process, with no git process) | correct |
| Same | head read fails, invalid tag with and without a warp commit, unborn warp | correct |
| Same | weft commit fails, correspondence write fails, lock failure | correct |
| `commitWeftLocked` | nothing staged with and without `allowEmpty`, pathspec miss | correct |
| `AppendSnapshotTrailers` | empty message, one-line subject, existing trailer block | correct |
| `ParseTrailerScanRecord`, `TrailerValue`, `TrailerCommitsOf` | empty and short records, empty value | correct |
| `RebuiltCorrespondence`, `RebuildIndex` | duplicate and missing warp SHA (no more `warpSeq` calls than before) | correct |
| `ReachableAnchor`, `readWarpAnchor` | empty list, predicate error | correct |
| `EmptyMarkerMessage`, `ShallowestHolder`, `AnchorSegmentRefusal` | root holder, tie, reserved and link | correct |
| `WeftAnchorStop`, `weftAnchorStop` | reset, nothing taken, read order | correct |
| `UnsettledMoveSource`, its message, `MoveInProgress` | rename record, empty listing, three lock states | correct |
| `RecordsNamespaceOf`, `RecordsStoreClaim`, `RecordsLayoutMessage` | no refspecs, origin missing | correct |
| `ParseOriginLayout`, `OneURLCloneRefusal`, `readLayout` | empty listing, probe needed, read error | correct |
| `WeftProbeVerdict`, `readWeftProbeField` | unborn, blank binding, read errors | correct |
| `SlugRecordsTags`, `RecordsTagOrder`, `OriginOnlyTags` | no tags, nil origin | correct |
| `UncommittedPaths`, `SetAsideTagName`, `FirstParentPositions` | short record, skip entry, empty list | correct |
| `ImportGraph`, `TestFileImports`, `Closure`, the guard helpers | cycle, missing node, no subdirectories under the three packages today | correct |

**Findings**

**F1. MEDIUM, `design`, `internal/fabricengine/anchorchange.go:463-496` (`moveWeft`).**
When the upstream read of an integration fails and an undo step then also fails, the original cause is lost.

- **Case:** a re-run of a killed integration whose record has no tip. The rule unwires, reads `FieldAnchorUpstream` (a read error, or no fetched upstream), then lists the rollback.
- **Mechanism:** the runner wrapper at lines 465-473 sets `cause` to the first error any runner returns, undo steps included. No forward action failed, so a failing restore, `.lym` move, rewire or record removal becomes `cause`.
- **Effect:** the `cause == nil && len(undo) > 0` branch at line 486 is skipped. `undoError` returns `<undo error>; undoing the change failed: <same undo error>; …`.
- **Base behaviour:** `rollback(rec, fmt.Errorf("the weft of %s has no fetched upstream to integrate", …))`, or the read error, gave `<original cause>; undoing the change failed: <undo error>; …`.
- **Impact:** this breaks D5 (same messages and error chain). The operator never learns why the integration stopped.
- **Fix:** take the cause from the undo list's `Message` or `FetchedUpstreamErr` whenever the failing action is part of the undo. For example, do not set `cause` from runners once `ActionMovePathsRestore` has started.
- **Coverage:** no row drives this. `AFailedTipReadUndoes` and `AMissingUpstreamUndoes` check only the core's action list.

**F2. NIT, `design`, `internal/fabricengine/anchorchange.go:313-321` and `internal/fabriccore/anchorchange.go:638` (`recordLymDirs`, `AnchorRollback`).**
The base rollback inspected only `.lym` under the new anchor. It now also fails the undo, and keeps the record, when inspecting `.lym` under the old anchor errors with something other than not-exist, because `recordLymDirs` returns early and sets `LymErr`.
This is reachable only on an unusual filesystem fault such as ENOTDIR or a permission error.

**Tool calls**

1. `grep` for `Refusal.Error`, `warpHeadSHA`, `CurrentSHA`, `secretpath.Describe`: their bodies were not in my context, and they decide the refusal text and whether the extra reread starts git.
2. `grep` for `restoreMovePathsToHead`, `oneRepositoryNamespace`, `RefNamespace`, `CommitResult.Committed`: callees one hop beyond the changed code.
3. `grep` for code that treats `*fabriccore.Refusal` specially: needed to check that the new error type from `Commit` changes no caller's handling. It changes none.
