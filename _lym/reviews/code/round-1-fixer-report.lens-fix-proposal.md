```yaml
lens: fix-proposal
outcome: reported
```

Lens fix-proposal, checking the carried-out reviewer proposals for F2–F8. I found three LOW findings and nothing at MEDIUM or BLOCKING.

**LOW 1 — F7, `pattern/PATTERN-config-layers.md` ~139–142 (sibling left stale)**
- The bullet now opens with "`beam.account` and `beam.task_account` are the exception to the pass".
- The sentences under it still describe only `beam.account`:
  - "Its way forward is to set `account` on the task's own entry or to make the beam's worktree on this machine."
  - "A beam takes no `account` on its entry, so a beam under an absent beam sets it in its own `beam.yaml` instead."
- For a `beam.task_account` lookup, the entry's `account` field is not the way forward, because that field is a different key.
- The reviewer's proposal covered only the opening phrase, so the bullet now contradicts itself.

**LOW 2 — F7, `internal/dobbyengine/tasksetting.go:56` (sibling left stale)**
- The doc of `AccountBeamAbsentError` still says "the refusal of a beam.account lookup that reaches an absent beam".
- The `Absent` field doc, edited in the same fix, now says the error covers both account keys.

**LOW 3 — F5, `accountverbs.go` ~190 and `TestClaude_ShowAccounts` (fix covers only the success line)**
- The fix relabels the resolved line to `account <value>` for a task.
- The failure line right above it, `%s does not resolve: %v` with `accountSettingKeyName`, still prints `beam.account` for a task.
- A task's chain failing on `beam.task_account` or the entry's account would therefore name the wrong key.
- The reviewer's finding was the same mislabel, so the fix is only half applied.

I found no fault in the F2, F3, F4, F6 or F8 proposals.
- **F2:** the refusal text still carries the `lym claude account set` substring that `accountrow_test.go:170` and `:180` assert. `taskAccountSettingKeyName` is defined, so it compiles.
- **F4:** the red-check shows the test fails when the pin wiring is broken.
- **F6:** the `ListedAccounts` claim is backed by `beammodes.go:57` and `listedaccount.go:26`.

Throwaway repositories created: none.

Tool calls:
1. `grep ListedAccounts` under `internal`: checked the F6 doc claim, which my context lacked.
