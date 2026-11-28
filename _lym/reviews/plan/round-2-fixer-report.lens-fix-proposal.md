```yaml
lens: fix-proposal
outcome: reported
```

Lens fix-proposal: I challenged the proposals for F20, F21, F22, F23, F24 and F25, which the fixer carried out as proposed.

**MEDIUM.** Card 3, Action list. The changed text is "`FieldRemovedPair` reads only what `removeSibling` and `removePair` read after the teardown today, the two paths' presence and `weftBranchExists`…", together with the new `RemovalResult` sentence "the task worktree's step when its path is gone".
- **Summary:** F23's proposal reads the task worktree path once, in the reread after the whole list, and that list ends after the task-branch delete. Today the path is read right after `removeWarpWorktreeDir`, before the sibling removal and before the late-writer window. So a refilled task path now drops `RemoveStepTaskWorktree` from `Steps`, and today it does not.
- **Evidence:** `remove.go:271-273` sets the step on `!pathPresent(target)` straight after the task worktree removal. `removeSibling` and `removeAfterTeardownHook` (`remove.go:285-291`) run after that. The refill check (`remove.go:293-301`) then runs only on a present path.
- **Concrete case:** run `TestRemove_FailsOnTaskWorktreeDirRefilledAfterItsRemovalThatCannotBeDeleted`'s setup (`remove_leftoverdir_integration_test.go:173-203`), with the refill and a failed delete. Today `Steps` holds the task worktree step and `StrayPath` is set. Under the card, the reread sees the refilled directory and leaves the step out. That breaks D5's promise of unchanged results, and no `TestRemoval` row catches it.
- **Possible fix:** the task worktree's presence is read in a reread at the end of a list that ends on the task worktree's removal, or the step is taken from that runner's kept result. Either way it is read before the sibling removal, as today.

I found no defect in the other proposals:
- **F20 and F24:** a refused ls-remote on an existing non-repository path is a non-transport failure (`transport.go`, `namesMissingLocalPath`). `deleteLeftoverUnderLock` reads only local state before the tag listing (`cleanupremotewarp.go:148-175`), so the hook row reaches the listing as the review says.
- **F22:** a nested `runRule` with a nil lock inside the seam runner is valid (`executor.go:117`).
- **F25:** the hook only records events and checks state (`remoteteardown_integration_test.go:95-103`).
- **F21:** I did not verify that `FailedTeardownSteps` names a task-delete step from the failed flag. The lookup found no `func FailedTeardownSteps` under `internal`, so the seam row's "the failed step is the task delete" assertion rests on that unverified fact.

Further tool calls:
1. grep for `removeAfterTeardownHook` and `RemoveStepTaskWorktree` in the tests: my context lacked which tests pin the refill timing.
2. `export_test.go:810-826` and grep of `remove_leftoverdir_integration_test.go`: my context lacked the hook's export and that test's step assertions.
3. `remove_leftoverdir_integration_test.go:166-214`: my context lacked the late-refill test's body.
4. grep for `FailedTeardownSteps`: my context lacked how a failed task delete becomes a failed step; it found nothing.
