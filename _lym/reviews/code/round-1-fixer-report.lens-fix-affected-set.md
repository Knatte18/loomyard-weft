```yaml
lens: fix-affected-set
outcome: reported
```

Task: affected-set self-check of the fix change set.

Unchecked findings: none. F2 names a single case, not a set. F1 is decision-class and was not fixed.

no findings

- **F3 (resolve sites):** the other `lymcwd.Resolve` calls in `internal/loomcli` are `decision.go`, `circling.go`, `parentreview.go`, `peers.go` and `checklist.go`, none on the `fmt` or `lint-comments` path. The pre-run (`cli.go`) and `arm` (`arm.go:211`) now pick the resolver the same way.
- **F4 (statements about which answers name the worktree):** the only one is the `lint-comments` help text, which is updated. The doc comment at `lintcomments.go:24` is about the `linted` field only and still holds.
- **F5 (comments naming a single resolver as the error source):** the one remaining mention, `arm.go:246`, says `armAt` performs no resolve of its own, which is still true.

Tool calls:
- grep for `lymcwd.Resolve` in `internal/loomcli`: my context held no package-wide list of resolve sites.
- grep for answer and `"worktree"` field wording in `internal`, `docs` and `pattern`: my context held only part of the docs.

No throwaway repositories created.
