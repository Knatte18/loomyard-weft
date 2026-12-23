```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the fix agrees with its surroundings and covers each finding's set.

Unchecked sets: none.

no findings

- **F1:** the step at `internal/gatecli/scopes_integration_test.go` is the only dotnet `--card` call the search shows that rests on the card's target. The other `--card` calls are Go-scoper calls or refusals, so no twin was left as it was. The restored content matches the `cs/Lib/Circle.cs` seed in `rig_test.go`.
- **F3:** among the lines the branch adds to `docs/research`, the only other hit of the search was the `fabriccli` outcome line, which ends at its semicolon and is within 120 characters of text.
- `dotnetscope.go` shows no diff after the red-check restore.

Tool calls:
- `git diff 985e88b3..HEAD -- docs/research`, filtered for long lines and mid-line semicolons: my context held only part of the changed doc lines.
- `grep '"--card"'` over `internal/gatecli` tests: my context did not hold every `--card` call site.
