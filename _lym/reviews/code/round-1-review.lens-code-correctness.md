```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness — run each function and branch the diff adds or changes on concrete inputs.

**Function / branch — case run — result**

- `Board.ListMembersBrief` (board.go:501), no board directory, project `root`: the store is empty, so it returns `[]` with no error. Correct.
- `Board.ListMembersBrief`, no board directory, project `p1`: `GetTask` finds nothing, so it refuses with "names no project". Correct.
- `Board.ListMembersBrief`, `os.Stat` fails with an error other than not-exist (for example EACCES): the error is dropped and the store stays empty. `root` then answers `[]`, and a real project slug is refused as "names no project". This is wrong: `ListTasksBrief` (board.go:483) only skips on `IsNotExist` and otherwise reaches `loadStore`, which reports the real error. Finding 2.
- `Board.ListMembersBrief`, project `ghost` (absent) and `a` (a task): both refused. Correct.
- `Board.ListMembersBrief`, a handle such as `P6` or a numeric ID string: `selects` matches a string against the slug only (store.go:752), so both are refused with "names no project". The refusal is consistent but does not say that only a slug is taken. Correct as specified, since the help says "--project &lt;slug&gt;".
- `Board.ListMembersBrief`, project `root` on a board holding a done member of a removed project, or a member of a project that was changed to `task`: `brief.Project` is not `""`, so the entry is left out. No other slug can list it either, because the project it names is refused. Such an entry is listed by no `--project` value. Finding 3.
- `Board.ListMembersBrief`, an unknown label after a valid project: `checkFilterLabels` refuses. Correct.
- `checkProjectRules` removal loop (project.go:46), `RemoveTask("p1")` with open members `m`, `p2` and `paired`: refused, naming all three. Correct.
- `checkProjectRules` removal loop, every member done: passes. Correct.
- `checkProjectRules` removal loop, `Rename` of a non-beam project `p` to `q`: `renameSlug` rewrites `loaded`, so `q` is kept in `after`. No false refusal. Correct.
- `checkProjectRules` removal loop, `MergeTasks` removing project `p` and upserting under slug `p`: kept. Correct.
- `checkProjectRules` removal loop, `MergeTasks` removing `p` while a done member names it: the store's pre-existing `checkRemovedProjectsUnnamed` (store.go:1257) refuses first, done member included. The new rule never decides a merge. Behaviour is unchanged; any doc claim about it belongs to the affected-set lens.
- `checkProjectRules` removal loop, upsert `{"slug":"p1","kind":"task"}` with open members: the slug stays in `after`, so the `kept` guard skips `checkRemovedProject`. `checkProjectField` runs only for a changed project field, so the members are left naming a non-project and the write passes. Finding 1.
- `checkProjectRules` removal loop, `Prune` on a done project that an open member names: `Store.Prune` keeps the project. No refusal and no orphan. Correct.
- `checkRemovedProject` (project.go:60), member with an empty handle: `TrimSpace` leaves the slug alone. Correct.
- `checkRemovedProject`, no members: returns nil. Correct.
- `checkRemovedProject`, a member that is itself an open project: counted as open. Correct.
- `splitMembers` (cli.go), nil status: goes to open. `"done"`: goes to done. Empty input: `{"open":[],"done":[]}`. Correct.
- `splitMembers` against `isDone`: `isDone` is `IsDoneStatus(t.Status)` (store.go:606), so `get`'s split and the removal refusal use the same predicate. Correct.
- `get`, project reached by handle or ID: `task.Slug` is passed on. Correct.
- `get`, non-project: `members` is nil, so no key. Correct.
- `get`, not found: `task: null` and no members key. Correct.
- `get`, `ListMembersBrief` fails: the error envelope is returned. Correct.
- `list --project`, with `--sort age`: members are sorted stably and no root row is added. Correct.
- `list --project`, explicit `--project ""`: same as no filter. Acceptable.
- `list --project`, refusal: the error envelope is returned. Correct.
- `RenderCompact` project column, no entry has a project: width is 0 and the column is left out. Correct.
- `RenderCompact` project column, mixed rows including the root row (`Project` empty): the root row is padded blank, so the columns stay aligned. Correct.
- `projectText`, `""` gives `""`, and `p` gives `"project p"`. Correct.

**Findings**

1. MEDIUM, design, `internal/boardengine/project.go:46-53`. A project whose kind is changed away from `project` while it has open members skips the open-member refusal. The loop judges only slugs missing from `after`. A `kind` change keeps the slug, and `kind` is an upsertable key (store.go:631). `checkProjectField` judges a member only when its own project field changes (project.go:32). The members are left naming a non-project, and `list --project &lt;slug&gt;` then refuses that slug. Evidence: project.go:47 (the `kept ||` guard), store.go:631 (`"kind"` in the upsert keys).

2. LOW, design, `internal/boardengine/board.go:502-507`. `ListMembersBrief` drops every `os.Stat` error that is not not-exist. An unreadable board directory is then misreported: `root` returns `[]`, and a real project slug is refused as "names no project". `ListTasksBrief` (board.go:483) skips only on `os.IsNotExist` and surfaces the load error. Evidence: board.go:503 (`if ...; err == nil`), board.go:483.

3. LOW, design, `internal/boardengine/board.go:508-522`. An entry whose `project` names an entry that is gone or not a project is listed by no `--project` value. `root` matches only `Project == ""`, and the slug it names is refused. The diff creates such entries itself: a done member keeps its project field when its project is removed (project.go:59). Finding 1's path creates them too. Evidence: board.go:519, project.go:59-63.

Tool calls:
1. Read `validateSlugNotReserved` and `sortByDate`, to check that `root` cannot collide with a project slug and how sorting treats the member list. Neither was in context.
2. Read `Store.index`, to see how a string selector resolves for `--project`. Not in context.
3. Read `selects`, to confirm that a string matches the slug only and never a handle. Not in context.

I created no throwaway repositories.
