```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the fix's code changes.

no findings

The only committed code change is in `glyphchain_python_test.go`, and no signature or production behaviour changed.

- **Canonical-handle rows:** each changed row's draft now differs from its canonical. With `RewriteRefs` skipped, the backtick-anchored check failed on all of them.
- **Self-glyph scope rows:** `shapes#` and `shapes.circle#` parse as Python glyphs, `UnitPath` answers false, `RefScope` returns `ok=false`, and `ScopeGuard` reports `src/shapes/circle.py`. Both rows failed when a scope was simulated at that branch, and the new gap texts match this path.
- **Production files:** the temporary breaks in `handle.go` and `targetdirs.go` are restored, since `git status` showed only the test file modified before the commit.

Further tool calls: none.
