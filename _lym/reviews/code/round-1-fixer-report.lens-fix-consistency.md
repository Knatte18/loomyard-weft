```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the round-1 fix change set (a965b9b96, ce8faa411, ed41eb766 and the `_lym/landing/summary.md` edits).

- **LOW**: F2's new condition (a project is offered only when its own level also gives the orch the release) was added to the `planOffers` comment and `summary.md`, but two twin descriptions were left as they were. Both still name member qualification as the only level condition.
  - `internal/autonomyengine/doc.go`: "A task of any other project is offered only through its project, once every draft member qualifies."
  - `docs/overview.md`, the "At `full`, each dobby's autonomy module offers…" paragraph: "is offered only through its project, once every draft member qualifies."
  - Evidence: `release.go` now guards the project branch with `|| !offered(project.Slug)`.

No throwaway repositories created.

Tool calls:
1. `grep` over `internal`, `contracts` and `docs` for draft-offer and release wording: my context did not hold the twin sites.
2. `sed -n` spans of `internal/autonomyengine/doc.go` and `docs/overview.md`: the grep hits showed only single lines of those paragraphs.
