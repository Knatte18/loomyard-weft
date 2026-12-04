```yaml
lens: code-tests
outcome: reported
```

Task: the code-tests lens on the diff's tests.

Per critical behaviour, the test that pins it:

- **Production behaviour the diff adds or fixes:** none. The diff touches only the hub fixtures of three `_test.go` files in `internal/fabriccli`. No production code changes, so no break here can land wrong code, lose data or corrupt a record or run state.
- **The clone and pull verbs keep a failing worktree seam a warning:** still pinned by `TestWorktreeSeam_CloneAndPullVerbs` (`internal/fabriccli/worktreeseam_integration_test.go:32`).
  - Every subtest's assertions are unchanged, and the clones under test still run `fabriccli.CloneAndWire` from the copies' bares (`:70`, `:89`, `:115`).
  - The copies are taken before `fabricengine.InstallWorktreeSeam` (`:59`), so no fixture build fires the seam.
- **A missing Bolt checkout is refused, naming the `--reset` clone:** still pinned by `TestCommand_HubWithoutItsBoltNamesTheResetClone` (`internal/fabriccli/reconcile_missingbolt_integration_test.go:25`).
  - The expected strings come from the copy's own `h.Path`, `h.Container`, `h.RecordsBare` and `h.CodeBare` (`:45-46`, `:51-52`), so they still match the hub under test.
  - The unpushed-records case still asserts the refusal names `h.PrimeRecords()+" that origin lacks"` (`:77`). The template is built through the same `cloneHub` and `forgetCloneCorrespondence` path, so the unpushed weft prime commit is still there (`internal/hubforge/template.go:224`, `internal/hubforge/hub.go:397`).
- **`pull --hub` from a task pair:** still pinned by `TestCommand_PullHubFromATaskPair` (`internal/fabriccli/hubpull_integration_test.go:52`).
  - The pair now comes from `hubforge.AddPair` on the copy, the same call the template build made (`internal/hubforge/template.go:225-226`).
  - The assertions on exit code, side outcomes, the stopped-prime error and released parent locks are unchanged (`:80-93`).
- **Assertions:** none loosened or removed.
- **New tests:** none, so no narrow test that a broad one could hold.

The three changed tests pass at tier 1 (`lym gate test --tier 1 ./internal/fabriccli`, filtered to them, run in the handler's context before the fork).

Findings: none.

Tool calls: none. I created no throwaway repositories.
