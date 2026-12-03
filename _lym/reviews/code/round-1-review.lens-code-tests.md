```yaml
lens: code-tests
outcome: reported
```

Task: review the diff's tests through the code-tests lens.

**Per critical behaviour, the test that pins it**

1. **A board entry's own worktree files are passed over for `beam.window_placement`.** This is the root-cause fix: before it, a forked `off` in the task's own files won.
   - Pinned by the new rows of `TestLookupTaskSettings` › "window_placement takes the nearest value…": "a board entry's forked worktree file is passed over for the prime's value" and "a board entry's run_settings win over its forked worktree file".
   - Both rows return the forked `off` on the old lookup, so they fail there (`internal/dobbyengine/tasksetting_test.go:99-100`).
   - `TestPlacementRequest` does not pin it. Its task's own files hold no value, so it passes either way.
2. **The entry's `run_settings` decide a task's mode end to end.** Pinned by `TestPlacementRequest` "TaskTakesItsOwnModeUnderThePrime" (`placewindowchild_integration_test.go:~200`).
3. **A prime looked up under its own name never takes a parent task's files.** This is the old guard.
   - Still pinned by `TestRetileWindowMode`.
   - Keeping `window_placement: next` in the task's `beam.yaml` is required. Without that file, the regressed path (`parentOfChain`: the prime as an Entry head, then the task as a non-Entry parent) would answer `same` and the regression would go unseen. With the file it answers `next`.
   - The run_settings upsert supplies the task's own `next`, since its own file no longer counts. The test checks what its comments say.
4. **A beam's and the prime's own files still decide.** Pinned by the existing rows "a task that sets nothing takes its beam's value over the prime's" and `TestPlacementRequest` "TaskUnderABeamIsTitledByTheBeam".
5. **The off-mode plan logs and the `mode_from` attribution.** These are log lines only and nothing reads them. Not critical, so a missing test is no finding.
6. **The way forward of the refused task mode.** `TestPlaceWindowChild` "RefusedTaskMode" moved the bad value into `run_settings` and still asserts on `lym config beam --set window_placement=` (`placewindowchild_integration_test.go:~366`). That substring is in the new text, so the row passes. A refusal's wording is no critical behaviour, so this is no finding.

**Findings**

- **LOW, design (test economy)**, at `internal/dobbyengine/tasksetting_test.go:85-120`.
  - The two new board-entry rows widen the window_placement subtest with `entry`, `task` and `runSettings` fields. They belong as rows of the broad entry-place table `TestLookupTaskSettings_BoardEntryPlaces` (`tasksetting_test.go:327-416`).
  - That table already holds the counterpart row "the task's worktree file wins over its entry" (`:359-367`) and checks `wantSource`. The new rows would then also pin which place set the value, which `windowPlacementMode`'s `mode_from` relies on.
- **LOW, consistency (test still says what it checks)**, at `internal/dobbyengine/tasksetting_test.go:96`.
  - The unchanged row "the task's local file wins over its parent beam's worktree file" builds the task's place with `Entry` unset.
  - `hubgeom` always builds a task's head as an Entry place, both in `TaskSettingChainFromBoard` and in `parentOfChain`'s head (`internal/hubgeom/tasksetting.go:73,100`). For such a head, the task's local file no longer wins under the new rule.
  - The row's name now states the opposite of what a real task does. It should be renamed to describe a non-entry head, or turned into an Entry row that asserts the local file is passed over.

Tool calls: 1. I read `TestPlaceWindowChild`'s table, lines 325–420 of `placewindowchild_integration_test.go`, to see what the refused-task row asserts after its value moved to `run_settings`. My context held only the diff hunk, not the row's assertions.

No throwaway repositories created.
