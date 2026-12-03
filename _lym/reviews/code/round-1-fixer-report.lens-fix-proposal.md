```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fix carried out as proposed (fix-proposal lens).

**1. MEDIUM — the F6 row's new name states the opposite of the code** (`internal/dobbyengine/tasksetting_test.go`, window_placement subtest, "a head with no board entry takes its local file over the beam's worktree file").
- A head with no board entry is built with `Entry: true`: `parentOfChain` sets `Entry: head` (`internal/hubgeom/tasksetting.go:100`), and its doc is at `:85-88`.
- `readsOwnFiles` therefore passes over that head's local file for `window_placement`.
- The row runs through `anchorChain`, with `Entry` false, which as a worktree head is what a beam's chain produces (`TaskSettingChainFromBoard`, `:70-71`).
- A name such as "a beam's head takes its local file over its parent's worktree file" matches the code. The `headLocal`/`headDir` names can stay.

**2. MEDIUM — under F4 and F2, a bad `run_settings` value gets a way forward that is now refused** (`internal/reedcli/placewindowchild.go`, `windowPlacementMode` error).
- F4 dropped the outer "in the beam or prime that sets it" and left the exact command to the wrapped error.
- For an entry value, `lookupWithPlace` calls `checkTaskSetting(key, raw, "the run_settings of the board entry …", false)`. That yields "fix it with `lym config beam --set window_placement=<value>` in that worktree, or in the task's run_settings for its next run" (`internal/dobbyengine/config.go:380`).
- No worktree is named, and the natural reading, the task's worktree, is what the new `refuseUncountedSet` refuses.
- `RefusedTaskMode` is exactly this case (`upsertTaskWithWindowPlacement(h, "refused", "sideways")`). Its assertion `wantLog: "lym config beam --set window_placement="` (`placewindowchild_integration_test.go:366`) now passes only on that inner command.
- The F4 premise that the wrapped error "carries the exact command" holds for beam and prime files, not for entry values.
- "for its next run" is also stale for this key, since a `run_settings` change reaches the task's next window.

**3. LOW — the F2 refusal names an entry that may not exist** (`internal/configcli/configcli.go`, `refuseUncountedSet`).
- For a worktree whose slug the board lacks, `chain.Places[0].Entry` is true through `parentOfChain`, so the set is refused with "set run_settings beam.window_placement on the entry %q".
- There is no such entry. Only the second way forward, a set in the beam or prime above, applies as written.

No findings against the proposals for F1, F3, F5 and F7.
- F7: the template value is `""`, so `source == TemplateSource` always lands in the inherit case, and `chain.Places[-1]` is unreachable.
- F5: both moved rows were red-checked in the parent's run.

Tool calls: none. No throwaway repositories created.
