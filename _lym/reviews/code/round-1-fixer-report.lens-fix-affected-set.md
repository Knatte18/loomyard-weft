```yaml
lens: fix-affected-set
outcome: reported
```

Task: rerun the set-premise findings' searches (F1, F5, F6) against the change set.

- **F1 (host verbs in `areacli` reading under the hub through `lymcwd.NamedWorktree`):** no findings. The non-test search over `internal` and `cmd` lists no `areacli` caller of `lymcwd.NamedWorktree`, so `describeSession` was the only one in that package and the fix covers the set. The search also lists many callers in other packages (`fabriccli`, `reedcli`, `slackcli` and others). Whether any of them is a host verb that reads under the hub is outside this finding's `areacli` premise, and I did not check it.
- **F5 (`--task` accepting directories no narrowed session runs in):** no findings. `describeSession` is the only place `areacli` builds a Location from `--task`, and it now calls `RequireWarpWorktree`.
- **F6 (`TestContractOf` as a top-level test):** no findings. The search finds no leftover reference to `TestContractOf` or `areaengine/contract_test.go` in any `.go` or `.md` file. The only `contract_test.go` hit is the unrelated one in `internal/kwinplace`.
- **Unchecked:** F2, F3, F4 and F7. They are single-site text or test changes, not set premises.

No throwaway repositories created.

Tool calls:
1. One `grep` over `internal` and `cmd` for non-test `lymcwd.NamedWorktree` callers, plus one over the repo for `TestContractOf` and `contract_test` references. My context lacked the full caller set and any residual references.
