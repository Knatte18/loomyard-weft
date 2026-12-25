```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness lens on the fix change set (F1–F4).

No findings.

The change set adds or changes no branch and no function behaviour, only two help strings, one doc comment, one stencil line and two docs. It adds no tests.

- **Help strings:** `upsert-batch` and `merge` both pass `ProjectNotice` into the `notice` they print (`internal/boardcli/cli.go:778`, `:1173`), so the new wording is true.
- **Stencil line:** "stays in the root when there is no such project, or when that project is done or held by a run" matches `openProjectOfRun`.
- **`HubShortname` comment:** `placeRunNotes` returns early when `hubRunSlug` gives no run, so the comment holds.

Tool calls:
1. I read `internal/boardengine/noteproject.go` and grepped `ProjectNotice` in `internal/boardengine`, because my context showed only `openProjectOfRun` and not `placeRunNotes`.
