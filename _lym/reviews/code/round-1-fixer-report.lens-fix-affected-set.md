```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

Checks per finding:

- **F1** (names declared twice): the only remaining literals are not the host form.
  - `termwindow.go:157` and `vscode/config.go:237` build the flagless `reed attach`.
  - `reedcli/attach.go` carries only help text.
  - The other `"attach"` hits are unrelated: `ScopeKind` and an unrelated `attach` flag/requirement name.
  - `HostAttachCommand`, `HostAttachVerb` and the three flags are used by `openHostWindow`, `reedcli/areaattach.go`, `attach.go` and `cli.go`.
- **F2** (list-valued env): the env filter is a single site, `deploygit.go:188`, via `environmentWithoutHubPaths`. The other `isWithin` calls in `init.go`, `show.go` and `geometry.go` are not env filters.
- **F7** (git errors read as "not held"): the only `GitError` use left in `areacli` is `exitedWithOne`. Every other git call goes through `gitIn` or `wrapGitFailure`.
- **F3** (docs): the other docs that name area verbs already hold the new verbs or name none of them.
  - `internal/areaengine/doc.go` covers window, deploy and slack-relay.
  - `internal/areacli/doc.go` was not re-read.
  - `PATTERN-child-processes.md` names only `slack-relay` and `kill-scope`, which this change did not alter.
  - `README.md` already mentions `lym area deploy`.

Left unchecked: F4, F5, F6, F8, F9 and F10. Their premises are single sites, not sets.

Throwaway repositories created: none.

Tool calls:
1. Grep for the attach names and flags in Go sources, to rerun F1's search. My context held only the changed files, not the rest of the repository.
2. Grep for `isWithin(` callers, for F2.
3. Grep for `GitError` in `areacli`, for F7.
4. Grep of docs for the area verb names, for F3. It returned mostly noise.
5. Grep for the files that name area verbs, to find sibling docs for F3.
6. Grep of the area verb names in `areaengine/doc.go` and the two pattern files, to check them against F3.
