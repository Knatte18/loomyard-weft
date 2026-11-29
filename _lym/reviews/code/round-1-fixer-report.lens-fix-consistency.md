```yaml
lens: fix-consistency
outcome: reported
```

Checking the fix's change set for agreement with its surroundings.

**MEDIUM**: `internal/gitkit/gitkit_test.go`, doc comment of `TestHermeticGitEnv_AllowsOnlyTheFileTransportAndNoPrompts`.
- **Problem:** the new sentence "A test binary that inherits transport overrides clears them and keeps the other command-scope config" claims more than the code does.
- **Evidence:** `hermetic.go` unsets `GIT_CONFIG_PARAMETERS` whole (`os.Unsetenv("GIT_CONFIG_PARAMETERS")`), so its non-protocol entries are dropped too. Only the `GIT_CONFIG_COUNT` list keeps its other entries. The new `hermetic.go` comment ("the former is unset, and the latter ... keeps the rest") and `_lym/landing/summary.md` both state this correctly, and the row pins only a kept `GIT_CONFIG_COUNT` entry (`gitkit.kept`).
- **Change:** say "keeps the other entries of a `GIT_CONFIG_COUNT` list".

I found no other disagreement between the changed text and `doc.go`, the `AllowHTTPTransport` doc, the two opt-in tests the PATTERN bullet now covers, or the change description.

Tool calls:
1. `git diff main...5c9d74782` on `doc.go`, `gitkit.go`, `transport_integration_test.go` and `executor_test.go`: my context had only their names and line counts, not their changed text.
