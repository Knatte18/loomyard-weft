```yaml
lens: fix-affected-set
outcome: reported
```

Task: affected-set check of the fix change set (F1–F7).

**Unchecked findings:** none. F1–F4 and F7 were checked by search, F5 and F6 against the test file already in context.

**Findings**

1. **MEDIUM** — `refuseUncountedSet` in `internal/configcli/configcli.go` refuses the set that the load refusal names as its repair.
   - `dobbyengine.LoadConfig` (`internal/dobbyengine/config.go`) still validates every per-task key of the resolved stack, `window_placement` included, unless the value comes from the default layer. This covers a task worktree's own `beam.yaml` or local file.
   - A bad value there (a hand edit, or a file forked from a hand-edited parent) fails the load with `checkTaskSetting`'s text: ``fix it with `lym config beam [--layer local] --set window_placement=<value>` in that worktree``.
   - In a task worktree that exact command is now refused, even with a valid value. Before the fix it repaired the file.
   - The new refusal's ways forward (the entry's `run_settings`, or a set in the beam or prime above) leave the bad file in place, so the load keeps failing. `--unset window_placement` passes (`setKeys` is nil), but neither message names it.
   - Possible fix: let a set pass when the file's current value is one the key does not take, or name `--unset` for this key in both refusals.

2. **LOW** (same cause, a second set of messages) — the way forward for a bad `run_settings` `window_placement` still names the refused command.
   - `entryTaskSetting` → `checkTaskSetting` says ``fix it with `lym config beam --set window_placement=<value>` in that worktree, or in the task's run_settings``. `CheckLocalValues` produces the same text with "the task's run_settings".
   - For a task's entry, the first alternative is now refused by `refuseUncountedSet`. The second alternative still works.
   - F4's new outer text in `internal/reedcli/placewindowchild.go` wraps this inner text. The `RefusedTaskMode` row (entry `run_settings` `sideways`) still asserts `wantLog: "lym config beam --set window_placement="`, which is satisfied only by that inner command.

**Sets that are covered**
- F1: the search of `pattern`, `contracts`, `docs` (bar research), `doc.go` files, templates and the `boardcli` help found no other statement left saying a task's own files decide `window_placement`.
- F2: the `--set` path goes through `setModule` for both the worktree and local layers. The other `configengine.Set` callers on beam found by the search write other keys (reinterpretations) or the prime's file.
- F3 and F7: there is one attribution site.
- F5 and F6: no other row builds a `window_placement` entry head outside the table, and no other row name contradicts the rule.

**Tool calls (4)**
- `git grep` for statements about which keys a worktree's own files decide: context held only the F1 target lines. The output was too large and only its preview was seen.
- `git grep` for `configengine.Set`, `setModule` and `config beam --set` texts: writers outside the files already read were unknown.
- `sed` of `internal/dobbyengine/config.go` (`LoadConfig`) and a grep of `configreg.go`: context lacked the load validation.
- `git grep` of `window_placement` and account-key wording in docs, plus the `boardcli` help lines: needed a narrower rerun of F1's search.

No throwaway repositories created.
