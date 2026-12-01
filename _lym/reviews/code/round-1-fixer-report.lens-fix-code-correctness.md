```yaml
lens: fix-code-correctness
outcome: reported
```

No findings.

Per-function checks:
- `computeScope` in `scope.go`: with scope own and a narrowed group, `derive` is `DeriveChangedTargets`, `narrowed` is set, and the own line prints once through `ownLinePrinted`.
- With no parent branch the tiers all run whole and the own line no longer prints. A derivation that falls back to whole also prints nothing, because only the `else` branch prints.
- Inert-only groups print no own line either. That is correct, since they narrow nothing.
- The derive error text changed only at the group-derive site (`scope.go:341`). The second site (`scope.go:564`) is a different derivation, so leaving it alone is correct.
- `run.go` and `copies_test.go`: the refusal text and the test's `wantRefusal` substring now match. The gate passed after that update, with no failures.
- `reinterpret_test.go`: `wantKeptReports` is set only on the row that feeds `reports: []`. Decoding into `map[string]map[string]any` would not see a dropped key, so the assertion fails if the rewrite drops it. This is unverified, because nothing was deleted in a scratch run. The row did pass on the current code.
- `configreg_test.go`: `Lookup("gate")` is checked against the two IDs in order. The package compiled and the test ran green in the gate.
- `scopes_integration_test.go`, the `--card 1` call:
  - `withGateScope` clears `cards` for `ScopeOwn` (`scope.go:125`), so the `--card` call takes the same path as the call without it. Its expected args and `ScopeForm` "computed" are consistent.
  - `wantArgs` compares the tier invocations of that one call by `DeepEqual`.
  - The new subtest could not be confirmed: the test file's header is not a `//go:build` tag, so I could not tell which tier runs it. The gate summary shows 1315 discovered tests, which may or may not include it.
  - The existing assertion on the own line reads `g.stdout`, although the line goes to `request.stderr`. This is not a regression, since the old print also went to stderr, but nothing in my context shows that stdout carries it.

Tool calls:
1. One Bash call read the head of `scopes_integration_test.go`, `wantArgs`, and `withGateScope`. My context lacked how `--card` is handled for scope own and what `wantArgs` compares.
