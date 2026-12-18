```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness lens over this fix's changed code. It returns no findings.

I traced these from context:
- `Directive`: the new `fan_member` value reaches the fill of `twill-directive`, and the other parts ignore the extra key.
- `clusterRulesBlock`: a solo round keeps nil values, a fanned chair gets `fork` and a fanned assistant gets `subagent`. `selfCheckBlock` gets `fork`.
- `RenderBatchPrompt`: `worktree_root` is `in.RepoRoot`, which `run.go` sets from `geom.WorktreeRoot`. An empty value fails the fill with an error naming the marker.
- `makeChangeList`: the error names all three stencils and still wraps `err`.
- The `markers_test.go` row and the phrase row were each seen failing with their code broken.
- The gate was green over the changed packages after the include-map additions in `template_test.go`.

I made no tool calls and created no throwaway repository.
