```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced every function and branch the diff adds or changes with concrete inputs.

**Per function or branch: the case I ran, and whether the result is correct**

- **`resolveSessionScope`, `!cfg.Enabled`** (`scope.go:93`). Ran `{Enabled:false, AgentsOff:["Explore"]}` with a non-orch session. It returns an empty `sessionScope{}`, so no `includeGitInstructions` and no `permissions`. Correct: the template comment says false leaves all of it to the other settings.
- **`resolveSessionScope`, orch session** (`orch=true`, `scope.go:127`). Ran an enabled config with `AgentsOff:["Explore","Plan"]`. `AutoMemoryEnabled`, `IncludeGitInstructions` and `Permissions` all stay nil, and `omitempty` drops all three keys. Correct.
- **`resolveSessionScope`, non-orch session with `AgentsOff` nil or empty** (`scope.go:128-131`). Ran `{Enabled:true}` with no preloaded skills. Both pointers are set to false and `Permissions` stays nil. Because `Permissions` is a pointer marked `omitempty`, the document never carries `"permissions":{"deny":[]}` or `"deny":null`. The `Deny` field lacks `omitempty`, but that is harmless: it is reached only when `len>0`. Correct.
- **`resolveSessionScope`, non-orch session with `AgentsOff:["Explore","Plan"]`** (`scope.go:131-136`). Gives `deny=["Agent(Explore)","Agent(Plan)"]` in config order. Correct, and it matches the `scope_test.go` rows.
- **`resolveSessionScope`, boundary inputs in `AgentsOff`.**
  - `[""]` renders `"Agent()"`, a rule that matches no agent type. It denies nothing, which matches the template's "a denied type that a machine lacks does nothing".
  - Duplicate entries render duplicate rules, which is harmless.
  - The list comes from the operator's own config layer, so I raise no finding.
- **`resolveSessionScope`, the two pointers** (`scope.go:128-130`). `memory` and `gitInstructions` are separate locals, so neither aliases the other or a shared variable. Correct.
- **`sessionScopeFor`, `installedPlugins` fails** (`scope.go:150-154`). Ran an unreadable config dir for a non-orch role. It logs a warning, `installed` is nil, and the scope still carries `includeGitInstructions:false` and the deny list. Correct: no error is swallowed, because the warning is logged and the code continues by design.
  - The doc comment at `scope.go:144-145` names only skills and memory as what still applies. It is incomplete but not wrong; that belongs to the affected-set lens.
- **`sessionScopeFor`, role `""`.** `MatchesRole` returns false, so the session gets the cuts. An opened session outside a hub gets no scope, per `doc.go`. Correct.
- **Embedding the scope in `settingsDoc` and `openSettingsDoc`** (`settings.go:235-239, 266-272`). The new promoted keys `includeGitInstructions` and `permissions` collide with no sibling field (`hooks`, `advisorModel`, `autoCompactWindow`), so `json.Marshal` emits both. Correct.
- **`addStatusLine`, run over the open document** (`settings.go`). It decodes into `map[string]json.RawMessage` and re-marshals, which keeps `permissions` and `includeGitInstructions`. Correct.
- **Resume path.** The resume line reuses the same `settingsPath` (`claudeengine.go:415`, `command.go:548`), so the scope keys persist across a resume without being rewritten. Correct.
- **`TestSessionScope_ReachesWrittenSettings`, orch row** (`scope_test.go:300-302`). `wantPermissions` is nil (`any(nil)`) and `got["permissions"]` is absent, which also gives nil, so `DeepEqual(nil,nil)` passes. In the board row, decoded JSON gives `map[string]any{"deny":[]any{...}}`, which matches the expected literal's types. Correct.

**Findings:** none. No added or changed branch gives a wrong result, swallows or misreports an error, or leaves state inconsistent on a failure path.

**Tool calls**

1. Read `scope.go:92-161`. My context held `resolveSessionScope` and `sessionScopeFor` only as diff hunks, not their full bodies or the error path.

No throwaway repository was created.
