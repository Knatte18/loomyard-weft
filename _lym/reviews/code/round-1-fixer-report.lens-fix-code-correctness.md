```yaml
lens: fix-code-correctness
outcome: reported
```

No findings.

The edit changes prose only. It adds no template action, so the fragment still renders from the same three placeholders (`{{.report_dir}}`, `{{.report_path}}`, `{{.report_index}}`). The fragment is loaded through the embed at `contracts/stencils/stencils.go:79`, registered at line 1007 and named at `internal/darnengine/spec.go:36`. I found no Go test that asserts its wording.

Walking the two cases:
- **Rule conflict:** the body names a runner, but the run breaks a standing rule it does not lift. The writer asks its parent which wins and names the rule. With no parent, the standing rule wins and the report names the changed or left-out run.
- **No runner named:** the writer asks its parent who runs each program and from where, with the same `lym creel post --parent --expect-reply` call. With no parent, it runs the program itself under every standing rule, and names that choice.

Neither branch leaves a case undecided, and the sentences that follow (operator as runner) are untouched.

Calls made:
1. `grep -rn "darn-fragment-report" --include=*.go .` — to find Go consumers and tests that could pin the changed wording; my context only held the markdown file.

No throwaway repositories created.
