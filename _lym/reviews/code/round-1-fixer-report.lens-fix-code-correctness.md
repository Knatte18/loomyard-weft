```yaml
lens: fix-code-correctness
outcome: reported
```

Checking the fix's two commits for code correctness: no findings.

- **What changed:** the edits are stencil prose in `darn-fragment-bug-entry.md` and one YAML comment in `darn-recipe.yaml`. No function, branch, signature or test was added or changed.
- **The one test on this text:** `internal/darnengine/spec_test.go` looks for the bug-entry heading and `Root-Cause:` in the prompt, and both strings are still there.
- **Markers and parsing:** the reworded `<...>` template is the same placeholder form as before and adds no marker. The recipe edit is a comment line, so the parsed YAML is unchanged.

Tool calls: none. No throwaway repositories created.
