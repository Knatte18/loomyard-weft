```yaml
lens: row-validity
outcome: reported
```

Lens: row-validity, covering whether each planned test row reaches its branch, would fail if the code were wrong, and is needed.

**MEDIUM — Card 8, `TestRunRecordVerbs_RefuseAnUnsuppliedSeam` gains an `Add` row whose "no mutation entry" assertion fails.**
- Card 8 keeps `lockPairTeardown` ahead of the flow's seam refusal (its step 1).
- `lockPairTeardown` appends `KindFileWritten` for the lock file it creates (`internal/fabricengine/teardownlock.go:166`).
- On a fresh hub the refused `Add` therefore records one entry, and "no … mutation entry is made" fails.
- Fix: assert that no worktree or branch is made and that the only entry is the teardown lock file, or refuse before the lock.

**MEDIUM — Card 8, the tier1 rollback test changes how the failure is triggered, which weakens it and breaks its parallel safety.**
- Today `TestMutationRecord_AddRollbackOrdersCreationBeforeItsOwnDestruction` is parallel (`mutation_record_integration_test.go:41`).
- It fails the add at the records commit through `refuseRecordsCommits` (`:47-50`), after the code worktree, the records worktree and the junctions all exist.
- Card 8 rewrites it to use `SetAddFailAfterWarpHookForTest`. That hook is process-global, so the test must drop `t.Parallel`, and the card does not say so.
- The hook also fires before the records worktree exists. The one real-hub rollback then never runs `ActionRecordsWorktreeUndo` or `ActionJunctionsUnwire`, which three deleted `TestAddRollback_*` tests used to exercise on disk.
- Fix: keep the `refuseRecordsCommits` trigger.

**MEDIUM — Card 2, the new "builder unset" subtest of `TestRegenerateHubWorkspace` removes the echo builder for its sibling subtests.**
- The card unsets the builder by calling the echo builder's restore first, and says the other subtests stay parallel.
- Parallel subtests run only after the parent function returns. By then the restore has put back nil, so every parallel sibling regenerates with no builder.
- Those siblings then assert files that are never written.
- Fix: the subtest calls `SetWorkspaceBuilder(nil)` with its own restore on `t.Cleanup`, runs sequentially, and the parent reinstalls the builder or orders the subtests so this one runs last.

**MEDIUM — Card 2, `TestBuildWorkspaceFile` is tier0 and parallel, but one row uses the process-global log capture.**
- The relative-setting-keys row asserts the warning "through the logger's capture".
- `logcapture.Capture` points the process-global logger output at its buffer and resets it in cleanup (`internal/testkit/logcapture/logcapture.go:44-52`).
- Under `t.Parallel`, another test or row can redirect or reset the output, so the row is nondeterministic.
- Fix: make that row a sequential top-level test, or return the relative keys from the builder so the row asserts a value.

**MEDIUM — Card 3, the subtests moved to `internal/fabriccli` need helpers the card does not create.**
- `TestWorktreeSeam_CloneAndPullVerbs` lists `internal/fabricengine_test#requireOneEvent` and `#requireWarning` under Uses.
- Those helpers live in the external test package of another package, so `fabriccli` tests cannot import them.
- The moved subtests also use `excludeLinesPresent` and the clone-made-event checks.
- Fix: list the copies as `**Create:**` handles in `internal/fabriccli_test`.

**MEDIUM — Card 4 deletes the only test that drives `ExcludeAnchoredDir`'s write branch.**
- `TestExcludeAnchoredDir_AnchorsToSubpath` is the only test where `check-ignore` exits 1 and the entry is written through `mutateGitExclude`.
- The kept `TestExcludeAnchoredDir_AlreadyIgnoredWritesNothing` pins only the short-circuit (`gitexclude_integration_test.go:110`).
- The `AnchoredDirExclude` rows check the entry string, never the exit-code mapping or the write.
- Fix: keep the deleted test as the write case, or fold it in as a row of the kept test.

**LOW — Card 6, deleting `TestBranchPrefixChange_PairWithNothingLeftLocally` leaves the found-on-origin-by-name read with no real-hub test.**
- The kept `TestBranchPrefixChange_PairMadeUnderAnotherMachinesPrefix` reaches `FieldPairOriginTask` and `FieldPairOriginRecords` only as answers of none, before the other-prefix read.
- The seam row in `TestPairTaskBranch_ReadsThePairItself` asserts that origin is not read.
- So no tier1 test pins the reader answering "found" for a bare-name task branch on origin.

**LOW — Card 1 deletes the unreadable-record subtest, claiming it has "no engine read of its own".**
- The unreadable-record outcome is the reader's `ReadOriginFor` error mapped to `Unrecorded`, and that mapping is an engine read.
- The core row is handed the flag directly, so nothing pins the mapping.

**LOW — Card 8, deleting `TestAddRollback_AdoptedWarpBranchLocalCopyDeleted` drops the only real-hub test of one token path.**
- That test is the only one where a code branch created with `--track -b` from origin is deleted through `destroy.go` with its `createdBranchToken`.
- The kept tier1 rollback creates its branch from HEAD, so this path is left with core rows only.

**LOW — Card 2, `TestRegenerateHubWorkspace_WritesWhatTheBuilderBuilds` largely repeats existing `ideengine` checks (test economy).**
- `checkPrimeWritesHubWorkspace` and `checkBeamOpensBeamWorkspace`, run by `TestSpawnScenario`, already regenerate with the real builder and read the hub file and the beam file.
- The new parts, the second regeneration writing nothing and the tasks member, fit as assertions in those checks.

Tool calls:
- Grep and sed of `mutation_record_integration_test.go`, `checkout_rollback_test.go` and the `lockPairTeardown` body: to see how the rollback and checkout tests force their failure, and whether the teardown lock records an entry. My context lacked these bodies.
- Grep of the callers of the rollback helpers across fabricengine tests: to find tests that drive `rollbackAdd` or `rollbackSwitch`.
- Grep of `clone_singlerepo_integration_test.go`: to check whether the tests rely on the wiring `CloneAndWire` added.
- Grep and sed of `internal/testkit/logcapture/logcapture.go`, plus a grep of `gitexclude_integration_test.go`: to confirm Capture is process-global and to see which exclude test reaches the write branch.
