```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code changes (F3 and F6 tests) through the fix-code-correctness lens.

No findings.

- **F3, `ParkOnlyTheCommitChangedLandsOnOrigin` and `withParked` (`replay_test.go`):** With base, origin and parent `oneEntry` and a commit that only sets `Parked`, the parked row of `replayFields` is the only field that differs. The commit lands with the park. The fixer's red-check removed that row and the test failed (`Apply().Empty = true; want false`). The row was restored, and `git status` and `git diff` were clean afterwards.
- **F6, `TestDobbyTasks_ReadsDependenciesAndParent` (`dobbyreading_test.go`):** The `released` entry carries `"parked":"waits for a kernel"` and the new assertion reads `released.Parked`. The `released` entry is not in a project, so `parks.Of` returns its own park. The fixer's red-check dropped the `view.Parked` assignment in `dobbyreads.go` and the test failed (`released Parked = ""`). The line was restored. The added `parked` key does not affect the other assertions: `PendingDependencies`, `Parent`, `HeldBy` and the `landed` and `draft` checks never read `Parked`.
- **F1, F5 and F4:** These are prose-only changes with no code and no callers.
- **Gate:** It passed on the final tree for `boardengine`, `battencli` and `orchengine`.

I made no further tool calls and created no throwaway repositories.
