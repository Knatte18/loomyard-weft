```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to a goal point of the board entry, and each goal point to the changes that build it.

**Goal points** (the board entry under `## Goal`; the record has no `Added after Discussion` entries):

- **G1:** one runner per action kind, taking the reader's handles.
- **G2:** each action carries every input its runner needs, as fields fabriccore sets.
- **G3:** where two verbs' runners of one kind differ, the core sets the difference as an action field.
- **G4:** a runner's produced facts go into snapshot fields the core declares for its kind.
- **G5:** an engine-private ownership token store beside `Mutations`, keyed by creation, that inverse actions name for the gate.
- **G6:** every destructive runner, a hard reset included, lives in destroy.go and runs through its gate.
- **G7:** each runner records the mutation entries today's code records for the same effect.
- **G8:** the verbs fabric-reader-first moved pass the registry to `runRule` and lose their runner maps and steps structs; `runRule` keeps its parameter for the rest.
- **G9:** D8 and D9 bound the change.
- **G10:** the registry and the action input and produced-fact fields are exported from fabriccore.

**Per change:**

- **C1, executor.go** (`runnerSet`, `producingRunner`, `runnerMap`, `Outcome` gets `Err`/`Produced`, `keepingFirstError` removed) → G1, G4, G8.
- **C2, runners.go** (`runnerRegistry`, `runEnv`, the shared runners) → G1, G8.
- **C3, fabriccore/action.go** (new Action fields, `Ownership`, `Dirtiness`, `Produced`, `FirstFailure`/`LastFailure`, `groupOutcomes`, kind comments) → G2, G3, G4, G10.
- **C4, destroy.go runners** (`runWorktreeRemove`, `runPairWorktreeRemove`, `runLeftoverRemove`, `runRefDelete`, `runHubReset`, `runHubTeardown`, `runStrayPathRemove`, `runMoveRecordRemove`, `runRecordsWorktreeUndo`, `runJunctionsUnwire`, `runDropLocal`, `runTakeoverReplay`, `runTakeoverEntryDrop`, `runJunctionRemove`, and the `Owner`/`Dirt` mapping) → G6.
- **C5, mutation.go** (`createdTokens`) → G5.
- **C6, verbs moved onto the registry** → G8, with their core rule changes → G2, G3, G4:
  - prune, cleanup and the remote-warp sweep;
  - the pending settle and the ended-run teardowns;
  - the teardown child, owed tag pushes and discard;
  - checkout, remove, reconcile, takeover and its landing, add, clone.
- **C7, new kinds and seams** (`ActionLeftoverRemove`, `SeamPairHandOver`; the task prune split out of the worktree removal; the tracking drop split per store) → G2, splitting what runner state used to carry.
- **C8, `runnerMap(...)` wraps** in anchorchange, bolt, hubpull, pull, pushanchored, pushclassified and replay → forced by C1, and the "runRule keeps its parameter" half of G8.
- **C9, fabriccore test rewrites** → forced by C3 and C6.
- **C10, doc.go (engine and core), `PATTERN-fabric-core.md`, the runners.go header** → forced docs.
- **C11, removals and extractions:** `dropStaleOriginTracking`, `deleteWeftBranch*`, `deleteWarpBranch`, `deleteTaskBranchAtTip`, `deleteArchivedTaskBranch`, `addBeforeWeftReplaceHook` removed, `residualHubError` extracted → forced by C6.
- **C12, commits `984348353` (comment rewrap) and `1b80bb9e3` (test expectation)** → forced.
- **C13, the add lock-dir restore now appends `KindDirCreated` for a reused records worktree** → none. G7 does not license it, and G9 (D8: the mutation record's entries stay, kind for kind) forbids it.
- **C14, a failed rollback prune in add no longer fails its outcome** → G9 allows it. The add's error and what the verb leaves are unchanged.

**Per goal point:**

- G1: C1, C2.
- G2: C3, C6, C7.
- G3: C3, C6.
- G4: C1, C3, C6.
- G5: C5.
- G6: C4.
- G7: C6, except C13.
- G8: C2, C6, C8. Partly built: some moved verbs keep `*Steps` structs (see finding 2).
- G9: holds, except C13.
- G10: C3.

**Findings:**

1. **MEDIUM, scope.** `internal/fabricengine/runners.go:284-296` (`runLockDirRestore`, now listed by add) appends `KindDirCreated` when add restores a reused records worktree's lock directory. Base add's `restoreLockDir` recorded nothing; the removed lines are in diff piece 006, lines 418-423. That changes add's mutation record, which G9/D8 holds fixed kind for kind. `_lym/landing/summary.md:38` names it as a known difference, but no entry of the record licenses it.
   - Fix: carry the difference as an action field the add's restore sets, so the add records no entry, as at the base.
2. **LOW, scope.** Moved verbs still carry `*Steps` structs, though G8 says the moved verbs "lose their ... steps structs":
   - `checkoutSteps` (`internal/fabricengine/checkout.go:135`);
   - `takeOverSteps` (`internal/fabricengine/takeoverwrite.go:83`);
   - `discardSteps` (`internal/fabricengine/taskbranchdiscard.go:88`), which still holds `rec`, `topology` and `sleep` to build the env.

   They no longer receive runner writes, but add and clone renamed theirs to `addRead`/`cloneRead` while these kept the old shape and name.
   - Fix: reduce them to readers named as such, and pass `rec`/`sleep` straight to `newRunEnv`.

Tool calls: none. No throwaway repositories created.
