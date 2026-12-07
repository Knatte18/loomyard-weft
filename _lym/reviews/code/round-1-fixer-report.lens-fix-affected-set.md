```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set self-check of the F1 fix.

Unchecked findings: none. F1 is the only finding.

no findings

The statements of the rename coverage rule are the `ScopeGuard` contract (`scope.go:48`), the inline comment in the renamed loop and `_lym/landing/summary.md:14`, and all three now state per-side coverage. `ScopeGuard`'s renamed loop is the only place that judges scope coverage of `delta.Renamed`; the other readers of it (drift, handle binding, `filesWithSymbols`, `failuretrace`) do not judge coverage.

Tool calls:
1. One grep over `internal`, `contracts` and `_lym/landing` for `delta.Renamed` readers and wording of the two-sided rule; my context only had a `ScopeGuard` name search.
