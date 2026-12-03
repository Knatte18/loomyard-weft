```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of this round's change set.

1. **MEDIUM**: the new refusal in `internal/configcli/configcli.go` (`refuseUncountedSet`) leaves `dobbyengine`'s way-forward texts pointing at a command that is now refused.
   - `checkTaskSetting` (`internal/dobbyengine/config.go`, final return) says "fix it with `lym config beam --set window_placement=<value>` in that worktree, or in the task's run_settings for its next run".
   - `LoadConfig` runs that check on the resolved `beam.yaml` of any worktree, for every per-task key from a non-default layer. A task worktree whose forked `beam.yaml` or local file holds a bad `window_placement` therefore fails to load and is told to run the set. `setModule` now refuses that set before writing, so only `--unset`, which the text does not name, repairs the file.
   - For a bad value in an entry's `run_settings`, the first alternative is the same refused command. `TestPlaceWindowChild/RefusedTaskMode` still asserts that substring (`lym config beam --set window_placement=`) for a task worktree's entry value.
   - The new outer text in `placewindowchild.go`, "fix it in the beam's or prime's file the error names", wraps that inner text, which names no file in the entry case.

2. **MEDIUM**: the new sentence in the `setModule` doc comment states a behaviour the code does not have. It reads "a worktree or local set of a key whose value the worktree's own files never decide is refused before the write". A task worktree's own files also never decide `beam.account`, and never `beam.task_account` (`tasksetting.go` header and `Entry` doc). `refuseUncountedSet` refuses only `window_placement`, so the sentence should name that key.

3. **LOW**: the refusal's way forward in `refuseUncountedSet`, "set run_settings beam.window_placement on the entry %q", also fires for a worktree the board lacks, because `parentOfChain` builds that head with `Entry` true. No entry of that name exists there. The new integration subtest's `config-hub-test` pair, added by `Topology.Add` with no board write, appears to be that case, and the subtest asserts this text for it.

Noted outside my lens: the editor and menu paths still write `window_placement` in a task worktree without any notice. The review asked only about the set verb.

Tool calls:
- One `Bash` call: read `LoadConfig` in `internal/dobbyengine/config.go`, the `run_settings` help in `internal/boardcli/cli.go`, and the `ModeFrom` uses in `internal/kwinplace` and `internal/reedcli`. My context held only grep fragments of these.

I created no throwaway repositories.
