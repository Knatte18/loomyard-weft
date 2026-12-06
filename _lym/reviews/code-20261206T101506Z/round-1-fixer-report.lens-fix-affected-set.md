```yaml
lens: fix-affected-set
outcome: reported
```

No findings.

- **F1, callers of `runKeyLints`:** `internal/gatecli/run.go:103` and `:261` both pass `cfg.CommentLintExtensions()`. Both reach the new stderr line, so each lint call site is covered. `lym loom lint-comments` is the other entry point, and its envelope now carries the `linted` field.
- **F6, ungated `ModulePath` readers:** the search found three callers: `budget.go:338`, `gomodule.go:144` and `tierrun.go:963`. They are exactly the review's `narrowToPackages`, `goModuleOf` and `runModules`. The `impactset` exemption's Why now names the go kinds and the go-json counter.
- **F7, docs describing the comment lint:** the fix edited `docs/overview.md`, `internal/gatecli/doc.go` and `internal/gateslot/template.yaml`. A wider search of `docs`, the package `doc.go` files and `PATTERN*.md` found no other prose on the lint's scope.
  - `docs/overview.md:436` is a layout-tree line. It says "over a told worktree and base" and makes no claim about which hubs it reads.
  - `internal/commentlint/doc.go` does not name hubs.

Unchecked: F3, F4 and F5, because their premises are not sets of sites. F2 is a decision finding and I did not check it.

Calls made:
1. Grep for lint-comments and comments-lint prose across `.md`, `.yaml` and `.go` files, to find docs the review did not name.
2. Grep for `ModulePath(` callers, to rerun F6's set.
3. Grep for `commentlint`, `lint-comments` and "comments step" in `docs`, `doc.go` files and `PATTERN*.md`, to widen F7's set.

I created no throwaway repository.
