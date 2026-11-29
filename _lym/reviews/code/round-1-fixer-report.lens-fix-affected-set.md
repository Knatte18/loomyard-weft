```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the round-1 fix change set.

Findings left unchecked: none. F1, F3, F6 and F7 were searched, and F2, F4 and F5 were checked from context.

no findings

- **F1:** the only test in the diffed hand-off path that starts a real child through this change is `start_integration_test.go`, and both of its rows now wait.
- **F2:** each handed call's pid is now compared with the pid its window opened with.
- **F3:** no reference to `kdekit.Opener` remains in code or docs.
- **F4:** all five `Source` fields are asserted.
- **F5:** both documented absent-key cases, a missing variable and a missing program, are asserted.
- **F6:** the blast radius line now reads `windows`.
- **F7:** no other `kwinplace` text I searched still names the old input.

Out of scope: `internal/reedcli/placewindowchild_integration_test.go:310` also calls `kwinplace.Spawn`. The branch does not change that file, and I did not read whether it waits for its child to exit.

Tool calls:
1. `git grep` for `Spawn` and child-verb sites in tests (F1), because my context did not show which other tests start a child.
2. `git grep` for kit and opener references (F3). It failed on a bad pathspec and returned nothing.
3. `git grep` for `PreLaunch`, `OpenWindow` and environment wording (F7), because my context did not show other descriptions of the input.
4. `git diff main HEAD --stat` plus the summary's changed lines (F6). The two-dot diff also includes changes from `main`'s advance.
5. A rerun of the F3 search, because call 2 failed.
