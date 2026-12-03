```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the code the fix changed.

1. **MEDIUM**: `refuseUncountedSet` in `internal/configcli/configcli.go`, and the F4 way-forward text in `internal/reedcli/placewindowchild.go` that now leaves the exact command to the wrapped error.
   - **Summary:** for a bad `beam.window_placement` in a task's `run_settings`, the surviving way forward names a command that, run in that task's worktree, is now refused.
   - **Input:** the board entry `refused` has `run_settings` `beam.window_placement: sideways`. `LookupWithSource` reaches `entryTaskSetting` and then `checkTaskSetting(key, raw, "the run_settings of the board entry \"refused\"", false)`.
   - **Message:** `internal/dobbyengine/config.go` (about line 380) answers "fix it with `lym config beam --set window_placement=<value>` in that worktree, or in the task's run_settings for its next run". The only worktree in play is the task's, where `setModule` now refuses that set because `chain.Places[0].Entry` is true. Even before the refusal, the value would not have counted.
   - **Test:** the `RefusedTaskMode` row of `placewindowchild_integration_test.go` asserts exactly this substring (`lym config beam --set window_placement=`). F4 removed the outer copy, so the row now passes only on the inner text and pins the refused command.
   - **Related:** `CheckLocalValues` gives the same "in that worktree" text for a bad `window_placement` in a task's `run_settings`.
   - **Scope of the fix:** the `run_settings` alternative in the same sentence still works. For `window_placement` read from an entry, the message should name only `run_settings` or the beam or prime above, and the test row should assert that.

Everything else held on the inputs I traced:
- **`refuseUncountedSet`:**
  - The prime passes, and a beam entry (`Entry` false) passes.
  - A task, note, plain project or a slug the board lacks is refused.
  - A failure of `PrimeName`, `NamedWorktree` or `TaskSettingChain` refuses before any write.
  - `--unset`, other modules and a worktree with no board pass.
  - `dirsOf` sets `location` on the `dispatch` path into `setModule`.
- **Dropped `TemplateSource` case:** the template value `""` is caught by the inherit case, so `chain.Places[-1]` is unreachable.
- **Tests:** the moved `dobbyengine` rows and the new `configcli` subtest were both seen failing with their code broken.

Tool calls: none.
