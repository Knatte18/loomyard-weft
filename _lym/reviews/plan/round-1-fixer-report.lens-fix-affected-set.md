```yaml
lens: fix-affected-set
outcome: reported
```

Task: rerun each set-based finding's search (fix-affected-set lens) and check the fix covers every member.

Findings left unchecked: none (F1, F2, F5, F6 and F7 searched; F3 and F4 checked from context).

no findings

Calls made (no throwaway repositories created):
- Listed `lock`, `lymdirs`, `gitkit`, `permkit` and related symbols in moved tests and `lymnet/testkit`; the parent's symbol grep covered other packages only.
- Listed lym imports of the moved production files and `farmlease.go`; my context showed test imports only.
- Searched `LayoutOf` and `DependencyLayout` repo-wide; earlier output was truncated.
- Read the guard rows of `runner_integration_linux_test.go` and searched other kept tests for guard fields; the rows were not in context.
