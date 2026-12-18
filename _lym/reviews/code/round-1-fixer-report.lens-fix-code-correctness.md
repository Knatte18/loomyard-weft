```yaml
lens: fix-code-correctness
outcome: reported
```

Checked the correctness of the code the fix changed (`sandboxhub.go`, `decidesandbox.go`).

no findings

- `RunMayWrite` now passes `Permits`, which is `permits(..., false, ...)`, and `MayDefer` passes `permitsWithOrch`, which is `permits(..., true, ...)`. Both behave as before. A target that cannot be read, a sandbox-list error and a hub-record mismatch are handled as before.
- An orch request with no sandbox row now passes `sandboxCallerScope` and is refused by `decideSandbox` under `RuleRequest`. The handler skips the read of the target hub when the row is absent, and the sandbox log line accepts a nil request.
- The fix added no tests.

Tool calls: none.
