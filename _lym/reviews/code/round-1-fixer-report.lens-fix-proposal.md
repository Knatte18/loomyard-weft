```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer proposals that the fixer carried out as proposed (F1 to F4).

**LOW**: the F2 branch in `internal/hubgeom/autonomyset.go` (`InheritAutonomy`, `if file == ""`) gives a false cause for a task worktree whose level comes from its board entry.
- **Case:** `autonomy-set inherit` is run by hand in a task worktree whose board entry sets `run_settings.beam.autonomy` and whose own files set no level.
- **Path:** `lookupWithPlace` answers from the entry (`dobbyengine/tasksetting.go:326-333`), and the entry's `Name` is the slug (`hubgeom/tasksetting.go:66-71`). So `From == Worktree`, `Inherited()` is false, `refusal` is nil and `OwnSettingFile` returns `""`.
- **Result:** the error says the worktree "sets no beam.autonomy of its own and the level above it does not read". The level read without trouble and is set by the worktree's own entry. The new comment "With no level of its own and none readable above" is false for this case too.
- **Reach:** narrow. The verb is hidden, its help offers `inherit` only "in a beam", and the bar's toggle sits in the prime's and beams' sessions, where a beam's entry is never read for the key. The old code also failed here, with a different message.

No findings on F1, F3 or F4. I found no case where their proposals are wrong or break something else.

Calls made (no throwaway repositories created):
- `grep` for `InheritAutonomy` callers, the old row wording and `TaskSettingChain`: my context lacked the callers and how the chain names its places.
- `cat autonomytoggle.go` and `grep` of the setting lookup and `OwnSettingDirs`: my context lacked the verb that reaches `InheritAutonomy` and how an entry's `run_settings` answers a lookup.
