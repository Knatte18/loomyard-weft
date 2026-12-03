```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

- **F1:** the search across `internal` and `docs` for the old claims found no remaining battenshed site. The matches are unrelated uses of "survives". The only `refuses a write in the task worktree` wording left is in `internal/configcli`, which is where the review wanted it.
- **F2:** `refuseLocalWriteBeforeSeedChild` is called in exactly the two local-layer write paths, `editOne` (`configcli.go:159`) and `setModule` (`:277`). `--set`, `--unset`, the editor and the menu all go through one of them, and the fix tests the editor path.
- **F3:** `boardengine.ReadTasks` has one caller in `internal/configcli`, `configcli.go:359`, and that is the call the fix changed.
- **F4:** I did not check it. It is a text-only change to the summary with no set premise.

Tool calls:
1. Grep for the old claims across `internal` and `docs`, to find any F1 sibling site left unfixed.
2. Grep of `internal/configcli` for the guard, `editLocal`, `setLocal` and `LayerLocal`, to list the F2 call sites; my context showed only the lines I had read.
3. Grep for `ReadTasks(` in `internal/configcli`, to list the F3 sites.
