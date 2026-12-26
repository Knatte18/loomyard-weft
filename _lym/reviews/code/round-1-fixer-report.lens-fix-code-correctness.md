```yaml
lens: fix-code-correctness
outcome: reported
```

Checked the correctness of the code the fix changed: **no findings**.

I traced these paths, each with a concrete input:
- **`overWholeTier`:** an added `--all` reaches the detached runner through the request's words. The flag-shape refusals still name the right flag first. A green entry that carries caller args never becomes a diff base (`internal/gatecli/green.go:328`), so a one-test `--all` pass cannot narrow a later run.
- **Name checks:** the nextest, pytest, vitest and go `oneTest` checks and the attached `-E` refusal behave as intended.
- **Filterset and pytest refusals:** neither has a gate-produced caller that it would break.
- **Unrun-test lines:** the new call form in `tierTestsCall` does not disturb `WithoutPassedTests`.
- **`gateCallWords`:** quoted and `--filter` values now stay whole.

For the added tests, I relied on the parent's earlier runs, which showed them failing without the fix. The integration step also failed with the fix placed only in `runTest`.

Calls made:
- One `grep` of `internal/gatecli/green.go`, to see whether a pass with caller args counts as a whole-green diff base; my context did not include that file.
