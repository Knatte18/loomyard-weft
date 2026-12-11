```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the fixer's code changes through the fix-code-correctness lens.

no findings

- `ActionProfileTriageKeys` with level `full` and read true: `Decide` gives `orch`. At `off` and `halts` it gives `operator`, and with read false it gives `operator` through `unread: LevelOff`. `RenderActions` fills the row's four `%s` with the four triage keys. All four keys have display names in `autonomyTableKeys`, so `rowNames.name` does not panic. The full cell renders `orch, reports`, which matches the new overview row.
- `ActionSetCapacity` at `halts` now gives `orch`. Because `reports` is true, the cell renders `orch, reports`, which matches the edited overview row `| operator | orch, reports | orch, reports |`. The gate ran `TestOverviewAutonomyTable_MatchesTheRenderer` in `./internal/beamcli` and it passed.
- `ActionProfileOrProject` now has one key for one `%s`, and the `ActionAdopt` text has no placeholder, so neither can panic or misformat.
- Callers: the only other references to the changed constants are in `stopclass_test.go`. The new constant is in `actionOrder`, so `RenderActions` renders it. The queue refusal and the help text are string literals, and no test asserts the old wording.
- Changed test rows: the fixer's red-check broke the `set-capacity` halts cell and the `profile-triage-keys` full cell. The gate ran `TestDecide_ActionRows` and it failed on both subtests (`stopclass_test.go:205`). Both breaks were restored and `git status` is clean.

Further tool calls: none. I created no throwaway repository.
