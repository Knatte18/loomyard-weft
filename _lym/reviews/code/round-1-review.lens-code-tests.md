```yaml
lens: code-tests
outcome: reported
```

Lens: code-tests. For each critical behaviour, the test that pins it, or none.

**Critical behaviours and the tests that pin them**

1. **A lease outlives a run that ended with a result, and a follow-up run runs on the same slots.** Pinned by `internal/farmlisten/socket_integration_linux_test.go:166` (`AFollowUpRunRunsOnTheSlotsOfItsLease`). A queued lease is granted only after `Release`.
2. **The slots are released when the caller cancels during a run, so the farm leaks no slots.** Pinned by `socket_integration_linux_test.go:268` (`AReleaseMidRunCancelsTheRunOnTheFarm`), which waits for `holds(0, 0)`.
3. **A run that ends with no result ends the lease and frees the slots.** Pinned by `socket_integration_linux_test.go:192` (`AFailingTreeEndsTheRunWithItsError`), which waits for `holds(0, 0)`.
4. **The run directory is emptied between runs, so a follow-up run sees no stale files.** Pinned by `checkCleanedUp` in `internal/farmserve/runsession_integration_linux_test.go:107`, which every `TestRunSession` subtest uses.
5. **The budget re-run runs under the held lease, before the release.** Pinned by `internal/gatecli/farmroute_integration_linux_test.go:459` (`runs == 2 && !ranAfterRelease`), running against a real farm.
6. **The tree store packs, takes, checks out and lists held trees, and a trim removes a store whole.** Pinned by `TestTreePackCarriesACommitsTreeToAStore` (gitrepo) and `TestTreeStoreChecksOutAndListsHeldTrees` (farmserve).
7. **`WorktreeChanges` reports changed and removed paths correctly.** Pinned by `TestWorktreeChangesAndWriteFilesTar`.
8. **Removed paths and the unpack-over never reach outside the run tree.** Pinned by `TestRemoveTreePathsRefusesAPathOutsideTheTree`. That test covers `treePath`, which `writeEntry` shares, and `TestRemoveTreePathsThenUnpackOverGivesTheWorktree`.
9. **The farm, laying out from base tree plus delta, sees the caller's worktree bytes, modes and symlinks.** No test pins it; see F1.
10. **A one-host listener is the farm's one candidate, and pair keeps the host and the `--listen` host.** Pinned by `TestFarmCandidates` (row `OneHostBoundIsTheOneCandidate`) and `TestPickListenAddress` (the two new rows).
11. **Protocol 6 and the new wire field names are pinned.** Pinned by `TestDecodePairing` and the protocol rows in the farmlisten tests.

**Narrow tests:** none found. The new tests each pin a distinct behaviour. `TestTreeStoreChecksOutAndListsHeldTrees` re-reads one checked-out file that the gitrepo test also checks, but that is an overlapping assertion, not a duplicate test.

**Findings**

- **F1 — MEDIUM, class `design`.** Location: `internal/gatecli/farmrun_integration_linux_test.go:668` (`TestFarmRunSeesTheWorktree`).
  - Summary: no test pins that the farm's base-tree checkout, removals and unpack-over give the worktree a whole tar stream gave.
  - Why the existing test misses it: `runFarmAttempt` falls back to the whole-tree tar when `Delta` fails, and only logs the fallback (`internal/gatecli/farmattempt.go:331-335`). `TestFarmRunSeesTheWorktree` passes whichever way the tree travelled, so a delta path that always errors, or a farm that never takes `BaseTree`, goes unnoticed.
  - The gap in the scenario: nothing deletes a committed file, so the `Removed` path is never driven end to end. `removeTreePaths` and `WorktreeChanges` are each tested alone (`internal/farmserve/unpack_test.go:193`, `internal/gitrepo/treepack_integration_test.go:283`), but never joined through `runSession.layOutFromStore`. No `runSession` test sets `trees` or `BaseTree`; `newLeasedSession` builds a `runSession` with no `trees` (`runsession_integration_linux_test.go:60`).
  - Fix: in `TestFarmRunSeesTheWorktree`, also delete a committed file and assert the farm lacks it. Also assert that the delta path was taken, for example a non-empty `held()` list on the farm's tree store, or a second run whose pack is smaller.

Tool calls:
1. `grep` of test files for `BaseTree`, `Delta` and lease cancel and release, plus the `runSession` subtest names: the manifest held no test file beyond the diff.
2. `grep` of the gatecli farm rig (real `lymfarm` or a stand-in, commits in the prime) and of `newLeasedSession`'s `trees` field: needed to judge whether the delta path runs end to end.
3. `Read` of `farmrun_integration_linux_test.go` lines 664–723: to see what `TestFarmRunSeesTheWorktree` asserts.
4. `grep` of `socket_integration_linux_test.go` for its subtests and `holds(` waits: to confirm slot release after no-result and mid-run-cancel ends.

I created no throwaway repository.
