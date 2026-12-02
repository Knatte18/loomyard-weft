```yaml
lens: fix-affected-set
outcome: reported
```

Task: rerun each finding's set search and check that the fixes cover every member.

Searched: F2, F3, F5, F7 and F8. F4 and F6 have no set to search. F1 is a parent decision.

- **LOW**: `internal/claudecli/cli.go:186`, the `account show` `Long` text, still says "the beam.account it follows". F5 changed only the group help at lines 42-45. Evidence: grep for `beam.account it follows` finds it, and it is the only remaining match. The `show` output now prints `account <value>, set in <place>` for a task.
- **LOW**: `internal/dobbyengine/tasksetting.go:56` and `:333`. The `AccountBeamAbsentError` doc ("a beam.account lookup that reaches an absent beam") and the `IsAccountBeamAbsent` doc still name `beam.account` alone. F7 fixed only line 49 and the PATTERN bullet. The review's own issue text says the lookup serves both keys.
- **LOW**: `internal/shuttleengine/claudeengine/doc.go:115` says the refusal "names `lym claude account set` for a task worktree". The F2 text now names `lym board upsert`, `beam.task_account` and `set <letter>`, and `set auto` as the way off a pin only.
- **LOW**: `pattern/PATTERN-config-layers.md:135` says "the `account` field for `beam.account`". It leaves out `beam.task_account`, which the task's chain now reads too. The cause is the same as in F7's set. I did not verify how the chain reads `beam.task_account` for an entry.

F2 and F3 left no stale sibling. The grep for the old `account set <auto|letter>` phrasing, `leaves the running worktree` and `moves it` found nothing related. `accountSettingKeyName` and `taskAccountSettingKeyName` have no other literal duplicates in the files I searched.

Searches I made:
1. A grep over `*.go` and `*.md` for the old F2 and F3 phrasings. I ran it because the fix touched two files and the siblings were unknown.
2. A grep for the F5 label and help phrasings, to find the siblings of `cli.go:42`.
3. A grep for `beam.account` near the words absent, refuse or `run_settings`, to cover F7 and F8.

I created no throwaway repositories.
