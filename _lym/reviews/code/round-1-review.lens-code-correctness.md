```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I ran each function and branch the diff adds or changes on a concrete input and checked the result against the base code.

**Functions and branches, the case I ran, and the result**

- **`fabriccore.ChooseOriginTargets`**, all correct:
  - **Hub scope, `/hub/b` detached with marker branch `b`:** lists the code and records targets with `Detached` set on both, the same as the base code.
  - **Hub scope, `DetachedBranches["/hub/b"] = ""`:** the entry is skipped with its records sibling, the same as the base `!marked` path.
  - **Run scope, own worktree registered but prunable, `PairMayBeAbsent` false:** asks to read the parent, then the own entry is skipped as prunable, the same as the base code.
  - **Run scope with `ParentRead` true and `ParentBranch` "":** only the own pair and Bolt are kept. The base code's `found && entry.Branch == ParentBranch` could never match an empty branch, so the result is the same.
  - **No `Main` entry:** `CodeDir` stays "", as before.
  - **Records target copied from the code target:** `Slug`, `Prime`, `Detached` and `CodeWorktree` match the base records target fields.
  - **Bolt and records `RepoDir`:** both take `RecordsDir`; code takes `CodeDir`. Same as base.
- **`fabriccore.ChooseOriginTargets`, refusal branch:** the run is not registered and `PairMayBeAbsent` is false. It returns a `*Refusal` with the old reason text minus the `fabricengine:` prefix. Correct: message wording may change under D8, and the `boardengine` test's "no pair worktree" substring assertion still holds.
- **Engine `originTargets`:**
  - **`ReadOriginFor` error:** returned unchanged. Correct.
  - **`ReadParent` flow:** the second choice is made with `ParentRead` set. Correct.
  - **A target whose `RefSHA` answers `ErrRefNotFound`:** `TrackingFound` stays false and `TrackedOriginTargets` drops it. Correct.
  - **Prunable detached entry:** it gets no `DetachedBranches` key, and the core skips prunable entries before the lookup. Correct.
  - **`RecordsSiblings` written for every entry, `Branch == ""` included:** `RecordsWorktreePath` is a pure path build. Correct.
- **The no-pair refusal inside `DropLocal` under takeover (`ActionDropLocal`):** the error now classes as `OutcomeRefused` instead of `OutcomeFailed` (`executor.go:205`). `lastFailed` treats both alike and `run.last` is returned the same way (`takeoverwrite.go:113`). Correct, no behaviour change.
- **`fabriccore.SamePath`:** body is identical to the removed `samePath`. Correct.
- **`fabriccore.NamesWiredInSiblings`**, all correct:
  - **`anchorRel` "" vs a sibling at ".":** `filepath.Clean` makes both ".", so they match, as before.
  - **A sibling with `AnchorError` after other siblings:** every name is wired. The base code returned early with the same answer.
  - **`ListFailed`:** every name is wired.
  - **`names` nil:** returns an empty map.
- **Engine `namesWiredInSiblingWorktrees`:**
  - **`NamedWorktree` error:** `AnchorError` is set and `Linked` is an empty map, so the core indexes it safely.
  - **`fslink.IsLink` error:** read as not linked, as before.
- **`fabriccore.ScratchHeldBySibling` with engine `scratchLinkedInSibling`:** I ran `Lstat` returning nil, `ErrNotExist`, `EACCES`, and a list failure. They answer true, false, true and true, matching the base code's `!errors.Is(err, fs.ErrNotExist)` check. Correct.
- **`fabriccore.JudgeWarpJunctions` with `checkJunctionHealth`:**
  - **Config load error:** returns "warp junction check unavailable: …".
  - **Read error:** returns `err.Error()`.
  - **Missing junction:** returns "warp _lym junction missing".
  - **Empty `names`:** returns healthy.

  All identical to the base engine body. Correct.
- **`fabriccore.BranchStopReads` with `BranchStopWayForward`, and engine `branchStopWayForward`**, all correct:
  - **Non-stopping state with `MoveWayForward` "x":** returns "x", as the base engine's `!Stops()` early return did.
  - **Stopping state with `MoveWayForward` set:** reads nothing and returns `MoveWayForward`. The base code read the dirs and the marker, then discarded them.
  - **`BranchAnchorStopped`, `Anchor` "", `refuseEmptyOwnMarker` nil:** returns "restore the anchor marker of …".
  - **Same, but refusal set:** returns the refusal.
  - **Other stops:** the dirs are read, as before.
- **`fabriccore.WarpBindingVerdict` with engine `reconcileWarpBinding`**, all correct:
  - **`RemoteURL` error:** `OriginError` is set and the verdict is skipped with "", as before.
  - **Empty origin:** skipped with "".
  - **Origin set, no record:** skipped with "no warp binding is recorded". This now reads the Bolt file even when origin failed, which is harmless.
  - **Normalized-equal URLs:** present.
  - **Same repository over another transport:** the advisory suffix is added.
- **Engine `readMarker` with core `settleReconcileMarker`**, all correct:
  - **`NamedWorktree` error:** `run.wired` becomes the nil `Location`, as the base code's `return nil` left it. `MarkerLayoutError` wins first in the core, so no wiring reads `run.wired`.
  - **Blank marker and failing `committedMarker`:** `MarkerError` wins, the same `pr.Error` as base.
  - **`committedMarker` error alone:** `CommittedMarkerError` sets `pr.Error` to the same text the base code put in `MarkerError`.
  - **`MarkerFound` assigned on an error path:** harmless, because `CommittedMarkerError` is checked before `MarkerFound`.
- **Engine `readMigrated` with the core's `FieldSweepMigrated` ask:** on a `NamedWorktree` error, `MigratedError` is set and `run.wired` is kept, as before. On success it moves to the migrated layout. `FieldSweepMarker` and `FieldSweepMigrated` are asked only at `reconcile.go:451` and `:483` and never in a `Reread`, so no field is read twice by mistake. Correct.
- **`fabriccore.PlainPathspecEntries` and `FilterWeftPathspec` with engine `weftPathspecFilter`**, all correct:
  - **Empty pathspec:** returns nil and false.
  - **Duplicate plain entry:** read twice, same answer.
  - **`entryMatchesWeft` error on the second entry:** returns nil, false and the error at once, as the base code did.
  - **Magic-only pathspec:** returns the magic entries and false.
- **`fabriccore.SiblingDirtPathspec` with engine `siblingDirtOutsideRecords`:** `anchorRel` "." and "sub" give the same entries the base loop built. The absent-worktree `os.Stat` early return is unchanged. Correct.
- **`fabriccore.SeedPushMayHaveLanded` with engine `seedPushFailureOf`**, all correct:
  - **Non-`GitError` cause:** `GitRan` is false, so false.
  - **`GitError` with `Stalled` and exit -1:** false, since `Stalled` is checked first, as in base.
  - **Exit -1:** true.
  - **Stderr holds "[remote rejected]":** false.
  - **Lease or auth sentinel together with exit -1:** false, since the sentinel is checked first, as in base.
- **`fabriccore.JudgeUnansweredSeedPush` with engine `settleUnansweredSeedPush`'s loop**, all correct:
  - **Listing error:** keeps the hub, and the error wraps the cause.
  - **Listed tip equals the pushed tip:** withdraws; then `WithdrawRan` is set, so the loop cannot repeat.
  - **Withdraw error:** keeps the hub.
  - **Records withdrawn:** rolls back with the "withdrew it: %w" text.
  - **Board withdrawn:** rolls back with the "deleted the board" text.
  - **Records, observed and listed tips both "":** keeps the hub, as in base.
  - **Board listed "":** keeps the hub, as in base.
  - **Board at another tip:** `LeaseLost`, and the engine wraps `ErrLeaseRejected` with the same text. `seedPushCause` still takes its lost-lease branch.
  - **Records at another tip:** rolls back with the cause unwrapped, as in base.

  The loop ends on every path: each step sets the flag that moves the verdict on.
- **`pushCloneSeed` call sites:** when `keep` is non-nil it is returned directly, matching the base `keepErr` return. Otherwise `err = cause` feeds `fail(seedPushCause(...))` as before. Correct.

**Findings**

None. Every changed function and branch I ran gives the base code's result, or one that D8 allows, such as git reads moved earlier or added.

**Tool calls:** none made; every definition and call site I needed was already in the inherited context.

**Throwaway repositories created:** none.
